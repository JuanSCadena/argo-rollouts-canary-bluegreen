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
