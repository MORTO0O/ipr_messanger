# Отличия dev и prod overlays

## Namespace

- dev: `messager-dev`
- prod: `messager-prod`

## Replicas

- dev: все Deployments запускаются в 1 реплике.
- prod: `frontend`, `bff`, `user-service`, `message-service` запускаются в 2 репликах; `postgres` и `minio` остаются singleton из-за состояния.

## Resources

- dev: минимальные requests/limits для локальной или учебной среды.
- prod: увеличенные CPU/memory requests и limits для пользовательского трафика.

## Ingress

- dev: `dev.messager.local`
- prod: `messager.example.com`

## Images

- dev: `latest`
- prod: `1.0.0`

## S3 CSI

- dev и prod используют разные cluster-scoped PV:
  - `messager-dev-uploads-s3-pv`
  - `messager-prod-uploads-s3-pv`

PVC в обоих окружениях называется `message-uploads-pvc`, но расположен в разных namespace.

## Affinity

Оба overlay наследуют правила из `base`:

- `postgres` и `minio`: hard node affinity `workload=system`.
- `frontend`, `bff`, `user-service`: hard node affinity `workload=app`.
- `message-service`: hard node affinity `workload=app` и preferred affinity `disk=fast`.
