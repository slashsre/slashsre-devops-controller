# TODO

## 1. Probar en local (prioridad)

Objetivo: probar el controller de punta a punta en un clúster `kind`, sin AWS ni cuentas reales.

> ⚠️ `make run` usa el contexto actual de tu kubeconfig. Antes de ejecutarlo, comprueba con
> `kubectl config current-context` que apunta a `kind-slashsre` y no a un clúster real.

Pasos detallados en [localTest/README.md](localTest/README.md).

- [x] Crear el clúster con `localTest/kind-configuration.yaml` (2 nodos arm64, containerd 2.3)
- [x] Instalar los CRDs y validar los ejemplos y las reglas CEL contra un API server real
- [x] Sacar los objetos de Flux de `config/samples` (fallaban sin Flux instalado) → `config/samples/flux-notification.yaml`
- [x] Imagen multi-arquitectura (amd64 + arm64) en el CI con compilación cruzada en el Dockerfile
- [x] Overlay `localTest/kustomization.yaml` con `imagePullSecrets: [ghcr-pull]`
- [x] Desplegar el controller en kind con una imagen local (`kind load`): leader election, HTTP y workers OK
- [x] **AlertRemediation**: una alerta falsa borra el pod y actualiza el estado
- [x] **PostDeployTest**: un evento de Flux falso crea el Job
- [ ] Subir los cambios del CI y desplegar desde GHCR con el secret `ghcr-pull`
- [ ] **AlertRemediation** con `RolloutRestart` y el botón "Ejecutar" de la UI
- [ ] **QueueTriggeredJob** y **NodeLifecycleRule**: probar contra un emulador local de SQS (necesita el punto 2)
- [ ] Revisar la `kind-configuration.yaml`: `podSubnet` 172.24.0.0/16 puede chocar con redes de Docker; el parche `registry.mirrors` no aplica en containerd 2.x (usar `certs.d` si se quiere registry); los puertos 80/443 solo hacen falta con ingress
- [ ] Automatizarlo: targets `make kind-up` / `make kind-deploy` / `make kind-down` y una carpeta con payloads de ejemplo (alerta, evento de Flux, evento Spot, lifecycle hook)
- [ ] Redirigir los logs de klog (leader election) al logger zap para que todo salga en JSON

## 2. Campo `endpoint` en las colas

- [ ] Añadir `spec.queue.endpoint` / `spec.source.endpoint` opcional a `QueueSource`
- [ ] Usarlo en el provider `aws-sqs` (`BaseEndpoint` del SDK v2) para apuntar a un emulador local
- [ ] Permitir credenciales estáticas de prueba en local (variables de entorno `AWS_*`)
- [ ] Tests unitarios y un ejemplo en `config/samples`

## 3. `CompleteLifecycleAction` en los lifecycle hooks del ASG

Ahora el hook espera a su timeout aunque el drenado ya haya terminado.

- [ ] Guardar `LifecycleHookName`, `AutoScalingGroupName` y `LifecycleActionToken` en el evento parseado
- [ ] Opción `spec.completeLifecycleAction: true` en `NodeLifecycleRule`
- [ ] Llamar a `CompleteLifecycleAction` (resultado `CONTINUE`) al terminar el drenado, incluso si falla
- [ ] Documentar el permiso IAM `autoscaling:CompleteLifecycleAction`

## 4. Tests de integración con envtest

- [ ] Configurar `setup-envtest` en el Makefile
- [ ] Tests contra un API server real: validación de CRDs (CEL), reconcile de `QueueTriggeredJob`, owner references y garbage collection
- [ ] Ejecutarlos en el CI

## 5. Chart de Helm

- [ ] Chart en `charts/slashsre-devops-controller` (CRDs, RBAC, Deployment, Service, ServiceMonitor opcional)
- [ ] Valores para los tokens, la anotación de IRSA/Pod Identity, réplicas y recursos
- [ ] Publicarlo como OCI en `ghcr.io` desde el CI

## 6. Proyecto aparte: simulación con floci

- [ ] Simular en local los eventos de nodos (avisos de Spot y lifecycle hooks del ASG) contra la cola del emulador
- [ ] Depende de los puntos 1 y 2
