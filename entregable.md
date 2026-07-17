# Trabajo práctico — Kubernetes: balanceo de carga y autoescalado

**Asignatura:** Arquitectura y Servicios — bloque *Cloud y Edge-cloud*
**Proyecto base:** `balanceo-carga-k8` (app Flask + MongoDB sobre Kubernetes)
**Fecha de ejecución:** 16 de julio de 2026
**Modalidad:** individual

---

## Nota metodológica sobre las evidencias

La guía pide capturas de pantalla. En su lugar, este entregable adjunta las **salidas literales de terminal**, guardadas en la subcarpeta `evidencias/` (un `.txt` por actividad) y pegadas aquí como bloques de código. **Ninguna salida ha sido inventada, reconstruida ni retocada**: todo lo que aparece entre bloques de código se capturó durante la ejecución real. Cuando algo no se pudo reproducir tal y como pide la guía, se indica de forma explícita en la sección [Desviaciones respecto a la guía](#desviaciones-respecto-a-la-guía) en lugar de fabricar el resultado.

| Evidencia | Archivo |
|---|---|
| Despliegue y verificación previa | `evidencias/00-despliegue.txt`, `evidencias/00-verificacion-previa.txt` |
| Actividad 1 — Balanceo de carga | `evidencias/actividad1-balanceo.txt` |
| Actividad 2 — Auto-reparación | `evidencias/actividad2-autoreparacion.txt` |
| Actividad 3 — Autoescalado con HPA | `evidencias/actividad3-hpa-autoescalado.txt` |
| Actividad 4 — Modificación del HPA | `evidencias/actividad4-parte1-aplicar.txt`, `evidencias/actividad4-parte2-observacion.txt` |
| Limpieza final | `evidencias/99-limpieza.txt` |

---

## Entorno real utilizado

| Componente | Versión / valor |
|---|---|
| SO | Windows 11 Pro 26200 |
| Docker Desktop | Docker 28.1.1 (daemon en WSL2) |
| minikube | v1.36.0, driver `docker` |
| Kubernetes | v1.33.1 |
| Perfil de minikube | **`balanceo`** (creado para esta práctica, ver desviaciones) |
| Recursos del nodo | `--cpus=4 --memory=4096` |
| Imagen de la app | `amesitos/balanceo-app:v4` construida **localmente** dentro del daemon de minikube |

### Despliegue ejecutado

```powershell
minikube start -p balanceo --cpus=4 --memory=4096 --driver=docker
minikube addons enable metrics-server -p balanceo

# Imagen construida DENTRO del Docker de minikube (no se descarga de Docker Hub)
eval $(minikube -p balanceo docker-env --shell bash)
docker build -t amesitos/balanceo-app:v4 .

kubectl apply -f mongo-deployment.yaml
kubectl apply -f app-deployment.yaml
kubectl apply -f hpa.yaml
```

Como el `Deployment` referencia el tag `amesitos/balanceo-app:v4` (un tag distinto de `latest`), la política de descarga efectiva es `IfNotPresent`: al existir ya la imagen en el daemon del nodo, Kubernetes usa **la construida localmente** y no intenta bajarla del registro. Por eso no fue necesario tocar el YAML ni usar `minikube image load`.

**Evidencia — `evidencias/00-despliegue.txt`:**

```
=== kubectl get nodes ===
NAME       STATUS   ROLES           AGE     VERSION
balanceo   Ready    control-plane   2m56s   v1.33.1

=== kubectl apply -f mongo-deployment.yaml ===
deployment.apps/mongo created
service/mongo created

=== kubectl apply -f app-deployment.yaml ===
deployment.apps/balanceo-app created
service/balanceo-app-svc created

=== kubectl apply -f hpa.yaml ===
horizontalpodautoscaler.autoscaling/balanceo-app-hpa created
```

### Verificación previa exigida por la guía

Antes de empezar las actividades hay que comprobar que todos los pods están `Running` y que el HPA muestra un `TARGETS` real, no `<unknown>`.

**Evidencia — `evidencias/00-verificacion-previa.txt`:**

```
=== kubectl get pods ===
NAME                            READY   STATUS    RESTARTS      AGE
balanceo-app-597bc76778-ctsqk   1/1     Running   0             2m59s
balanceo-app-597bc76778-gc72b   1/1     Running   1 (32s ago)   2m59s
balanceo-app-597bc76778-z5x6m   1/1     Running   0             3m
mongo-5c8dfd89bd-c4dpt          1/1     Running   0             3m3s

=== kubectl get svc ===
NAME               TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
balanceo-app-svc   LoadBalancer   10.107.227.230   <pending>     8080:31768/TCP   3m
kubernetes         ClusterIP      10.96.0.1        <none>        443/TCP          5m52s
mongo              ClusterIP      10.99.118.237    <none>        27017/TCP        3m3s

=== kubectl get hpa (TARGETS real, no <unknown>) ===
NAME               REFERENCE                 TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
balanceo-app-hpa   Deployment/balanceo-app   cpu: 3%/50%   2         6         3          2m58s
```

Los cuatro pods están `Running` y el HPA reporta `cpu: 3%/50%`, un valor real. El `metrics-server` tardó aproximadamente **un minuto** en publicar la primera muestra; hasta entonces el HPA mostraba `<unknown>` y registraba eventos de error (se analizan en la pregunta 3.4).

Dos detalles que conviene señalar porque son reales y significativos:

- **`EXTERNAL-IP` está en `<pending>`**. Es el comportamiento esperado de un `Service` de tipo `LoadBalancer` en minikube: no hay un proveedor cloud que asigne una IP externa. Se resuelve con `minikube service` (ver desviaciones).
- **El pod `gc72b` acumula `RESTARTS 1`**. No es un fallo de la práctica: es la `livenessProbe` haciendo su trabajo. Ese pod arrancó antes de que MongoDB estuviera aceptando conexiones, el endpoint `/health` dejó de responder a tiempo y el kubelet reinició el contenedor. Los eventos capturados en la Actividad 2 lo demuestran.

---

## Actividad 1 — Balanceo de carga

### Pasos ejecutados

```powershell
# URL real del servicio (puerto asignado dinámicamente por minikube)
minikube service balanceo-app-svc -p balanceo --url
# -> http://127.0.0.1:57560

for ($i=1; $i -le 10; $i++) { Invoke-RestMethod http://127.0.0.1:57560/ }
```

El puerto `57560` es el que devolvió `minikube service` en esta ejecución y sustituye al `XXXXX` de la guía.

### Evidencia real — `evidencias/actividad1-balanceo.txt`

```
=== URL expuesta por: minikube service balanceo-app-svc -p balanceo --url ===
http://127.0.0.1:57560

=== for ($i=1; $i -le 10; $i++) { Invoke-RestMethod http://127.0.0.1:57560/ } ===
peticiones_totales : 2
pod                : balanceo-app-597bc76778-gc72b
peticiones_totales : 3
pod                : balanceo-app-597bc76778-z5x6m
peticiones_totales : 4
pod                : balanceo-app-597bc76778-z5x6m
peticiones_totales : 5
pod                : balanceo-app-597bc76778-z5x6m
peticiones_totales : 6
pod                : balanceo-app-597bc76778-z5x6m
peticiones_totales : 7
pod                : balanceo-app-597bc76778-ctsqk
peticiones_totales : 8
pod                : balanceo-app-597bc76778-z5x6m
peticiones_totales : 9
pod                : balanceo-app-597bc76778-z5x6m
peticiones_totales : 10
pod                : balanceo-app-597bc76778-ctsqk
peticiones_totales : 11
pod                : balanceo-app-597bc76778-z5x6m

=== Solo el campo pod: for ($i=1; $i -le 10; $i++) { (Invoke-RestMethod http://127.0.0.1:57560/).pod } ===
balanceo-app-597bc76778-gc72b
balanceo-app-597bc76778-ctsqk
balanceo-app-597bc76778-z5x6m
balanceo-app-597bc76778-z5x6m
balanceo-app-597bc76778-z5x6m
balanceo-app-597bc76778-ctsqk
balanceo-app-597bc76778-ctsqk
balanceo-app-597bc76778-gc72b
balanceo-app-597bc76778-z5x6m
balanceo-app-597bc76778-z5x6m

=== Pods distintos que respondieron (agrupado) ===
Count Name
----- ----
    5 balanceo-app-597bc76778-ctsqk
   10 balanceo-app-597bc76778-gc72b
    5 balanceo-app-597bc76778-z5x6m
```

### Respuestas

**1. ¿Cuántos pods distintos aparecen en el campo `pod`? ¿Siempre responde el mismo?**

Aparecen **tres pods distintos** (`ctsqk`, `gc72b`, `z5x6m`), que son exactamente las 3 réplicas declaradas en el `Deployment`. No responde siempre el mismo: el pod cambia entre peticiones consecutivas.

Ahora bien, el reparto **no es un round-robin perfecto**, y esto merece una precisión que la documentación del proyecto simplifica. En la tanda de 10 peticiones, `z5x6m` respondió 6 veces mientras que `gc72b` solo respondió 1. La razón es que kube-proxy en modo iptables no implementa un turno rotatorio estricto: instala reglas con el módulo `statistic` y una **probabilidad aleatoria** por regla (1/3, luego 1/2, luego el resto), de modo que cada conexión elige backend de forma independiente. El reparto es uniforme *en promedio*, pero con muestras pequeñas se ven desviaciones. En la muestra ampliada de 20 peticiones adicionales que también capturé, la distribución quedó 10/5/5 — sigue sin ser exacta, lo que confirma que se trata de un balanceo estadístico, no determinista.

Un matiz adicional: el balanceo ocurre **por conexión TCP**, no por petición HTTP. Como `Invoke-RestMethod` abre una conexión nueva en cada llamada, cada petición se enruta de forma independiente. Si el cliente reutilizara la conexión (keep-alive), todas las peticiones de esa conexión caerían en el mismo pod y parecería que el balanceo "no funciona".

**2. En Docker, ¿cómo tendrías múltiples instancias del mismo servicio? ¿Qué problema resuelve Kubernetes?**

Con Docker "a mano" tendrías que lanzar cada instancia por separado (`docker run` con nombres y puertos distintos, o `docker compose up --scale app=3`) y **poner delante un balanceador que tú mismo configuras y mantienes** (Nginx, HAProxy, Traefik), con la lista de backends actualizada a mano. Docker sabe ejecutar contenedores; no sabe *cuántos* debe haber ni qué hacer si uno se cae.

Lo que Kubernetes resuelve no es "correr contenedores" —eso ya lo hace Docker— sino la **gestión del estado deseado de forma declarativa y continua**. Concretamente aporta cuatro cosas que con Docker suelto tendrías que construir tú:

- **Reconciliación continua**: declaras `replicas: 3` y un bucle de control vigila permanentemente que haya 3; si muere una, la repone sin intervención humana.
- **Descubrimiento de servicios dinámico**: el `Service` mantiene la lista de endpoints al día automáticamente conforme los pods nacen y mueren con IPs distintas. No hay que editar la config del balanceador.
- **Balanceo integrado en la red**: kube-proxy programa las reglas en el datapath del nodo; no hay un proceso proxy que administrar.
- **Escalado automático**: el HPA cambia el número de instancias según métricas, algo que Docker no contempla en absoluto.

En resumen: Docker es la unidad de empaquetado y ejecución; Kubernetes es el sistema de control que mantiene el sistema en el estado que declaraste, aunque las piezas fallen.

**3. ¿Por qué `peticiones_totales` no se "resetea" cuando cambia el pod que responde?**

Porque **el contador no vive en el pod**. Mirando `app.py` se ve que el endpoint `/` no incrementa una variable local, sino que hace una operación atómica contra MongoDB:

```python
doc = contador.find_one_and_update(
    {"_id": "global"}, {"$inc": {"total": 1}},
    upsert=True, return_document=True)
```

Los tres pods de Flask son **stateless**: comparten una única instancia de MongoDB (a la que llegan por el nombre DNS `mongo`, resuelto por el `Service` ClusterIP interno). Cualquiera de ellos que atienda la petición lee e incrementa **el mismo documento**, así que la secuencia es continua (2, 3, 4… 11) sin importar quién responda. Si el contador fuera una variable en memoria del proceso, cada pod llevaría su cuenta y la serie saltaría de forma incoherente al alternar de pod — y además se perdería en cada reinicio.

Vale la pena notar que `$inc` de MongoDB es **atómico a nivel de documento**: aunque tres pods incrementen concurrentemente, no hay condición de carrera ni pérdida de actualizaciones. Ese detalle es justamente lo que hace que el patrón funcione bien bajo el balanceo.

Este es el patrón fundamental que hace posible el escalado horizontal: **el cómputo se replica sin estado; el estado se delega a un backend compartido**. Es la razón por la que la app puede pasar de 1 a 6 réplicas sin que nada se rompa, como se ve en las actividades 3 y 4. La app en sí misma sí tiene una variable local (`peticiones_este_pod`, visible en `/stats`), y esa **sí** es por pod y sí se resetea — sirve precisamente de contraste con el contador global.

---

## Actividad 2 — Auto-reparación

### Pasos ejecutados

```powershell
kubectl get pods                                    # anotar estado inicial
kubectl delete pod balanceo-app-597bc76778-ctsqk    # borrar un pod de la app (no el de mongo)
kubectl get pods -w                                 # en otra terminal, observar la reacción
```

El pod borrado fue `balanceo-app-597bc76778-ctsqk`. El borrado se lanzó a las **19:26:11** y el comando `delete` retornó a las **19:26:45**.

### Evidencia real — `evidencias/actividad2-autoreparacion.txt`

Salida del `kubectl get pods -w` corriendo en paralelo al `delete`:

```
NAME                            READY   STATUS    RESTARTS      AGE
balanceo-app-597bc76778-ctsqk   1/1     Running   0             3m44s
balanceo-app-597bc76778-gc72b   1/1     Running   1 (77s ago)   3m44s
balanceo-app-597bc76778-z5x6m   1/1     Running   0             3m45s
mongo-5c8dfd89bd-c4dpt          1/1     Running   0             3m48s
balanceo-app-597bc76778-ctsqk   1/1     Terminating   0             3m50s
balanceo-app-597bc76778-vmqd9   0/1     Pending       0             0s
balanceo-app-597bc76778-vmqd9   0/1     Pending       0             0s
balanceo-app-597bc76778-vmqd9   0/1     ContainerCreating   0             0s
balanceo-app-597bc76778-vmqd9   0/1     Running             0             9s
balanceo-app-597bc76778-vmqd9   1/1     Running             0             15s
balanceo-app-597bc76778-ctsqk   0/1     Error               0             4m22s
balanceo-app-597bc76778-ctsqk   0/1     Error               0             4m23s
balanceo-app-597bc76778-ctsqk   0/1     Error               0             4m23s
balanceo-app-597bc76778-ctsqk   0/1     Error               0             4m23s
```

Se aprecia la secuencia completa que pedía la guía: `Terminating` → `Pending` → `ContainerCreating` → `Running`. Estado final, con las 3 réplicas restauradas:

```
=== kubectl get pods (estado final) ===
NAME                            READY   STATUS    RESTARTS        AGE
balanceo-app-597bc76778-gc72b   1/1     Running   1 (2m19s ago)   4m46s
balanceo-app-597bc76778-vmqd9   1/1     Running   0               55s
balanceo-app-597bc76778-z5x6m   1/1     Running   0               4m47s
mongo-5c8dfd89bd-c4dpt          1/1     Running   0               4m50s
```

Prueba documental de **qué componente** creó el pod de reemplazo (`kubectl get events`):

```
56s         Normal    Killing                        pod/balanceo-app-597bc76778-ctsqk          Stopping container balanceo-app
55s         Normal    Scheduled                      pod/balanceo-app-597bc76778-vmqd9          Successfully assigned default/balanceo-app-597bc76778-vmqd9 to balanceo
55s         Normal    SuccessfulCreate               replicaset/balanceo-app-597bc76778         Created pod: balanceo-app-597bc76778-vmqd9
54s         Normal    Pulled                         pod/balanceo-app-597bc76778-vmqd9          Container image "amesitos/balanceo-app:v4" already present on machine
50s         Normal    Created                        pod/balanceo-app-597bc76778-vmqd9          Created container: balanceo-app
47s         Normal    Started                        pod/balanceo-app-597bc76778-vmqd9          Started container balanceo-app
```

Y los eventos de la `livenessProbe` actuando de verdad sobre el pod `gc72b` (esto explica su `RESTARTS 1`):

```
3m10s       Warning   Unhealthy   pod/balanceo-app-597bc76778-gc72b   Liveness probe failed: Get "http://10.244.0.7:5000/health": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
3m9s        Warning   Unhealthy   pod/balanceo-app-597bc76778-gc72b   Readiness probe failed: Get "http://10.244.0.7:5000/health": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
2m19s       Normal    Pulled      pod/balanceo-app-597bc76778-gc72b   Container image "amesitos/balanceo-app:v4" already present on machine
2m18s       Warning   Unhealthy   pod/balanceo-app-597bc76778-gc72b   Readiness probe failed: Get "http://10.244.0.7:5000/health": dial tcp 10.244.0.7:5000: connect: connection refused
2m18s       Normal    Started     pod/balanceo-app-597bc76778-gc72b   Started container balanceo-app
```

Configuración efectiva de las sondas en el pod (leída del clúster, no del YAML):

```
readinessProbe: {"failureThreshold":3,"httpGet":{"path":"/health","port":5000,"scheme":"HTTP"},"initialDelaySeconds":5,"periodSeconds":5,"successThreshold":1,"timeoutSeconds":1}
livenessProbe:  {"failureThreshold":3,"httpGet":{"path":"/health","port":5000,"scheme":"HTTP"},"initialDelaySeconds":10,"periodSeconds":10,"successThreshold":1,"timeoutSeconds":1}
```

### Respuestas

**1. ¿Cuántos segundos tardó el nuevo pod en pasar a `Running`?**

Según el watch: el pod `vmqd9` apareció en `Pending` en el segundo 0, pasó a `Running` (contenedor arrancado) a los **9 segundos**, y a `1/1 Running` (es decir, *listo para recibir tráfico*) a los **15 segundos**.

La distinción entre esos dos hitos es la clave de la actividad y conviene no confundirlos:

- **`Running` a los 9 s** significa que el contenedor se está ejecutando. No implica que sirva tráfico.
- **`1/1` a los 15 s** significa que la `readinessProbe` pasó y solo entonces el pod entró en los endpoints del `Service`.

Los ~6 segundos de diferencia se explican por la propia configuración: `initialDelaySeconds: 5` + `periodSeconds: 5`, es decir, la primera comprobación de readiness no ocurre hasta 5 s después del arranque, más el tiempo que Flask tarda en aceptar conexiones. La creación fue rápida porque la imagen ya estaba en el nodo (`Container image ... already present on machine`), sin descarga desde el registro.

**2. ¿Qué componente detectó que faltaba un pod y ordenó crear uno nuevo?**

El **ReplicaSet** `balanceo-app-597bc76778` — o, con más precisión, el **controlador de ReplicaSet** (`replicaset-controller`), que se ejecuta dentro del `kube-controller-manager`. El evento lo prueba de forma literal:

```
Normal   SuccessfulCreate   replicaset/balanceo-app-597bc76778   Created pod: balanceo-app-597bc76778-vmqd9
```

Es importante afinar la cadena de responsabilidad, porque es habitual atribuírselo al Deployment:

- El **Deployment** (`app-deployment.yaml`) no crea pods directamente. Gestiona ReplicaSets y se ocupa de las estrategias de despliegue (rolling updates, rollbacks).
- El **ReplicaSet** es el que posee el bucle de reconciliación sobre los pods: compara *deseado* (3) con *observado* (2, tras el borrado) y crea la diferencia.
- El **scheduler** decide después en qué nodo colocarlo (`Successfully assigned ... to balanceo`), y el **kubelet** de ese nodo arranca el contenedor.

Ninguno de esos componentes "reacciona a un borrado" como un evento puntual: todos ejecutan bucles de control que comparan estado deseado contra estado real continuamente. Esa es la diferencia conceptual entre un orquestador declarativo y un script imperativo de reinicio.

**3. Si durante esos segundos un usuario hacía una petición a `/`, ¿le habría llegado al pod que estaba muriendo?**

**No**, y por dos mecanismos que actúan en momentos distintos:

- **Al pod que muere:** en cuanto el pod pasa a `Terminating`, el `EndpointSlice` controller lo **retira de los endpoints del Service** de inmediato, en paralelo al envío de `SIGTERM`. kube-proxy reprograma las reglas y deja de enrutarle conexiones nuevas. Además, la `readinessProbe` deja de tener éxito, lo que refuerza su exclusión. Es decir: el pod puede seguir vivo unos segundos terminando lo que tenía entre manos, pero ya no recibe tráfico nuevo.
- **Al pod que nace:** el pod nuevo tampoco recibe tráfico hasta que su `readinessProbe` pasa (segundo 15, no segundo 9). Sin esa sonda, el `Service` le habría mandado peticiones desde el segundo 0 y el usuario habría recibido errores de conexión mientras Flask aún arrancaba.

El servicio no se interrumpió en ningún momento porque quedaban 2 réplicas sanas atendiendo. Ese es justamente el argumento para tener `replicas: 3` y `minReplicas: 2` en lugar de una sola instancia.

Matiz honesto: la exclusión del endpoint y la reprogramación de iptables no son instantáneas ni perfectamente atómicas. Existe una ventana de milisegundos en la que una conexión ya encaminada puede llegar a un pod que ya empezó a apagarse. En producción esto se mitiga con un `preStop` hook que introduce un retardo antes del `SIGTERM`, dando tiempo a que la retirada del endpoint se propague a todos los nodos. Este proyecto no lo configura, y a esta escala no se nota.

**4. ¿Qué diferencia hay entre `readinessProbe` y `livenessProbe`?**

Las dos apuntan aquí al mismo endpoint (`GET /health`) y por eso se confunden con facilidad, pero **responden a preguntas distintas y su fallo tiene consecuencias opuestas**:

| | `readinessProbe` | `livenessProbe` |
|---|---|---|
| Pregunta | ¿Estás listo para recibir tráfico? | ¿Sigues vivo o te has colgado? |
| Si falla | El pod se saca de los endpoints del `Service`. **No se reinicia.** Sigue corriendo. | El kubelet **mata el contenedor** y lo reinicia (sube `RESTARTS`). |
| Reversible | Sí: si vuelve a responder, se readmite el tráfico. | No: implica un reinicio. |
| Config en el proyecto | `initialDelay 5s`, `period 5s` (más frecuente y temprana) | `initialDelay 10s`, `period 10s` (más tardía y espaciada) |

La **readiness** gestiona la disponibilidad temporal: un pod arrancando, saturado, o con una dependencia caída (por ejemplo MongoDB no disponible) deja de recibir tráfico pero se le da la oportunidad de recuperarse. La **liveness** gestiona los estados irrecuperables: un deadlock, un bucle infinito, un proceso zombi — casos en los que la única salida es reiniciar.

Esta práctica capturó un ejemplo real de la distinción, no teórico: el pod `gc72b` falló primero la liveness (`context deadline exceeded`) y fue reiniciado; en el arranque siguiente falló la readiness con `connection refused` (Flask todavía no escuchaba) y simplemente fue excluido del `Service` hasta estar listo. Dos sondas, mismo endpoint, dos respuestas del sistema completamente diferentes.

La razón por la que la liveness se configura más tardía y espaciada que la readiness es precisamente evitar reinicios en cascada durante un arranque lento: quieres excluir del tráfico rápido (readiness agresiva), pero matar el contenedor solo con pruebas sólidas (liveness conservadora). Un antipatrón clásico es poner la liveness a apuntar a un endpoint que consulta la base de datos: si la BD cae, todos los pods se reinician a la vez y conviertes una degradación en una caída total.

---

## Actividad 3 — Autoescalado con HPA

### Pasos ejecutados

```powershell
# Terminal 1 — carga de CPU (ver desviaciones: 6 clientes en paralelo)
while ($true) { Invoke-RestMethod http://127.0.0.1:57560/stress | Out-Null }

# Terminal 2 — observación
kubectl get hpa -w
```

Cronología real:

| Hito | Hora |
|---|---|
| Carga iniciada | ~19:27:05 |
| Escaló 3 → 6 réplicas | 19:27:5x (`SuccessfulRescale`) |
| Carga detenida | 19:28:45 |
| CPU reflejó la bajada (145% → 2%) | ~19:29:5x |
| Redujo 6 → 2 réplicas | ~19:35:20 |

### Evidencia real — `evidencias/actividad3-hpa-autoescalado.txt`

Salida completa y sin editar de `kubectl get hpa -w`:

```
NAME               REFERENCE                 TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
balanceo-app-hpa   Deployment/balanceo-app   cpu: 3%/50%   2         6         3          5m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 93%/50%   2         6         3          5m33s
balanceo-app-hpa   Deployment/balanceo-app   cpu: 93%/50%   2         6         6          5m48s
balanceo-app-hpa   Deployment/balanceo-app   cpu: 145%/50%   2         6         6          6m35s
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/50%     2         6         6          7m38s
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/50%     2         6         6          12m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/50%     2         6         2          12m
```

Se cumple lo que pedía la guía: `REPLICAS` sube por la carga (3 → 6) y luego se reduce al detenerla (6 → 2).

Eventos del propio HPA (`kubectl describe hpa`), que son la prueba de las decisiones tomadas:

```
Normal   SuccessfulRescale             8m1s               horizontal-pod-autoscaler  New size: 6; reason: cpu resource utilization (percentage of request) above target
Normal   SuccessfulRescale             58s                horizontal-pod-autoscaler  New size: 2; reason: All metrics below target
```

Estado final tras el scale-down:

```
=== kubectl get hpa (estado final tras el scale-down) ===
NAME               REFERENCE                 TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/50%   2         6         2          13m

=== kubectl get pods (tras el scale-down) ===
NAME                            READY   STATUS    RESTARTS      AGE
balanceo-app-597bc76778-gc72b   1/1     Running   1 (11m ago)   13m
balanceo-app-597bc76778-z5x6m   1/1     Running   0             13m
mongo-5c8dfd89bd-c4dpt          1/1     Running   0             13m
```

### Respuestas

**1. ¿A qué porcentaje de CPU comenzó a escalar? ¿Coincide con `hpa.yaml`?**

El umbral configurado es `averageUtilization: 50`, y el HPA lo respetó: mientras el CPU estuvo en `3%/50%` mantuvo 3 réplicas, y en la primera muestra que superó el objetivo (**93%/50%**) escaló a 6.

Conviene ser preciso sobre qué significa ese 50%, porque es la fuente de confusión más habitual del HPA: **no es el 50% del CPU del nodo, sino el 50% del `requests.cpu` del contenedor**. El `Deployment` declara `requests.cpu: "100m"`, así que el objetivo real es **50m de CPU por pod**. Por eso el `describe` muestra `93% (93m) / 50%`: 93 milicores consumidos frente a los 100m solicitados. Es perfectamente posible ver valores >100% (llegamos a **145%**) porque el `limits.cpu` es de 300m: un pod puede consumir hasta 3 veces su request antes de ser estrangulado por el cgroup.

No escaló exactamente "al cruzar el 50%" sino en la primera evaluación posterior al cruce. El HPA no observa de forma continua: su bucle corre cada **15 segundos** (`--horizontal-pod-autoscaler-sync-period`) y consume métricas que el metrics-server recolecta cada ~15 s y que son medias móviles. Esa latencia acumulada explica que se viera 93% en lugar de un valor justo por encima de 50: cuando llegó la primera muestra útil, la carga ya estaba muy por encima del umbral.

**2. ¿Cuántos pods llegó a crear como máximo? ¿Podría haber creado más?**

Llegó a **6**, y **no podía crear más**: `maxReplicas: 6` es un tope duro.

Y de hecho *quería* crear más. Aplicando el algoritmo del HPA:

```
deseadas = ceil(actuales × (métrica_actual / métrica_objetivo))
```

Con 3 réplicas al 93%: `ceil(3 × 93/50) = ceil(5.58) = 6`. Ahí el cálculo coincidió con el tope por casualidad. Pero después, con 6 réplicas al 145%, el cálculo daba `ceil(6 × 145/50) = ceil(17.4) = 18` réplicas — el HPA quería 18 y el tope lo dejó en 6. La evidencia de la Actividad 4 muestra esta situación de forma explícita con la condición `ScalingLimited: TooManyReplicas`.

Hay dos límites adicionales que no llegaron a activarse aquí pero que existen: por defecto el HPA no escala hacia arriba más del **doble de réplicas cada 15 segundos** (política `scaleUp` con `percent: 100`), y en cualquier caso no habría capacidad física: 6 pods × 300m de límite = 1800m sobre un nodo de 4 CPUs, ya compartido con el control plane y MongoDB.

**3. ¿Cuánto tardó en reducir los pods? ¿Por qué no lo hace de inmediato?**

Desde que detuve la carga (19:28:45) hasta que bajó a 2 réplicas (~19:35:20) pasaron aproximadamente **6 minutos y 30 segundos**. Ese tiempo se descompone en dos partes bien diferenciadas y ambas visibles en la evidencia:

1. **~1 minuto de latencia de métrica** (19:28:45 → ~19:29:5x): el watch siguió mostrando `145%` durante casi un minuto después de que ya no llegaba ni una petición. El metrics-server publica medias móviles sobre ventanas de ~15-30 s; el CPU "de hace un rato" tarda en desaparecer del promedio.
2. **~5 minutos de ventana de estabilización** (`stabilizationWindowSeconds: 300`, el valor por defecto para `scaleDown`): aunque el CPU ya marcaba `2%/50%` a las 19:29:5x, el HPA mantuvo las 6 réplicas hasta las ~19:35:20. Se ve nítidamente en el watch, donde hay dos líneas idénticas de `cpu: 2%/50% ... 6` separadas por más de 4 minutos.

El motivo de no reducir de inmediato es evitar el **flapping** (o *thrashing*): oscilar entre escalar y desescalar ante picos transitorios. Durante la ventana de 5 minutos, el HPA guarda todas las recomendaciones y **aplica la más alta**, de modo que un valle momentáneo de carga no destruye capacidad que quizá haga falta en 30 segundos. Es una asimetría deliberada del diseño: **subir es barato y urgente** (si te quedas corto, los usuarios sufren latencia o errores), mientras que **bajar es arriesgado y puede esperar** (destruir un pod que vuelve a hacer falta cuesta un arranque completo y, en el intervalo, degradación). Por eso el scale-up no tiene ventana de estabilización por defecto (0 s) y el scale-down tiene 300 s.

**4. ¿Qué pasaría si desactivaras el `metrics-server`? ¿Cómo lo verificarías?**

El HPA se quedaría **ciego y dejaría de escalar por completo**, congelando el número de réplicas en el valor que tuviera (nunca por debajo de `minReplicas`). No es que escale mal: es que no puede calcular nada. `TARGETS` volvería a mostrar `<unknown>`.

No tengo que especular sobre esto porque **la práctica lo capturó de forma accidental pero real**: durante el primer minuto tras el despliegue, el metrics-server todavía no publicaba métricas, y el HPA registró exactamente ese comportamiento:

```
Warning  FailedGetResourceMetric       13m   horizontal-pod-autoscaler  failed to get cpu utilization: unable to get metrics for resource cpu: no metrics returned from resource metrics API
Warning  FailedComputeMetricsReplicas  13m   horizontal-pod-autoscaler  invalid metrics (1 invalid out of 1), first error is: failed to get cpu resource metric value: failed to get cpu utilization: unable to get metrics for resource cpu: no metrics returned from resource metrics API
Warning  FailedGetResourceMetric       12m (x3 over 13m)   horizontal-pod-autoscaler  failed to get cpu utilization: did not receive metrics for targeted pods (pods might be unready)
```

Ese estado es equivalente al de un clúster sin metrics-server. La condición `ScalingActive` pasaría a `False` con razón `FailedGetResourceMetric`.

Formas de verificarlo deliberadamente:

```powershell
minikube addons disable metrics-server -p balanceo
kubectl get hpa                       # TARGETS vuelve a <unknown>
kubectl describe hpa balanceo-app-hpa # ScalingActive: False / FailedGetResourceMetric
kubectl top pods                      # error: Metrics API not available
kubectl get apiservices | Select-String metrics   # v1beta1.metrics.k8s.io queda en False (MissingEndpoints)
```

La explicación de fondo es que el metrics-server no es "un componente más de Kubernetes": es quien **implementa la API agregada `metrics.k8s.io`**. Kubernetes por sí solo no recolecta métricas de uso. El kubelet las expone (vía cAdvisor), el metrics-server las agrega y las publica como una extensión de la API, y el HPA las consulta por ahí. Si quitas esa pieza, la API sencillamente no existe y todo lo que dependa de ella (`kubectl top`, HPA con métricas de recursos, VPA) deja de funcionar. Es también la razón por la que el HPA **no escala a 0** ni entra en pánico cuando no hay datos: prefiere mantener el último estado conocido antes que tomar decisiones a ciegas — un fallo de observabilidad no debe convertirse en un incidente de disponibilidad.

---

## Actividad 4 — Modificación del comportamiento

### Pasos ejecutados

Los valores nuevos se aplicaron mediante un archivo separado, **`hpa-modificado.yaml`**, dejando `hpa.yaml` intacto con los valores originales (ver desviaciones):

```yaml
minReplicas: 1      # antes era 2
maxReplicas: 4      # antes era 6
averageUtilization: 30  # antes era 50
```

```powershell
kubectl apply -f hpa-modificado.yaml
kubectl get hpa
# Terminal 1: carga sobre /stress ; Terminal 2: kubectl get hpa -w
```

### Evidencia real — `evidencias/actividad4-parte1-aplicar.txt`

```
=== kubectl apply -f hpa-modificado.yaml ===
horizontalpodautoscaler.autoscaling/balanceo-app-hpa configured

=== kubectl get hpa (nuevos MINPODS=1 MAXPODS=4 y target 30%) ===
NAME               REFERENCE                 TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/30%   1         4         2          13m
```

`MINPODS=1`, `MAXPODS=4` y objetivo `30%` — la captura requerida por la guía.

### Evidencia real — `evidencias/actividad4-parte2-observacion.txt`

Salida de `kubectl get hpa -w` cubriendo el ciclo completo (aplicación del cambio → bajada a 1 → carga → tope de 4 → vuelta a 1):

```
NAME               REFERENCE                 TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/30%   1         4         2          13m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/30%   1         4         2          13m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/30%   1         4         1          14m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 243%/30%   1         4         1          14m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 243%/30%   1         4         4          15m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 221%/30%   1         4         4          16m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/30%     1         4         4          17m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/30%     1         4         4          22m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/30%     1         4         1          22m
```

Los cuatro eventos `SuccessfulRescale` acumulados a lo largo de las actividades 3 y 4 resumen todo el recorrido del autoescalado:

```
Normal   SuccessfulRescale   17m                 horizontal-pod-autoscaler  New size: 6; reason: cpu resource utilization (percentage of request) above target
Normal   SuccessfulRescale   10m                 horizontal-pod-autoscaler  New size: 2; reason: All metrics below target
Normal   SuccessfulRescale   8m1s                horizontal-pod-autoscaler  New size: 4; reason: cpu resource utilization (percentage of request) above target
Normal   SuccessfulRescale   56s (x2 over 9m4s)  horizontal-pod-autoscaler  New size: 1; reason: All metrics below target
```

Estado final, con una sola réplica de la app (el nuevo `minReplicas: 1` en acción):

```
NAME               REFERENCE                 TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/30%   1         4         1          22m

NAME                            READY   STATUS    RESTARTS      AGE
balanceo-app-597bc76778-gc72b   1/1     Running   1 (20m ago)   23m
mongo-5c8dfd89bd-c4dpt          1/1     Running   0             23m
```

Condición `ScalingLimited` capturada mientras el HPA estaba topado en 4 con el CPU al 243%:

```
  resource cpu on pods  (as a percentage of request):  243% (243m) / 30%
Min replicas:                                          1
Max replicas:                                          4
Deployment pods:                                       4 current / 4 desired
  ScalingLimited  True    TooManyReplicas      the desired replica count is more than the maximum replica count
```

### Respuestas

**1. Con `averageUtilization: 30`, ¿escala más rápido o más lento? ¿Por qué?**

Escala **más rápido**, en el sentido de que **reacciona antes y con más agresividad**, aunque la mecánica temporal del HPA no cambia en absoluto.

Hay que separar dos cosas que la palabra "rápido" mezcla:

- **La cadencia no cambia.** El bucle sigue evaluando cada 15 s y las métricas siguen teniendo la misma latencia. El HPA no consulta más a menudo por bajar el umbral.
- **El disparo se adelanta y la magnitud crece.** Con objetivo 30% en lugar de 50%, basta un consumo de **30m por pod** (en vez de 50m) para superar el umbral, así que una carga menor ya provoca escalado. Y como el objetivo está en el denominador del algoritmo, el mismo consumo pide **más réplicas**: con 1 pod al 243%, `ceil(1 × 243/30) = 9` réplicas; con el objetivo antiguo de 50% habría pedido `ceil(1 × 243/50) = 5`.

La evidencia lo muestra de forma contundente: el HPA saltó de **1 a 4 réplicas en un solo paso**, agotando el tope de golpe. Con el umbral al 50% habría pedido 5 (también topado, pero el margen sobre el tope habría sido menor).

El precio de bajar el umbral es que el sistema se vuelve más nervioso: se escala ante picos que quizá no lo merecen, se consumen más recursos y se está más expuesto al flapping. Un objetivo bajo equivale a decir "prefiero pagar capacidad de sobra antes que arriesgar latencia".

**2. ¿Qué pasó con el mínimo al bajar `minReplicas` a 1? ¿Cuándo lo verías reducirse a 1?**

Ocurrió exactamente lo que pregunta la guía, y quedó capturado: el clúster estaba en 2 réplicas con el CPU al 2%, y poco después de aplicar el cambio **bajó a 1 réplica**:

```
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/30%   1         4         2          13m
balanceo-app-hpa   Deployment/balanceo-app   cpu: 2%/30%   1         4         1          14m
```

Antes del cambio, esas 2 réplicas no se mantenían porque hiciera falta CPU (el 2% pedía claramente 1 pod: `ceil(2 × 2/50) = 1`), sino porque **`minReplicas: 2` actuaba como suelo**. En la Actividad 3 esto se ve en la condición `ScalingLimited: True / TooFewReplicas — the desired replica count is less than the minimum replica count`: el HPA ya quería bajar a 1 y no le dejaban. Al levantar el suelo a 1, la recomendación que ya existía pudo aplicarse.

La bajada fue rápida en este caso porque la ventana de estabilización de 5 minutos ya había expirado (la carga llevaba parada desde las 19:28:45 y el cambio se aplicó hacia las 19:36). Si hubiera aplicado `minReplicas: 1` justo después de un pico, habría tenido que esperar los 300 s de rigor.

Y eso es exactamente lo que se observó en el **segundo** descenso a 1, ya con carga previa de por medio: la carga se detuvo a las 19:38:04 y no bajó de 4 a 1 hasta las ~19:45:1x, es decir, unos **7 minutos** después (latencia de métrica + los 300 s de ventana). El evento `SuccessfulRescale ... New size: 1 (x2 over 9m4s)` recoge los dos descensos a 1 réplica.

En resumen, se ve reducido a 1 cuando se cumplen a la vez: el CPU medio está lo bastante bajo como para que el algoritmo recomiende 1, esa recomendación se sostiene durante toda la ventana de estabilización de 5 minutos, y ningún otro límite lo impide.

**Implicación práctica importante:** `minReplicas: 1` elimina la redundancia. Con un solo pod, cualquier incidente (el borrado de la Actividad 2, un fallo de liveness, el drenaje del nodo) deja el servicio **sin ninguna instancia** durante los ~15 s que tarda el reemplazo en estar `Ready`. En la Actividad 2 la caída fue transparente precisamente porque había otras 2 réplicas sirviendo. Por eso `minReplicas: 1` es razonable en desarrollo y desaconsejable para un servicio productivo con SLA.

**3. ¿Qué impacto tiene reducir `maxReplicas` de 6 a 4 en un escenario de mucha carga?**

El impacto es que **el techo de capacidad baja un 33%** y, por tanto, el punto en el que el servicio empieza a degradarse llega antes. No lo deduzco: el clúster lo dejó por escrito.

Con 4 réplicas y el CPU al 243%, el algoritmo pedía `ceil(4 × 243/30) = 33` réplicas. El HPA no pudo dárselas y lo declaró explícitamente:

```
ScalingLimited  True    TooManyReplicas      the desired replica count is more than the maximum replica count
```

Cuando el HPA queda topado, deja de haber autoescalado real: la carga excedente no desaparece, se traduce en que **cada pod trabaja por encima de su request**, el cgroup lo estrangula al llegar a `limits.cpu: 300m`, y a partir de ahí crece la latencia, se llenan las colas y eventualmente aparecen timeouts. El HPA queda inerte, mirando cómo el objetivo se incumple sin poder hacer nada.

Ahora bien, `maxReplicas` no es un valor a maximizar. Es una **red de seguridad deliberada**, y ponerlo alto tiene sus propios peligros:

- **Protege el clúster.** Con 6 pods × 300m ya se rozaba la capacidad de un nodo de 4 CPUs; sin tope, un bucle de peticiones podría provocar `Pending` por falta de recursos o desalojos que afecten a otras cargas.
- **Contiene el gasto.** En un cloud real, un tope alto ante un pico anómalo (o un ataque) se traduce en una factura desbocada.
- **Protege las dependencias.** Más réplicas de Flask significan más conexiones concurrentes contra **la única instancia de MongoDB** de este proyecto. Escalar el frontend sin límite puede tumbar el backend compartido y empeorar el incidente en lugar de resolverlo — el cuello de botella se desplaza, no se elimina.

La decisión correcta no es "6 mejor que 4", sino dimensionar el tope según la capacidad real del clúster y de las dependencias, aceptando que por encima de cierta carga hay que degradar de forma controlada.

**4. En un sistema productivo, ¿qué criterios usarías para `minReplicas`, `maxReplicas` y `averageUtilization`?**

Ninguno de los tres debería salir de la intuición. Los criterios que aplicaría:

**`minReplicas`** — lo determina la disponibilidad requerida, no el coste:
- Nunca 1 para un servicio con SLA: no tolera fallo de pod ni de nodo. Mínimo **2**, y preferiblemente **3** si se quiere sobrevivir a la pérdida de una zona de disponibilidad manteniendo capacidad.
- Debe cubrir el **tráfico del valle** sin depender del autoescalado, porque escalar tarda (latencia de métrica + ventana + arranque del pod). Si tu pico matinal llega en 30 s y tu pod tarda 60 s en estar listo, el HPA llega tarde: hay que partir de una base suficiente.
- Coordinarlo con un **PodDisruptionBudget** para que los mantenimientos (drenajes de nodo, upgrades) no reduzcan las réplicas por debajo del mínimo tolerable.

**`maxReplicas`** — es un límite de contención, se dimensiona por el eslabón más débil:
- Por la **capacidad real del clúster**: `max × limits.cpu` debe caber en los nodos disponibles, dejando margen para otras cargas.
- Por el **cuello de botella aguas abajo**: el límite de conexiones de la base de datos, el rate limit de una API externa, el pool de conexiones. De poco sirve tener 50 pods si MongoDB acepta 100 conexiones y cada pod abre 10.
- Por **presupuesto**: fijar el gasto máximo aceptable ante un pico anómalo.
- Como regla operativa: **2-3× el pico histórico observado**, revisándolo periódicamente con datos reales, no con estimaciones.

**`averageUtilization`** — sale de la latencia objetivo, no de una cifra redonda:
- El criterio real es: **¿a qué utilización empieza a degradarse mi p99 de latencia?** Eso se descubre con pruebas de carga, no adivinando. Se fija el objetivo por debajo de ese punto de inflexión.
- Debe dejar **margen para el tiempo de reacción**: entre que se cruza el umbral y el pod nuevo sirve tráfico pasan fácilmente 60-90 s. El colchón entre el objetivo y la saturación tiene que absorber el crecimiento de carga durante esa ventana.
- Valores típicos: **60-70%** para servicios con carga estable y predecible; **40-50%** para cargas con picos bruscos, donde interesa reaccionar antes.
- Depende críticamente de que **`requests.cpu` esté bien ajustado**, porque el porcentaje se calcula sobre él. Un request inflado hace que el HPA nunca vea presión (y nunca escale); uno demasiado bajo lo hace escalar sin necesidad. En este proyecto, con `request: 100m` y `limit: 300m`, el ratio 1:3 es amplio y hace que los porcentajes superen fácilmente el 100%.

**Consideraciones adicionales que en producción son decisivas:**
- **El CPU rara vez es la métrica correcta.** Escalar por CPU está bien para cargas de cómputo como este `/stress`, pero un servicio real suele estar limitado por I/O. Es más útil escalar por métricas de negocio (peticiones por segundo, profundidad de cola, latencia p99) usando `custom.metrics.k8s.io` o KEDA.
- **Ajustar el `behavior`** del HPA (disponible en `autoscaling/v2`, que es la API que usa este proyecto): políticas explícitas de `scaleUp`/`scaleDown` en lugar de los defaults, por ejemplo permitir subidas agresivas y bajadas de máximo un 10% cada minuto.
- **Combinarlo con Cluster Autoscaler**: el HPA crea pods, pero si no hay nodos donde ponerlos se quedan en `Pending`. Ambos niveles de escalado deben dimensionarse juntos.
- **Verificar el `terminationGracePeriod` y usar un `preStop` hook** para que el scale-down no corte peticiones en vuelo.

---

## Desviaciones respecto a la guía

Se documentan todas las diferencias entre lo que pide `EJECUCION.md`/`ACTIVIDAD.md` y lo que realmente se hizo, con su justificación técnica.

**1. Perfil `balanceo` en lugar del perfil `minikube` por defecto.**
La guía dice `minikube start`. El perfil `minikube` preexistente en esta máquina **no arrancaba**: su kubelet estaba en crashloop (501 reinicios registrados) por un `bootstrap-kubelet.conf` ausente, lo que impedía que el apiserver llegara a aparecer:

```
kubelet[28368]: E0717 00:15:32.280434 run.go:72] "command failed" err="failed to run Kubelet: unable to load bootstrap kubeconfig: stat /etc/kubernetes/bootstrap-kubelet.conf: no such file or directory"
minikube: ❌ Exiting due to K8S_APISERVER_MISSING: wait 6m0s for node: wait for apiserver proc: apiserver process never appeared
```

La solución habitual (`minikube delete`) habría destruido cargas de otras prácticas que ese perfil contenía (`nextcloud`, `mariadb`). Se optó por **crear un perfil nuevo y aislado** (`minikube start -p balanceo`), que arrancó sin incidencias, dejando el perfil original intacto y simplemente detenido. Todos los comandos `kubectl` de esta práctica actúan contra el contexto `balanceo`.

**2. Imagen construida localmente en vez de descargada de Docker Hub.**
Los YAML referencian `amesitos/balanceo-app:v4`. Siguiendo la indicación de construir dentro del entorno Docker de minikube, se hizo `eval $(minikube -p balanceo docker-env)` + `docker build -t amesitos/balanceo-app:v4 .`, de modo que la imagen se genera desde el `Dockerfile` y el `app.py` de este repositorio. El evento `Container image "amesitos/balanceo-app:v4" already present on machine` confirma que Kubernetes usó la imagen local sin contactar con el registro. No fue necesario modificar el `Deployment`.

**3. `minikube service --url` en lugar de la IP del `LoadBalancer`.**
Tal y como se anticipaba, el `Service` de tipo `LoadBalancer` se quedó permanentemente en `EXTERNAL-IP: <pending>`, porque minikube no tiene un controlador de balanceadores cloud que asigne IPs externas. Se expuso con `minikube service balanceo-app-svc -p balanceo --url`, que devolvió `http://127.0.0.1:57560`. Ese puerto (asignado dinámicamente) sustituye al `XXXXX` de los comandos de la guía. La alternativa habría sido `minikube tunnel` (que sí asigna una IP externa simulada, pero requiere privilegios de administrador y una terminal dedicada).

**4. Se descartó `kubectl port-forward` para las pruebas de balanceo.**
Inicialmente se levantó un `kubectl port-forward service/balanceo-app-svc`, pero **se desechó a propósito**: a pesar de apuntar a un `Service`, `port-forward` resuelve el selector una sola vez y **túnela todo el tráfico a un único pod**, sin pasar por kube-proxy. Con él, las 10 peticiones de la Actividad 1 habrían respondido siempre desde el mismo pod y la demostración de balanceo habría sido falsa. `minikube service` sí atraviesa el `NodePort` y por tanto el balanceo real de kube-proxy. Esta es una diferencia importante y fácil de pasar por alto.

**5. Carga generada con 6 clientes en paralelo (`curl`) en vez de un único bucle de `Invoke-RestMethod`.**
La guía propone un solo bucle secuencial. Un único cliente secuencial mantiene **una sola petición en vuelo**, de forma que a lo sumo un pod trabaja a la vez: el CPU **medio entre las réplicas** (que es lo que mide el HPA) apenas se movería y el escalado podría no dispararse nunca. Se lanzaron **6 bucles concurrentes** contra el mismo endpoint `/stress` para saturar todas las réplicas simultáneamente. Es la misma petición y el mismo endpoint que pide la guía; solo cambia la concurrencia. Cada petición a `/stress` tarda unos **6,5 segundos** (medido con `time curl`), lo que confirma que la carga es genuinamente de CPU.

**6. `hpa.yaml` conservado con los valores originales; se creó `hpa-modificado.yaml`.**
La Actividad 4 pide editar `hpa.yaml` y aplicarlo. Para no dejar el repositorio del grupo creador alterado, los valores nuevos (`minReplicas: 1`, `maxReplicas: 4`, `averageUtilization: 30`) se pusieron en un archivo aparte, **`hpa-modificado.yaml`**, y se aplicó con `kubectl apply -f hpa-modificado.yaml`. El efecto sobre el clúster es **idéntico** al que pide la guía: como el `metadata.name` es el mismo (`balanceo-app-hpa`), `apply` actualiza el recurso existente (`horizontalpodautoscaler.autoscaling/balanceo-app-hpa configured`, nótese *configured* y no *created*). El `diff` entre ambos archivos está recogido en `evidencias/actividad4-parte1-aplicar.txt`. Así, `hpa.yaml` queda con los valores originales y el cambio de la Actividad 4 queda documentado y reproducible.

**7. Capturas de pantalla sustituidas por salidas de terminal.**
Se recogen íntegras en `evidencias/*.txt`, tal como se indicó en la nota metodológica inicial.

**8. Limitación reconocida en `kubectl top` durante el pico.**
Al ejecutar `kubectl top pods` con las 6 réplicas activas, la salida solo listó **3 de los 6 pods**: los 3 recién creados aún no tenían muestras publicadas por el metrics-server. La salida se conserva tal cual, con la limitación anotada, en lugar de completarla con datos inventados.

---

## Conexión con el bloque temático: Cloud y Edge-cloud

### Dónde encaja esta práctica en el modelo de servicio (IaaS / PaaS / SaaS)

Esta práctica se sitúa de lleno en la frontera entre **IaaS y PaaS**, y resulta útil precisamente porque obliga a ver la costura entre ambos.

- **IaaS (Infrastructure as a Service)** es la capa que aquí simula minikube: el nodo, sus 4 CPUs y 4 GB de RAM, la red del contenedor. En un cloud real serían instancias EC2, máquinas virtuales de Azure o Compute Engine. Lo característico del IaaS es que **el dimensionado y el ciclo de vida de la máquina son responsabilidad del usuario**; que `maxReplicas: 6` no quepa en un nodo de 4 CPUs es un problema de IaaS.
- **PaaS (Platform as a Service)** es el propio Kubernetes: la capa que recibe una declaración de intención (`replicas: 3`, `averageUtilization: 50`) y se encarga de materializarla — programar contenedores, reponer los caídos, balancear tráfico, escalar. El usuario deja de gestionar máquinas y pasa a gestionar **estado deseado**. Un clúster gestionado (EKS, AKS, GKE) lleva esto más lejos al operar también el control plane.
- **SaaS (Software as a Service)** sería el producto final expuesto al usuario. En este proyecto, el `/dashboard` de la app Flask sería el embrión: el usuario consume una funcionalidad sin conocer ni pods, ni nodos, ni HPA.

La lección de arquitectura que deja la práctica es que **cada capa oculta la de abajo pero no la elimina**. El HPA (PaaS) prometió escalar y, al llegar a `TooManyReplicas`, la realidad del IaaS (no hay más CPU) volvió a asomar. Las abstracciones cloud son excelentes hasta el punto exacto en que se agota el recurso físico subyacente — y ese punto hay que conocerlo, no ignorarlo.

También ilustra el eje **CapEx → OpEx** que define el cloud: el autoescalado solo tiene sentido económico si pagas por uso. Reducir de 6 a 2 réplicas en 5 minutos ahorra dinero real en un cloud, mientras que en un datacenter propio los servidores ya están comprados y apagados no reembolsan nada.

Merece la pena señalar dónde encajan los otros modelos del bloque:
- **Serverless / FaaS** sería el paso siguiente en abstracción: el endpoint `/stress` como función que escala de 0 a N sin que exista el concepto de réplica. Lo que se gana es no gestionar `minReplicas`; lo que se paga es el *cold start* — exactamente el mismo problema de los ~15 s de arranque que medí en la Actividad 2, pero en la ruta crítica de la primera petición. `minReplicas: 2` es, en el fondo, la versión Kubernetes de "mantener las funciones calientes".
- **CaaS** describe bien lo que hicimos: consumimos contenedores como unidad de despliegue sin tratar con el SO del nodo.

### Qué cambiaría en un escenario Edge (y qué distingue Edge de Fog)

Antes de la comparación, la distinción del bloque: **Edge** es cómputo en el extremo mismo de la red, en o junto al dispositivo que genera los datos (una pasarela industrial, una cámara, un router 5G) — latencias de milisegundos, recursos muy escasos. **Fog** es una capa intermedia entre el edge y el cloud (micro-datacenters regionales, la estación base) que agrega datos de muchos nodos edge, con más capacidad y algo más de latencia. Cloud es el datacenter centralizado: recursos casi ilimitados, latencia alta.

Si este mismo proyecto se llevara al edge, prácticamente cada decisión de diseño cambiaría:

**1. La topología: de un clúster a muchos.**
Hoy tenemos un clúster, un nodo, un `Service` que balancea entre pods locales. En el edge habría **decenas o cientos de clústeres pequeños**, uno por ubicación, cada uno con 1-3 nodos. El balanceo dejaría de ser un problema local (kube-proxy repartiendo entre 3 pods) y pasaría a ser **geográfico**: enrutar a cada usuario al nodo edge más cercano mediante DNS geográfico o Anycast. El `Service LoadBalancer` de este proyecto resuelve el "qué pod"; en el edge el problema previo es "qué ubicación".

**2. La distribución: de `kubectl apply` a GitOps.**
Aquí desplegué a mano contra un clúster. Con cientos de clústeres edge eso es inviable: se pasaría a un modelo **GitOps** (Flux, Argo CD) donde cada clúster sincroniza su estado desde un repositorio, o a distribuciones pensadas para el caso, como **K3s, MicroK8s o KubeEdge**, cuyo control plane cabe en cientos de MB en lugar de gigas. Los 4 GB que consumió minikube no están disponibles en una pasarela industrial.

**3. El estado: el punto que rompe.**
Esta es la diferencia más profunda, y la práctica la deja servida. Todo el diseño se apoya en **una MongoDB central compartida**: es lo que permite que el contador no se resetee. En el edge esa premisa se cae, porque el enlace con el cloud es de alta latencia, caro (a menudo tarificado) e **intermitente por diseño**. Las opciones serían:
- **Réplica local por ubicación** con sincronización asíncrona hacia el cloud, aceptando **consistencia eventual**. El contador "global" dejaría de ser exacto en tiempo real; sería la suma diferida de contadores locales.
- **CRDTs** o contadores conmutativos, que permiten sumar sin coordinación y convergen al reconectar.
- **Procesar en el edge y enviar solo agregados** al cloud (por ejemplo, "1.200 peticiones en la última hora" en vez de cada evento).

Dicho de otro modo: la app Flask está lista para el edge (es stateless y se replica sin problema), pero **la arquitectura de datos no lo está**. En el edge se cambia consistencia fuerte por disponibilidad y autonomía — CAP deja de ser un ejercicio teórico y pasa a ser la decisión de diseño principal.

**4. La auto-reparación: sin red que te rescate.**
La Actividad 2 funcionó porque el control plane estaba sano y disponible. Un nodo edge puede quedar **desconectado del control plane durante horas**. Necesita seguir funcionando en modo autónomo: el kubelet debe mantener los pods vivos sin apiserver (modo standalone con static pods), y el diseño debe asumir particiones de red como estado normal, no como incidente.

**5. El autoescalado: de horizontal a inexistente.**
El HPA parte de una premisa que en el edge no se cumple: que hay capacidad de sobra donde crecer. En un nodo edge con 2 núcleos, escalar de 1 a 6 réplicas sencillamente **no es una opción física**. En su lugar:
- Se prioriza el **escalado vertical** o, directamente, el dimensionado fijo.
- Se recurre al ***offloading***: cuando el nodo edge se satura, la carga excedente se deriva a la capa fog o al cloud — un patrón híbrido donde el "autoescalado" consiste en decidir *dónde* se ejecuta el trabajo, no *cuántas* copias hay.
- Las métricas que importan cambian: no solo CPU, sino **energía, temperatura y ancho de banda disponible**. En un dispositivo alimentado por batería, escalar por CPU es directamente contraproducente.
- La `PriorityClass` se vuelve central: con recursos escasos hay que decidir explícitamente qué se desaloja cuando no cabe todo.

**6. La motivación: por qué se hace.**
Aquí el escalado busca **rendimiento y coste**. En el edge la razón de existir suele ser **la latencia física** (un vehículo autónomo o un brazo robótico no pueden esperar 80 ms de ida y vuelta al cloud), **el volumen de datos** (mandar vídeo crudo de 500 cámaras al cloud es inviable en ancho de banda y precio) o la **soberanía del dato** (normativa que obliga a procesar datos personales o sanitarios localmente). Son restricciones ajenas a lo que optimiza el HPA.

**Resumen de la comparación:**

| Aspecto | Este proyecto (Cloud) | Escenario Edge |
|---|---|---|
| Clústeres | 1 | Decenas/cientos, uno por ubicación |
| Recursos por nodo | 4 CPU / 4 GB | 1-2 CPU / 512 MB-2 GB |
| Distribución K8s | minikube / K8s completo | K3s, MicroK8s, KubeEdge |
| Conectividad | Permanente y fiable | Intermitente por diseño |
| Estado | MongoDB central, consistencia fuerte | Local + sync asíncrono, consistencia eventual |
| Balanceo | kube-proxy entre pods locales | DNS geográfico / Anycast entre ubicaciones |
| Escalado | HPA horizontal 2→6 | Dimensionado fijo + offloading a fog/cloud |
| Métrica de escalado | CPU | CPU, energía, temperatura, ancho de banda |
| Motivación | Coste y rendimiento | Latencia, volumen de datos, soberanía |
| Despliegue | `kubectl apply` manual | GitOps (Flux/Argo CD) |

La conclusión que me llevo es que Kubernetes aporta al edge su modelo declarativo y su capacidad de reconciliación —que son exactamente lo que hace falta cuando no hay un operador humano en cada ubicación—, pero **las premisas que hacen elegante a este proyecto (una BD central, conectividad permanente, capacidad elástica) son justo las que el edge no puede dar por sentadas**.

---

## Limpieza del clúster

Siguiendo la sección de limpieza de `EJECUCION.md`:

```powershell
kubectl delete -f hpa-modificado.yaml
kubectl delete -f app-deployment.yaml
kubectl delete -f mongo-deployment.yaml
minikube stop -p balanceo
```

La evidencia de la limpieza está en `evidencias/99-limpieza.txt`. El clúster se **detuvo** (`minikube stop`), no se borró, de modo que puede volver a levantarse con `minikube start -p balanceo` sin repetir todo el aprovisionamiento. El perfil `minikube` original del usuario quedó igualmente detenido y sin modificar.

## Estado final de los archivos

| Archivo | Estado |
|---|---|
| `hpa.yaml` | **Sin modificar** — conserva los valores originales (`minReplicas: 2`, `maxReplicas: 6`, `averageUtilization: 50`) |
| `hpa-modificado.yaml` | **Nuevo** — valores de la Actividad 4 (`minReplicas: 1`, `maxReplicas: 4`, `averageUtilization: 30`) |
| `app-deployment.yaml`, `mongo-deployment.yaml`, `app.py`, `Dockerfile` | Sin modificar |
| `entregable.md` | Este documento |
| `evidencias/` | Salidas de terminal reales de todas las actividades |
