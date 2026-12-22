# Лаба: приложение в тенант-кластере Cozystack

Практическая лаба в формате «скопируйте и адаптируйте»: как поднять тенант-кластер Kubernetes на [Cozystack](https://cozystack.io), включить внутри него ingress-контроллер и развернуть приложение, доступное через этот ingress. Выполняйте шаги по порядку, и в конце получите публичный URL, отдающий пример приложения.

Пример приложения: [podinfo](https://github.com/stefanprodan/podinfo), крошечный веб-сервис с UI, пробами `/healthz`/`/readyz` и `/metrics`, удобный чтобы убедиться, что ingress реально доводит трафик до подов.

Если удобнее работать мышкой, а не копировать команды, та же лаба через дашборд Cozystack лежит в [docs/dashboard-walkthrough.md](docs/dashboard-walkthrough.md).

## Два кластера

В лабе участвуют два разных кластера, и важно не путать, куда что применяется:

- **Управляющий кластер**: сама установка Cozystack. Сюда, в свой тенант-namespace, вы применяете файлы из `tenant/`. Они создают гостевой кластер и его пул нод.
- **Гостевой кластер**: тенант-кластер Kubernetes, который только что создался. Сюда, уже по его kubeconfig, вы применяете файлы из `app/`.

## Разбор манифестов

Манифесты применяются по одному, и после каждого видно, что он делает. Сначала разберём, что это за ресурсы и зачем они нужны.

Два файла из `tenant/` идут на **управляющий** кластер, в ваш тенант-namespace, и описывают сам гостевой кластер. Файлы из `app/` идут уже **внутрь** гостевого кластера и описывают приложение.

### tenant/kubernetes.yaml: ресурс Kubernetes

Это не стандартный объект Kubernetes, а Custom Resource самого Cozystack. По нему платформа разворачивает отдельный гостевой кластер «как сервис»: control plane (его компоненты Cozystack запускает через Kamaji прямо подами в управляющем кластере), выделенный etcd, сеть (CNI Cilium) и аддоны. Рабочих нод этот ресурс сам не создаёт, для них есть отдельный ресурс ниже.

Ключевые поля: `version` (версия Kubernetes гостевого кластера), `storageClass` (на чём живут тома), `etcd.replicas` (сколько членов etcd), `addons` (что доустановить, здесь ingress-nginx с `exposeMethod: Proxied` и списком hosts).

### tenant/kubernetes-nodes.yaml: ресурс KubernetesNodes

Тоже Custom Resource Cozystack. Описывает пул рабочих нод для конкретного гостевого кластера. Ноды это виртуальные машины (под управлением KubeVirt), на которых реально крутятся поды приложения. С версии v1.8.0 пулы вынесены в отдельный ресурс, по одному на пул; имя `<cluster>-md0` и поле `cluster` привязывают пул к кластеру.

Ключевые поля: `minReplicas`/`maxReplicas` (сколько нод), `instanceType` и `diskSize` (размер VM), `roles` (что разрешено крутить на пуле, здесь `ingress-nginx`, поэтому ingress-контроллер сядет именно сюда).

### app/namespace.yaml: Namespace

Namespace это логический раздел внутри кластера. Имена ресурсов уникальны в пределах namespace, а не всего кластера, поэтому разные приложения не конфликтуют именами, а права доступа и квоты можно назначать отдельно на каждый namespace. Всё приложение из этой лабы живёт в namespace `podinfo`, чтобы не смешиваться с системными ресурсами.

### app/deployment.yaml: Deployment

Сначала про Pod. Pod это минимальная единица запуска в Kubernetes: один или несколько контейнеров с общей сетью и хранилищем. Pod эфемерен: он может быть пересоздан, у нового Pod будет другой IP, а при падении ноды Pod на ней исчезает. Поэтому напрямую Pod почти никогда не создают.

Deployment это контроллер, который держит заданное число одинаковых Pod и постоянно сверяет факт с желаемым состоянием. Если Pod упал или нода выбыла, Deployment создаёт новый (самовосстановление). Если поменять образ, он катит обновление постепенно, по одному Pod, не роняя сервис целиком (rolling update). Если поменять число реплик, он масштабирует приложение.

Ключевые поля здесь: `replicas: 2` (держать две копии), `image: podinfo:6.7.1` (что запускать), `selector` и `template.labels` с меткой `app: podinfo` (по этой метке Deployment понимает, какие Pod его), `readinessProbe` (`/readyz`: готов ли Pod принимать трафик; пока не готов, под нагрузку его не пускают), `livenessProbe` (`/healthz`: жив ли Pod; если перестал отвечать, его перезапускают), `resources.requests` и `resources.limits` (гарантированный минимум и потолок CPU и памяти).

### app/service.yaml: Service

Pod эфемерны, и их несколько, поэтому обращаться к ним по IP нельзя. Service решает это: даёт один стабильный виртуальный адрес и DNS-имя (`podinfo.podinfo.svc`), за которым скрывается набор Pod, и балансирует запросы между ними. Какие именно Pod стоят за Service, определяется по `selector` (та же метка `app: podinfo`, что у Deployment).

Тип `ClusterIP` означает, что адрес доступен только внутри кластера. Поле `ports` здесь принимает порт `80` и перенаправляет на порт контейнера `http` (9898). Снаружи такой Service пока не виден, за внешний доступ отвечает Ingress.

### app/ingress.yaml: Ingress

Ingress это правило маршрутизации HTTP на уровне L7: по имени хоста (и при желании пути) направить внешний запрос на нужный Service внутри кластера. Само по себе правило ничего не делает, его исполняет ingress-контроллер: это поды, которые реально принимают внешний трафик и применяют все правила Ingress. Контроллер включается аддоном в Шаге 1; `ingressClassName: nginx` в этом файле указывает именно на него.

Ключевые поля: `rules[].host` (на каком хосте отдаём приложение) и backend, указывающий на Service `podinfo` порт `80`. Итоговая цепочка снаружи внутрь: хост, затем ingress-контроллер, затем Service, затем Pod.

## Требования

- Управляющий кластер Cozystack версии **v1.8.0 или новее**, с тенант-namespace (например `tenant-root`). Начиная с v1.8.0 пулы рабочих нод вынесены в отдельные ресурсы `KubernetesNodes`, что эта лаба и использует.
- `kubectl`, настроенный на этот управляющий кластер.
- Имя хоста для приложения **под доменом вашего тенанта**: `<app>.<tenant-host>` (например `podinfo.<tenant-host>`). `<tenant-host>` это домен вашего тенанта: у корневого тенанта это корневой домен платформы, у дочернего `<tenant>.<root-host>` (поэтому домен зависит от имени тенанта). Отдельная настройка DNS обычно не нужна: Cozystack держит wildcard `*.<tenant-host>` на родительском ingress. Плейсхолдер `podinfo.demo.example.com` в файлах замените на свой `podinfo.<tenant-host>`.

## Шаг 1: создать тенант-кластер Kubernetes и его пул нод

Отредактируйте `tenant/kubernetes.yaml` и замените плейсхолдеры:

- `metadata.namespace`: ваш тенант-namespace.
- `spec.addons.ingressNginx.hosts[0]`: хост приложения, поддомен вашего tenant-host (`podinfo.<tenant-host>`). Через `exposeMethod: Proxied` он маршрутизируется родительским (tenant-root) ingress в этот куб.

Отредактируйте `tenant/kubernetes-nodes.yaml` и выставьте `metadata.namespace` и `spec.cluster` соответственно (имя ресурса должно остаться `<cluster>-md0`).

Применяйте по одному. Сначала сам кластер:

```bash
kubectl apply --filename tenant/kubernetes.yaml
```

Затем пул рабочих нод (он ссылается на кластер по имени, поэтому идёт вторым):

```bash
kubectl apply --filename tenant/kubernetes-nodes.yaml
```

Следите, как кластер поднимается (control plane, etcd, рабочая нода, ingress-контроллер):

```bash
kubectl --namespace tenant-root get kubernetes.apps.cozystack.io demo --watch
```

Дождитесь статуса `Ready` с `WORKLOADS` в true. Пул нод несёт роль `ingress-nginx`, поэтому ingress-контроллер запускается на нём; у пула должна быть хотя бы одна реплика (`minReplicas: 1`), иначе контроллер останется в Pending.

## Шаг 2: получить kubeconfig гостевого кластера

Дальше работа идёт уже с гостевым кластером, значит нужен его kubeconfig. Заберите `admin.conf` с **управляющего** кластера (замените `tenant-root` и `demo` при необходимости):

```bash
kubectl get secret --namespace tenant-root kubernetes-demo-admin-kubeconfig \
  -o go-template='{{ printf "%s\n" (index .data "admin.conf" | base64decode) }}' > admin.conf
```

Проверьте, что гостевой кластер доступен и рабочая нода в `Ready`:

```bash
kubectl --kubeconfig admin.conf get nodes
```

Дальше во всех командах добавляется `--kubeconfig admin.conf`, чтобы обращаться именно к гостевому кластеру, а не к управляющему.

## Шаг 3: развернуть приложение, по одному манифесту

Применяйте манифесты из `app/` по очереди и после каждого смотрите результат.

Сначала namespace, в нём будут жить остальные ресурсы:

```bash
kubectl --kubeconfig admin.conf apply --filename app/namespace.yaml
```

Затем Deployment (поды приложения). После применения дождитесь, пока он раскатается:

```bash
kubectl --kubeconfig admin.conf apply --filename app/deployment.yaml
kubectl --kubeconfig admin.conf --namespace podinfo rollout status deployment/podinfo
```

Затем Service, он даст подам стабильный внутренний адрес:

```bash
kubectl --kubeconfig admin.conf apply --filename app/service.yaml
kubectl --kubeconfig admin.conf --namespace podinfo get service podinfo
```

Перед ingress отредактируйте `app/ingress.yaml` и выставьте `spec.rules[0].host` в тот же хост, что указали в `tenant/kubernetes.yaml`. Затем примените и проверьте, что хост прописался:

```bash
kubectl --kubeconfig admin.conf apply --filename app/ingress.yaml
kubectl --kubeconfig admin.conf --namespace podinfo get ingress podinfo
```

## Шаг 4: проверка

Хост под доменом вашего тенанта уже резолвится на ingress Cozystack через wildcard `*.<tenant-host>`, отдельная настройка DNS не нужна. Обратитесь к своему хосту:

```bash
curl --silent http://podinfo.<tenant-host>/ | head
```

Должен прийти JSON-приветствие podinfo. Также можно открыть хост в браузере и увидеть UI podinfo.

## Удаление

Убирайте в обратном порядке. Сначала приложение из гостевого кластера:

```bash
kubectl --kubeconfig admin.conf delete --filename app/
```

Затем тенант-кластер и его пул нод с управляющего кластера (сначала пул, потом кластер). Это удаляет гостевой control plane, etcd и рабочие ноды:

```bash
kubectl --namespace tenant-root delete kubernetesnodes.apps.cozystack.io demo-md0
kubectl --namespace tenant-root delete kubernetes.apps.cozystack.io demo
```

## Заметки

- **Публикация ingress и домены.** `addons.ingressNginx.exposeMethod: Proxied` публикует ingress тенанта через родительский (tenant-root) ingress Cozystack: каждый хост из `addons.ingressNginx.hosts` маршрутизируется вниз, в этот куб. Чтобы это работало без ручного DNS, хосты должны быть поддоменами tenant-host (`<app>.<tenant-host>`): Cozystack держит wildcard `*.<tenant-host>` на родительском ingress. API-хост куба (`spec.host`) по умолчанию `kubernetes-<cluster>.<tenant-host>`. Используйте `LoadBalancer`, если нужен отдельный внешний адрес вместо родительского ingress.
- **Хост должен совпадать.** Имя хоста в `tenant/kubernetes.yaml` (`addons.ingressNginx.hosts`) и в `app/ingress.yaml` (`rules[].host`) должны быть идентичны, иначе родитель маршрутизирует запрос, а у ingress тенанта нет правила под него.
- **ingressClassName.** Addon ingress тенанта ставит контроллер с классом `nginx`; `app/ingress.yaml` его использует.
- **Размещение etcd.** `etcd.replicas: 3` даёт отказоустойчивый control plane, но три члена разъезжаются по трём разным нодам, и каждому нужен том из дефолтного StorageClass кластера. Если этот StorageClass есть не минимум на трёх нодах, третий член etcd останется в Pending, и control plane не поднимется. В этом случае либо нацельте etcd на StorageClass, покрывающий достаточно нод, либо поставьте `etcd.replicas: 1`.
- **Размер.** `controlPlane.replicas: 1` и одна маленькая рабочая нода делают лабу дешёвой. Для прода берите `controlPlane.replicas: 2` (или 3) и размер пула нод под свою нагрузку.
- **Версия Kubernetes.** `spec.version` принимает от `v1.31` до `v1.35`. Держите версию в `tenant/kubernetes.yaml` и `tenant/kubernetes-nodes.yaml` одинаковой.
