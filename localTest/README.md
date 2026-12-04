# Local testing with kind

Everything here targets the `kind-slashsre` context. Check it before applying anything:

```bash
kubectl config current-context   # must print kind-slashsre
```

## 1. Cluster and CRDs

```bash
kind create cluster --name slashsre --config localTest/kind-configuration.yaml
make install                                  # CRDs
kubectl apply --dry-run=server -k config/samples   # validate samples against the API server
```

## 2a. Controller image from GHCR (private package)

Requires a GitHub personal access token (classic) with the `read:packages` scope.
The token is read from the terminal without being echoed or stored in the shell history:

```bash
kubectl create namespace slashsre-system --dry-run=client -o yaml | kubectl apply -f -
read -rs GHCR_TOKEN
kubectl -n slashsre-system create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io --docker-username=<github-user> --docker-password="$GHCR_TOKEN"
unset GHCR_TOKEN

kubectl apply --server-side -k localTest
kubectl -n slashsre-system rollout status deploy/slashsre-devops-controller
```

The overlay adds `imagePullSecrets: [ghcr-pull]` to the ServiceAccount, runs one replica and uses
`imagePullPolicy: Always` with the `latest` tag. kind nodes on Apple Silicon are arm64, so the image
must be multi-arch (the CI builds linux/amd64 and linux/arm64).

## 2b. Controller image built locally (no registry, no secret)

```bash
docker buildx build --platform linux/arm64 -t slashsre-devops-controller:dev --load .
kind load docker-image slashsre-devops-controller:dev --name slashsre
kubectl kustomize localTest \
  | sed -e 's#ghcr.io/slashsre/slashsre-devops-controller:latest#slashsre-devops-controller:dev#' \
        -e 's#imagePullPolicy: Always#imagePullPolicy: IfNotPresent#' \
  | kubectl apply --server-side -f -
```

## 3. Smoke tests

```bash
kubectl -n slashsre-system port-forward svc/slashsre-devops-controller 9898:9898 &
open http://localhost:9898

# AlertRemediation: a pod to remediate and a rule
kubectl create namespace shop
kubectl -n shop create deployment checkout --image=registry.k8s.io/pause:3.10
kubectl apply -f - <<'EOF'
apiVersion: slashsre.controller.io/v1alpha1
kind: AlertRemediation
metadata: {name: checkout-cpu, namespace: shop}
spec: {alertName: CPUThrottlingHigh, matchLabels: {container: checkout}, threshold: "50%", action: DeletePod, cooldown: 1m}
EOF
POD=$(kubectl -n shop get pod -l app=checkout -o jsonpath='{.items[0].metadata.name}')
curl -X POST localhost:9898/webhooks/alertmanager -H 'Content-Type: application/json' -d "{
  \"status\":\"firing\",\"alerts\":[{\"status\":\"firing\",
  \"labels\":{\"alertname\":\"CPUThrottlingHigh\",\"namespace\":\"shop\",\"container\":\"checkout\",\"pod\":\"$POD\"},
  \"annotations\":{\"value\":\"87%\"}}]}"
kubectl -n shop get pods,alertremediation          # pod recreated, REMEDIATIONS 1

# PostDeployTest: inline Job triggered by a fake Flux event
kubectl apply -f - <<'EOF'
apiVersion: slashsre.controller.io/v1alpha1
kind: PostDeployTest
metadata: {name: smoke, namespace: shop}
spec:
  trigger: {flux: {kind: Kustomization, name: shop, reasons: [Progressing]}}
  job:
    template:
      spec:
        template:
          spec:
            restartPolicy: Never
            containers: [{name: smoke, image: busybox:1.37, command: ["sh","-c","echo smoke ok"]}]
EOF
curl -X POST localhost:9898/webhooks/flux -H 'Content-Type: application/json' \
  -d '{"involvedObject":{"kind":"Kustomization","name":"shop","namespace":"flux-system"},"reason":"Progressing","message":"update"}'
kubectl -n shop get jobs,postdeploytest
```

QueueTriggeredJob and NodeLifecycleRule need a queue: pending the `endpoint` field for a local
SQS emulator (see TODO.md).

## Clean up

```bash
kind delete cluster --name slashsre
```
