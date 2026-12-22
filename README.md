# Лаба: приложение в тенант-кластере Cozystack

Практическая лаба в формате «скопируй и адаптируй»: как поднять тенант-кластер Kubernetes на [Cozystack](https://cozystack.io), включить внутри него ingress-контроллер и развернуть приложение, доступное через этот ingress. Выполняй шаги по порядку, и в конце получишь публичный URL, отдающий пример приложения.

Пример приложения: [podinfo](https://github.com/stefanprodan/podinfo), крошечный веб-сервис с UI, пробами `/healthz`/`/readyz` и `/metrics`, удобный чтобы убедиться, что ingress реально доводит трафик до подов.

Больше нравится кликать, чем копировать команды? Та же лаба через дашборд Cozystack лежит в [docs/dashboard-walkthrough.md](docs/dashboard-walkthrough.md).

## Структура

```text
tenant/kubernetes.yaml         # тенант-кластер K8s (применяется на УПРАВЛЯЮЩИЙ кластер)
tenant/kubernetes-nodes.yaml   # пул рабочих нод (применяется на УПРАВЛЯЮЩИЙ кластер)
app/namespace.yaml             # ресурсы приложения (применяются ВНУТРИ гостевого кластера)
app/deployment.yaml
app/service.yaml
app/ingress.yaml
```

В игре два кластера:

- **Управляющий кластер**: сама установка Cozystack. Сюда, в свой тенант-namespace, ты применяешь два файла из `tenant/`. Они создают гостевой кластер Kubernetes и его пул нод.
- **Гостевой кластер**: тенант-кластер Kubernetes, который только что создался. Сюда ты применяешь всё из `app/`.

## Требования

- Управляющий кластер Cozystack версии **v1.8.0 или новее**, с тенант-namespace (например `tenant-root`). Начиная с v1.8.0 пулы рабочих нод вынесены в отдельные ресурсы `KubernetesNodes`, что эта лаба и использует.
- `kubectl`, настроенный на этот управляющий кластер.
- Имя хоста для приложения **под доменом твоего тенанта**: `<app>.<tenant-host>` (например `podinfo.<tenant-host>`). `<tenant-host>` это домен твоего тенанта: у корневого тенанта это корневой домен платформы, у дочернего `<tenant>.<root-host>` (поэтому домен зависит от имени тенанта). Отдельная настройка DNS обычно не нужна: Cozystack держит wildcard `*.<tenant-host>` на родительском ingress. Плейсхолдер `podinfo.demo.example.com` в файлах замени на свой `podinfo.<tenant-host>`.

## Шаг 1: создать тенант-кластер Kubernetes и его пул нод

Отредактируй `tenant/kubernetes.yaml` и замени плейсхолдеры:

- `metadata.namespace`: твой тенант-namespace.
- `spec.addons.ingressNginx.hosts[0]`: хост приложения, поддомен твоего tenant-host (`podinfo.<tenant-host>`). Через `exposeMethod: Proxied` он маршрутизируется родительским (tenant-root) ingress в этот куб.

Отредактируй `tenant/kubernetes-nodes.yaml` и выставь `metadata.namespace` и `spec.cluster` соответственно (имя ресурса должно остаться `<cluster>-md0`).

Примени оба файла на **управляющий** кластер:

```bash
kubectl apply --filename tenant/kubernetes.yaml
kubectl apply --filename tenant/kubernetes-nodes.yaml
```

Следи, как кластер поднимается (control plane, etcd, рабочая нода, ingress-контроллер):

```bash
kubectl --namespace tenant-root get kubernetes.apps.cozystack.io demo --watch
```

Дождись статуса `Ready` с `WORKLOADS` в true. Пул нод несёт роль `ingress-nginx`, поэтому ingress-контроллер запускается на нём; у пула должна быть хотя бы одна реплика (`minReplicas: 1`), иначе контроллер останется в Pending.

## Шаг 2: получить kubeconfig гостевого кластера

С **управляющего** кластера (замени `tenant-root` и `demo` при необходимости):

```bash
kubectl get secret --namespace tenant-root kubernetes-demo-admin-kubeconfig \
  -o go-template='{{ printf "%s\n" (index .data "admin.conf" | base64decode) }}' > admin.conf
```

Проверь, что гостевой кластер доступен и рабочая нода в `Ready`:

```bash
kubectl --kubeconfig admin.conf get nodes
```

## Шаг 3: развернуть приложение в гостевом кластере

Отредактируй `app/ingress.yaml` и выставь `spec.rules[0].host` в то же имя хоста, что указал в `tenant/kubernetes.yaml`. Затем примени всё к **гостевому** кластеру:

```bash
kubectl --kubeconfig admin.conf apply --filename app/
```

```bash
kubectl --kubeconfig admin.conf --namespace podinfo get pods,svc,ingress
```

## Шаг 4: проверка

Когда DNS для твоего хоста будет указывать на ingress Cozystack:

```bash
curl --silent http://podinfo.demo.example.com/ | head
```

Должен прийти JSON-приветствие podinfo. Можно также открыть хост в браузере и увидеть UI podinfo.

## Удаление

Убери приложение из гостевого кластера:

```bash
kubectl --kubeconfig admin.conf delete --filename app/
```

Убери тенант-кластер и его пул нод с управляющего кластера (это удаляет гостевой control plane, etcd и рабочие ноды):

```bash
kubectl --namespace tenant-root delete kubernetesnodes.apps.cozystack.io demo-md0
kubectl --namespace tenant-root delete kubernetes.apps.cozystack.io demo
```

## Заметки

- **Публикация ingress и домены.** `addons.ingressNginx.exposeMethod: Proxied` публикует ingress тенанта через родительский (tenant-root) ingress Cozystack: каждый хост из `addons.ingressNginx.hosts` маршрутизируется вниз, в этот куб. Чтобы это работало без ручного DNS, хосты должны быть поддоменами tenant-host (`<app>.<tenant-host>`): Cozystack держит wildcard `*.<tenant-host>` на родительском ingress. API-хост куба (`spec.host`) по умолчанию `kubernetes-<cluster>.<tenant-host>`. Используй `LoadBalancer`, если нужен отдельный внешний адрес вместо родительского ingress.
- **Хост должен совпадать.** Имя хоста в `tenant/kubernetes.yaml` (`addons.ingressNginx.hosts`) и в `app/ingress.yaml` (`rules[].host`) должны быть идентичны, иначе родитель маршрутизирует запрос, а у ingress тенанта нет правила под него.
- **ingressClassName.** Addon ingress тенанта ставит контроллер с классом `nginx`; `app/ingress.yaml` его использует.
- **Размещение etcd.** `etcd.replicas: 3` даёт отказоустойчивый control plane, но три члена разъезжаются по трём разным нодам, и каждому нужен том из дефолтного StorageClass кластера. Если этот StorageClass есть не минимум на трёх нодах, третий член etcd останется в Pending, и control plane не поднимется. В этом случае либо нацель etcd на StorageClass, покрывающий достаточно нод, либо поставь `etcd.replicas: 1`.
- **Размер.** `controlPlane.replicas: 1` и одна маленькая рабочая нода делают лабу дешёвой. Для прода бери `controlPlane.replicas: 2` (или 3) и размер пула нод под свою нагрузку.
- **Версия Kubernetes.** `spec.version` принимает от `v1.31` до `v1.35`. Держи версию в `tenant/kubernetes.yaml` и `tenant/kubernetes-nodes.yaml` одинаковой.
