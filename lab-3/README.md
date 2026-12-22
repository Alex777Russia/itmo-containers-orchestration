# Лабораторная работа №3. Kubernetes

Развернул Nextcloud с PostgreSQL. Проверил подключение к БД, вход в приложение, загрузку и скачивание файла, работу readiness-пробы.

Проверено 14 декабря 2026 года: macOS ARM64, Colima, Kubernetes `v1.35.0+k3s1`, PostgreSQL 14.25, Nextcloud 35.0.4.

## Изменения манифестов

- `POSTGRES_USER` и `POSTGRES_PASSWORD` перенесены из ConfigMap в [pg_secret.yml](pg_secret.yml). В [pg_configmap.yml](pg_configmap.yml) осталось имя базы.
- В [nextcloud_configmap.yml](nextcloud_configmap.yml) указаны адрес PostgreSQL и имя базы (`POSTGRES_DB`). В `nextcloud-secret` в [nextcloud.yml](nextcloud.yml) хранятся `POSTGRES_USER`, `POSTGRES_PASSWORD` и пароль администратора Nextcloud.
- Через `envFrom` Nextcloud подключает только `nextcloud-configmap` и `nextcloud-secret`. При смене имени базы, логина или пароля обновите значения в ресурсах обоих приложений.
- Для Nextcloud добавлены `livenessProbe` — проверка TCP-порта 80, и `readinessProbe` — HTTP-запрос `/status.php`. `startupProbe` даёт приложению до 10 минут на запуск.
- PostgreSQL доступен через [pg_service.yml](pg_service.yml) внутри кластера. Для Nextcloud создан Service типа NodePort.
- Зафиксированы версии образов, заданы ограничения CPU и памяти.

## Запуск

Команды выполнять из папки `lab-3` с настроенным `kubectl` и запущенным кластером Kubernetes.

```bash
kubectl config current-context
kubectl get nodes
kubectl create namespace lab3

kubectl -n lab3 apply \
  -f pg_configmap.yml -f pg_secret.yml -f pg_service.yml -f pg_deployment.yml
kubectl -n lab3 rollout status deployment/postgres --timeout=10m

kubectl -n lab3 apply \
  -f nextcloud_configmap.yml -f nextcloud.yml
kubectl -n lab3 rollout status deployment/nextcloud --timeout=15m

kubectl -n lab3 get deploy,pods,svc,configmap,secret
kubectl -n lab3 describe deployment nextcloud
kubectl -n lab3 logs deployment/nextcloud --tail=20
```

Namespace создаётся один раз.

Результат `kubectl -n lab3 get deploy,pods`:

```text
NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nextcloud   1/1     1            1           72m
deployment.apps/postgres    1/1     1            1           85m

NAME                             READY   STATUS    RESTARTS   AGE
pod/nextcloud-84899477dc-db4w9   1/1     Running   0          72m
pod/postgres-55b76dc7c-g556w     1/1     Running   0          85m
```

Для доступа из браузера:

```bash
kubectl -n lab3 port-forward service/nextcloud 8080:80
```

Nextcloud доступен по адресу [http://127.0.0.1:8080](http://127.0.0.1:8080). Логин — `artem`, пароль указан в Secret в `nextcloud.yml`.

![Вход в Nextcloud](screenshots/01-login.jpg)

## Проверки

```bash
curl -fsS http://127.0.0.1:8080/status.php
kubectl -n lab3 exec deployment/nextcloud \
  -- su -s /bin/sh www-data -c 'php occ config:system:get dbtype'
kubectl -n lab3 exec deployment/postgres \
  -- psql -X -U nc_user -d nextcloud \
  -c 'SELECT current_database(), current_user;' -c 'SELECT uid FROM oc_users;'
```

| Проверка | Результат |
| --- | --- |
| Состояние Nextcloud | `installed=true`, `maintenance=false` |
| Подключение к БД | Nextcloud использует PostgreSQL: `dbtype=pgsql` |
| Учётная запись | В таблице `oc_users` есть пользователь `artem` |
| Работа PostgreSQL | Запись и чтение во временной таблице выполнены успешно |
| Неверные пароли | PostgreSQL и Nextcloud отклоняют вход |
| Загрузка и скачивание | Файл размером 71 байт загружен через WebDAV и скачан без изменений; запись о нём есть в `oc_filecache` |
| Веб-интерфейс | Вход под `artem` выполнен, загруженный файл виден |

Результат SQL-запросов:

```text
 current_database | current_user
------------------+--------------
 nextcloud        | nc_user
(1 row)

  uid
-------
 artem
(1 row)
```

Загруженный файл в Nextcloud:

![Файл после загрузки](screenshots/02-files.jpg)

Для проверки readiness временно настроил ответ HTTP 503 на `/status.php`. Pod перестал получать запросы через Service. После восстановления HTTP 200 доступ возобновился. TCP-порт 80 оставался доступен, контейнер не перезапускался, загруженный файл сохранился.

## Ответы на вопросы

**Важен ли порядок создания объектов?**

Namespace должен существовать заранее. Остальные объекты можно создавать в разном порядке, но контейнер не запустится без обязательных ConfigMap и Secret. Service начнёт направлять запросы, когда появится готовый Pod с подходящей меткой. Поэтому сначала создаю ConfigMap и Secret, затем PostgreSQL, после его готовности — Nextcloud.

**Что произойдёт, если уменьшить число реплик PostgreSQL до 0, затем вернуть 1 и снова войти в Nextcloud?**

Pod с PostgreSQL удалится. Постоянный том для БД не задан, поэтому её данные потеряются. При возврате одной реплики создастся пустая база. Таблиц Nextcloud и пользователя `artem` в ней не будет, вход в приложение перестанет работать.
