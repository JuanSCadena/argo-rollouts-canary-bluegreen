# Taller Argo Rollouts · Canary y Blue/Green

Despliegue progresivo en Kubernetes con **Argo Rollouts**: se libera una versión
nueva de la aplicación por etapas (Canary de 20 % en 20 %) o en paralelo
(Blue/Green), con pausas, promoción manual y rollback.

## Versiones de la aplicación

| Versión | Imagen | Color en la interfaz |
|---|---|---|
| v1 (estable) | `argoproj/rollouts-demo:blue` | Azul |
| v2 (nueva) | `argoproj/rollouts-demo:yellow` | Amarillo |
| v3 (con fallas, para simular un problema) | `argoproj/rollouts-demo:bad-red` | Rojo, con errores HTTP 500 |

## Estructura

```
canary/
├── namespace.yaml   Namespace rollouts-canary
├── rollout.yaml     Rollout con estrategia Canary (5 réplicas, pasos de 20 %)
└── service.yaml     Service NodePort 30081
bluegreen/
├── namespace.yaml   Namespace rollouts-bluegreen
├── rollout.yaml     Rollout con estrategia Blue/Green y promoción manual
└── services.yaml    Services active (30082) y preview (30083)
```

## Estrategia Canary

Se usa un recurso `Rollout` en lugar de un `Deployment`. Con 5 réplicas, cada
Pod representa el 20 % del tráfico:

| Paso | Acción | Tipo de pausa |
|---|---|---|
| 1 | `setWeight: 20` → 1 Pod v2, 4 Pods v1 | |
| 2 | `pause: {}` | Indefinida: espera `promote` manual |
| 3 | `setWeight: 40` | |
| 4 | `pause: {duration: 60s}` | 60 s para validar |
| 5 | `setWeight: 60` | |
| 6 | `pause: {duration: 60s}` | 60 s para validar |
| 7 | `setWeight: 80` | |
| 8 | `pause: {}` | Indefinida: última validación manual |
| — | 100 % v2 | |

## Estrategia Blue/Green

- `activeService` recibe el tráfico real (versión azul).
- `previewService` apunta a la versión nueva (verde) para probarla antes.
- `autoPromotionEnabled: false` obliga a promover manualmente.
- `scaleDownDelaySeconds: 30` mantiene la versión anterior 30 s por si hay que volver.

## Requisitos

```bash
# Controlador de Argo Rollouts
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# Plugin de kubectl
brew install argoproj/tap/kubectl-argo-rollouts
```

## Demostración Canary

```bash
kubectl apply -f canary/
kubectl argo rollouts get rollout app-canary -n rollouts-canary --watch

# Nueva versión v2: se detiene en el 20 %
kubectl argo rollouts set image app-canary app=argoproj/rollouts-demo:yellow -n rollouts-canary

# Promoción manual al siguiente paso (40 %, luego 60 % y 80 % por tiempo)
kubectl argo rollouts promote app-canary -n rollouts-canary
# En el 80 % se vuelve a promover para llegar al 100 %
kubectl argo rollouts promote app-canary -n rollouts-canary
```

## Rollback

```bash
# Simular un problema: v3 devuelve errores HTTP 500
kubectl argo rollouts set image app-canary app=argoproj/rollouts-demo:bad-red -n rollouts-canary

# Con la v3 al 20 % se detectan los errores → abortar: todo el tráfico vuelve a la versión estable
kubectl argo rollouts abort app-canary -n rollouts-canary

# Volver a la revisión anterior en el manifiesto del Rollout
kubectl argo rollouts undo app-canary -n rollouts-canary
```

## Demostración Blue/Green

```bash
kubectl apply -f bluegreen/
kubectl argo rollouts set image app-bluegreen app=argoproj/rollouts-demo:green -n rollouts-bluegreen
# active → azul, preview → verde
kubectl argo rollouts promote app-bluegreen -n rollouts-bluegreen
# active → verde; azul se elimina 30 s después
```

## Dashboard

```bash
kubectl argo rollouts dashboard   # http://localhost:3100
```

---

## Evidencias de la ejecución

Clúster local **k3s v1.35** (Colima), controlador y plugin de Argo Rollouts
**v1.10**. Todas las capturas están en [`docs/capturas/`](docs/capturas/) y son
la salida real de los comandos.

### 1. Instalación y versión estable (v1 azul)

| | |
|---|---|
| ![](docs/capturas/01-controlador-instalado.png) | ![](docs/capturas/03-canary-v1-estable.png) |
| Controlador, plugin y CRDs instalados | Rollout `app-canary` con 5 Pods v1 |
| ![](docs/capturas/04-app-v1-azul.png) | ![](docs/capturas/05-dashboard-v1.png) |
| La aplicación responde 100 % azul | Dashboard con los 8 pasos del Canary |

### 2. Canary de 20 % en 20 % con pausas

| Etapa | Qué se observa | Captura |
|---|---|---|
| 20 % | `set image` a v2; el Rollout se pausa solo (`pause: {}`) | [07](docs/capturas/07-canary-20.png), [09](docs/capturas/09-dashboard-20.png) |
| 20 % | La interfaz mezcla azul y amarillo | [08](docs/capturas/08-app-20-amarillo.png) |
| 20 % | 100 peticiones: **81 azul / 19 amarillo** | [10](docs/capturas/10-trafico-20.png) |
| 40 % | `promote` manual | [11](docs/capturas/11-promote-40.png) |
| 40 % | Pausa automática de 60 s | [12](docs/capturas/12-canary-40-pausa-60s.png), [13](docs/capturas/13-dashboard-40.png) |
| 60 % | Pausa de 60 s; 100 peticiones: **43 azul / 57 amarillo** | [14](docs/capturas/14-canary-60.png) |
| 80 % | Pausa indefinida para la última validación | [15](docs/capturas/15-canary-80.png), [16](docs/capturas/16-app-80.png), [17](docs/capturas/17-dashboard-80.png) |
| 100 % | `promote` final: v2 es la nueva estable; **100 / 100 amarillo** | [18](docs/capturas/18-canary-100.png), [19](docs/capturas/19-app-100.png) |

![Canary al 20 %](docs/capturas/08-app-20-amarillo.png)

### 3. Problema simulado y rollback

1. Se publica v3 `bad-red` ([20](docs/capturas/20-set-image-bad-red.png)). Al 20 % aparecen errores: **19 respuestas HTTP 500 de 100** ([21](docs/capturas/21-canary-bad-red-20.png), [22](docs/capturas/22-app-errores.png), [23](docs/capturas/23-dashboard-bad-red.png)).
2. `abort`: el 100 % del tráfico vuelve a v2 al instante y el Rollout queda `Degraded`. Resultado: **100 respuestas HTTP 200** ([24](docs/capturas/24-abort.png), [25](docs/capturas/25-dashboard-abort.png)).
3. `undo`: el manifiesto del Rollout vuelve a la imagen estable y el estado pasa a `Healthy` ([26](docs/capturas/26-undo.png)).

| Errores con v3 al 20 % | Después del abort |
|---|---|
| ![](docs/capturas/22-app-errores.png) | ![](docs/capturas/24-abort.png) |

### 4. Blue/Green con promoción manual

| Paso | Active (producción) | Preview | Captura |
|---|---|---|---|
| Despliegue inicial | v1 azul | v1 azul | [27](docs/capturas/27-bg-aplicar.png), [28](docs/capturas/28-bg-v1-activa.png) |
| `set image` a verde | v1 azul | **v2 verde** | [29](docs/capturas/29-bg-set-image-green.png), [30](docs/capturas/30-bg-preview-vs-active.png), [33](docs/capturas/33-bg-dashboard.png) |
| `promote` | **v2 verde** | v2 verde | [34](docs/capturas/34-bg-promote.png), [35](docs/capturas/35-bg-active-verde.png) |
| 30 s después | v2 verde | v2 verde; v1 `ScaledDown` | [36](docs/capturas/36-bg-scale-down.png) |

| Service active (azul) | Service preview (verde) |
|---|---|
| ![](docs/capturas/31-bg-active-azul.png) | ![](docs/capturas/32-bg-preview-verde.png) |

## Conclusiones

- **Canary** reduce el riesgo: solo una parte de los usuarios ve la versión nueva y el porcentaje sube por etapas. Las pausas indefinidas permiten validar a mano y las pausas con tiempo avanzan solas.
- Ante un problema, `abort` devuelve el tráfico a la versión estable **en segundos**, sin volver a desplegar.
- **Blue/Green** permite probar la versión completa en `preview` antes de cambiar todo el tráfico de una vez. Necesita el doble de Pods mientras conviven las dos versiones.
