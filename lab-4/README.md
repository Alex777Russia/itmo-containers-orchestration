# Лабораторная работа №4. More Kubernetes

## Сервис

`dataset-profiler` из ЛР №1 и №2 считает описательные статистики по CSV и
сохраняет результаты в PostgreSQL. В Kubernetes приложение и PostgreSQL
запускаются в двух Deployment. Схема БД применяется init-контейнером из той же
пары файлов `init.sh` и `001_schema.sql`, которая использовалась в Compose.

## Манифесты

- [pg_configmap.yml](pg_configmap.yml) задаёт адрес БД, порт, имя базы и пользователя.
- [pg_deployment.yml](pg_deployment.yml), [pg_service.yml](pg_service.yml) и
  [pg_pvc.yml](pg_pvc.yml) запускают PostgreSQL с постоянным томом и дают приложению адрес `postgres:5432`.
- [profiler_deployment.yml](profiler_deployment.yml) запускает свой образ,
  монтирует CSV в `/data` и дожидается завершения init-контейнера. Readiness вызывает `/health`, который проверяет соединение с БД. Liveness проверяет TCP-порт API.
- [profiler_service.yml](profiler_service.yml) даёт доступ к API внутри кластера.
- Пароль БД передаётся через Secret. Скрипт, SQL и демонстрационный CSV
  загружаются в ConfigMap из каталога `lab2/` при запуске.
- У обоих Deployment есть дополнительные лейблы `app.kubernetes.io/part-of`
  и `app.kubernetes.io/component`.

## Запуск

Команды выполняются из корня репозитория, где есть каталоги `lab2/` и `lab-4/`.
Используется Minikube с драйвером Docker и StorageClass по умолчанию.

```bash
minikube start --driver=docker
minikube image build -t dataset-profiler:lab4 ./lab2

kubectl --context=minikube create namespace lab4

read -rs POSTGRES_PASSWORD
kubectl --context=minikube -n lab4 create secret generic profiler-db-secret \
  --from-literal=POSTGRES_PASSWORD="$POSTGRES_PASSWORD"
unset POSTGRES_PASSWORD

kubectl --context=minikube -n lab4 create configmap profiler-db-init \
  --from-file=init.sh=lab2/init/init.sh \
  --from-file=schema.sql=lab2/init/001_schema.sql

kubectl --context=minikube -n lab4 create configmap profiler-datasets \
  --from-file=lab2/data/experiment_runs.csv

kubectl --context=minikube -n lab4 apply \
  -f lab-4/pg_configmap.yml -f lab-4/pg_pvc.yml \
  -f lab-4/pg_service.yml -f lab-4/pg_deployment.yml
kubectl --context=minikube -n lab4 rollout status deployment/postgres --timeout=5m

kubectl --context=minikube -n lab4 apply \
  -f lab-4/profiler_deployment.yml -f lab-4/profiler_service.yml
kubectl --context=minikube -n lab4 rollout status deployment/profiler --timeout=5m
kubectl --context=minikube -n lab4 get deploy,pods,svc,configmap,secret,pvc
kubectl --context=minikube -n lab4 logs deployment/profiler -c init-schema
kubectl --context=minikube -n lab4 port-forward service/profiler 8000:8000
```

После команды `read` нужно ввести учебный пароль для новой базы.

## Проверки

В другом терминале:

```bash
curl -fsS http://127.0.0.1:8000/health
curl -fsS http://127.0.0.1:8000/datasets
curl -fsS http://127.0.0.1:8000/datasets/experiment_runs.csv/profile
curl -fsS http://127.0.0.1:8000/profiles
```

Ожидается, что `/health` вернёт успешный ответ, `/datasets` покажет
`experiment_runs.csv`, а `/profiles` после вычисления статистик вернёт
сохранённый профиль. Лог init-контейнера должен содержать `schema is ready`.

## Скриншоты

Оба Deployment готовы (`1/1`), Pod находятся в состоянии `Running`, а том
PostgreSQL привязан (`Bound`). Init-контейнер создал таблицу и вывел `schema is ready`.

![Ресурсы Kubernetes и лог init-контейнера](screenshots/kubernetes.png)

Swagger показывает доступные маршруты API.

![Маршруты API в Swagger](screenshots/profiles1.png)

Запрос `GET /` в Swagger вернул HTTP 200.

![Ответ HTTP 200 на GET /](screenshots/profiles.png)

При проверке через терминал `GET /profiles` вернул сохранённый профиль
`experiment_runs.csv` с 8 строками и 5 колонками.
