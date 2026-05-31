# Runbook и проверки решения

## Что добавлено

- `k8s/base` с базовыми ресурсами приложения: `frontend`, `bff`, `user-service`, `message-service`, `postgres`, MinIO, Jobs миграций и S3 CSI PV/PVC для `/app/uploads`.
- `k8s/overlays/dev` и `k8s/overlays/prod` для сборки окружений через Kustomize.
- `k8s/overlays/local` для локального smoke-test в Docker Desktop на одной ноде.
- `argocd` с `AppProject` и двумя `Application`: `messager-dev` и `messager-prod`.

## Что не установлено локально

На текущей машине не найдены CLI:

- `go`
- `docker`
- `kubectl`
- `kustomize`
- `helm`
- `argocd`
- `kind`
- `minikube`
- `kompose`

Из-за этого локально нельзя собрать Docker-образы, поднять кластер, применить манифесты или выполнить `kustomize build`. Python/PyCharm-библиотеки для этой лабораторной не требуются.

## Подготовка кластера

1. Установить S3 CSI driver, совместимый с `ch.ctrox.csi.s3-driver`.
2. Подготовить минимум два класса узлов:

```bash
kubectl label node <system-node> workload=system
kubectl label node <app-node> workload=app
kubectl label node <fast-app-node> workload=app disk=fast
```

3. Проверить storage class. В манифестах для Postgres и MinIO указан `standard`. Если в кластере другой storage class, заменить `storageClassName` в `k8s/base/postgres-pvc.yaml` и `k8s/base/minio-pvc.yaml`.
4. Для учебного запуска можно оставить Secret из `k8s/base/secret.example.yaml`. Для реальной среды заменить пароли и DSN через sealed-secrets, external-secrets или отдельный приватный Secret.

## Проверка Kustomize

```bash
kustomize build k8s/overlays/dev > /tmp/messager-dev.yaml
kustomize build k8s/overlays/prod > /tmp/messager-prod.yaml
```

Обе команды должны завершиться без ошибок.

Для локальной проверки без отдельного S3 CSI driver:

```bash
kubectl kustomize k8s/overlays/local > /tmp/messager-local.yaml
kubectl apply -k k8s/overlays/local
kubectl get pods -n messager-local -o wide
kubectl port-forward -n messager-local svc/frontend 8088:80
```

`local` overlay сохраняет состав приложения, но заменяет S3 CSI PV на `hostPath` и снимает `nodeAffinity`, потому что Docker Desktop обычно запускается как single-node cluster. Для сдачи используются `dev`/`prod`, где S3 CSI и affinity оставлены в полном виде.

## Ручной deploy без Argo CD

```bash
kubectl apply -k k8s/overlays/dev
kubectl get pods -n messager-dev -o wide
kubectl get ingress -n messager-dev
```

Для проверки API-цепочки:

```bash
kubectl port-forward -n messager-dev svc/frontend 8088:80
```

Открыть `http://localhost:8088`.

## Проверка S3 CSI

```bash
kubectl describe pod -n messager-dev -l app.kubernetes.io/name=message-service
kubectl exec -n messager-dev deploy/message-service -- mount | grep /app/uploads
```

После загрузки файла через приложение проверить bucket:

```bash
kubectl port-forward -n messager-dev svc/minio 9001:9001
```

Открыть консоль MinIO и проверить bucket `messager-uploads`.

## Проверка nodeAffinity

```bash
kubectl get pods -n messager-dev -o wide
kubectl describe pod -n messager-dev -l app.kubernetes.io/name=message-service
kubectl describe pod -n messager-dev -l app.kubernetes.io/name=postgres
```

Ожидаемое размещение:

- `postgres` и `minio` запускаются только на узлах `workload=system`.
- `frontend`, `bff`, `user-service` запускаются только на узлах `workload=app`.
- `message-service` имеет hard requirement `workload=app` и soft preference `disk=fast`.

## Установка Argo CD и GitOps

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl apply -k argocd
kubectl get applications -n argocd
```

`messager-dev` и `messager-prod` должны перейти в `Synced/Healthy`. Для сдачи достаточно показать `messager-dev`; `prod` подготовлен отдельно.

## Важное про prod image tag

В `prod` overlay образы приложения закреплены тегом `1.0.0`, чтобы не использовать mutable `latest` в production. Перед реальным prod sync нужно убедиться, что теги `mablinov2704/{frontend,bff,user-service,message-service}:1.0.0` опубликованы в Docker Hub, либо заменить их на существующие immutable digest/sha-теги.
