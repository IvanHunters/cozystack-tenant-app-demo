# Прохождение через дашборд

Это вариант лабы «мышкой». Вместо применения манифестов из `tenant/` через `kubectl` вы создаёте тенант-кластер Kubernetes и его пул нод из дашборда Cozystack, забираете kubeconfig кластера, подключаетесь к нему через `kubectl` и разворачиваете пример приложения внутрь.

Путь только через `kubectl` лежит в [README](../README.md). Этот гайд и тот приводят к одному итогу: podinfo, отдаваемый через ingress тенанта.

## Про скриншоты

Скриншоты шагов создания (Marketplace и формы деплоя) сняты с реального дашборда и обрезаны: верхняя плашка с хостом и email убрана, в кадре только generic-элементы. Скриншоты шагов «Ready» и «Secrets» будут добавлены позже. Если делаете свои снимки, кладите их в `docs/images/` и обрезайте всё, что указывает на конкретный кластер (хосты, имена тенантов, email), перед коммитом: репозиторий публичный.

## Требования

- Управляющий кластер Cozystack версии **v1.8.0 или новее** и доступ к его дашборду.
- Тенант, в который можно разворачивать (например `tenant-root`), и вход в дашборд под ним.
- `kubectl` на вашей машине.
- Имя хоста для приложения под доменом вашего тенанта (`podinfo.<tenant-host>`). Обычно резолвится автоматически через wildcard Cozystack на родительском ingress. В гайде используется плейсхолдер `podinfo.demo.example.com`.

## Шаг 1: открыть дашборд и переключиться на свой тенант

Войдите в дашборд Cozystack. В зависимости от настройки платформы вы попадёте либо на кнопку OIDC-входа, которая перекидывает в Keycloak, либо на вход по токену, куда вставляете токен из kubeconfig тенанта.

В верхней панели есть разделы **Console**, **Marketplace** и **Admin**, а рядом селектор **Tenant**. Переключите его на тот тенант, в который разворачиваете (например `root`).

## Шаг 2: создать тенант-кластер Kubernetes

Откройте раздел **Marketplace** и выберите приложение **Kubernetes** (секция IaaS).

![Marketplace с приложением Kubernetes](images/02-marketplace.png)

_Скриншот: раздел Marketplace, карточка приложения Kubernetes._

В форме деплоя сверху переключатель **Form** / **YAML**. В режиме **Form** выставьте следующее:

- **Name**: `demo`. После деплоя кластера изменить нельзя.
- **Version**: минорную версию Kubernetes от `v1.31` до `v1.35` (в лабе `v1.33`).
- **Storage class**: `replicated` (после создания изменить нельзя).
- **etcd replicas**: `3` для отказоустойчивого control plane или `1` для одной ноды или небольшого кластера. Три члена разъезжаются по трём разным нодам, и каждому нужен том из дефолтного StorageClass кластера; если этот класс есть не минимум на трёх нодах, третий член останется в Pending.
- **Ingress-контроллер**: включите addon ingress-nginx, выставьте способ публикации `Proxied` и добавьте своё имя хоста (`podinfo.<tenant-host>`) в список hosts. `Proxied` публикует ingress тенанта через родительский ingress Cozystack.
- **cert-manager**: включите, если нужны TLS-сертификаты внутри тенант-кластера.

![Форма деплоя Kubernetes](images/03-kubernetes-deploy-form.png)

_Скриншот: верх формы деплоя Kubernetes (name `demo`, namespace, storageClass, version). Поля etcd и addons ниже по форме._

Нажмите **Deploy**.

## Шаг 3: создать пул рабочих нод

Начиная с Cozystack v1.8.0 приложение Kubernetes само рабочих нод не создаёт. Пулы нод вынесены в отдельный ресурс, по одному на пул, каждый назван `<cluster>-<pool>` и указывает на свой кластер.

Снова в **Marketplace** выберите приложение **KubernetesNodes** (секция IaaS). Выставьте:

- **Name**: `demo-md0` (именование `<cluster>-md0` привязывает пул к кластеру `demo`).
- **Cluster**: `demo`.
- **Min replicas**: `1` (хотя бы одна, иначе ingress-контроллеру негде запуститься).
- **Roles**: добавьте `ingress-nginx`, чтобы ingress-контроллер встал на этот пул.
- **Instance type / disk size / storage class**: для лабы хватит маленьких значений (например `u1.medium`, `20Gi`, `replicated`).
- **Version**: держите равной версии кластера (`v1.33`).

![Форма деплоя Kubernetes Nodes](images/04-kubernetes-nodes-form.png)

_Скриншот: форма деплоя Kubernetes Nodes для `demo-md0`._

Нажмите **Deploy**.

## Шаг 4: дождаться статуса Ready

Откройте страницу приложения `demo` в разделе **Console** и смотрите статус. Дождитесь, пока control plane, etcd, рабочая нода и ingress-контроллер поднимутся, а кластер сообщит Ready.

## Шаг 5: найти kubeconfig в дашборде

Откройте страницу приложения `demo` и перейдите на его вкладку **Secrets**. Там будет несколько файлов kubeconfig:

- `admin.conf`: обычный kubeconfig кластера.
- `super-admin.conf`: расширенные права, для диагностики и обслуживания.

В этой лабе используется `admin.conf`.

## Шаг 6: забрать kubeconfig и подключиться

Заберите `admin.conf` с управляющего кластера (замените `tenant-root` и `demo` при необходимости):

```bash
kubectl --namespace tenant-root get secret kubernetes-demo-admin-kubeconfig \
  --output=go-template='{{ printf "%s\n" (index .data "admin.conf" | base64decode) }}' > demo.kubeconfig
```

Проверьте, что гостевой кластер доступен и рабочая нода в `Ready`:

```bash
kubectl --kubeconfig demo.kubeconfig get nodes
```

## Шаг 7: развернуть приложение в гостевом кластере

Перед ingress отредактируйте `app/ingress.yaml` и выставьте `spec.rules[0].host` в имя хоста из Шага 2. Затем применяйте манифесты `app/` по одному, после каждого проверяя результат.

Сначала namespace:

```bash
kubectl --kubeconfig demo.kubeconfig apply --filename app/namespace.yaml
```

Затем Deployment (поды приложения) и ожидание раскатки:

```bash
kubectl --kubeconfig demo.kubeconfig apply --filename app/deployment.yaml
kubectl --kubeconfig demo.kubeconfig --namespace podinfo rollout status deployment/podinfo
```

Затем Service:

```bash
kubectl --kubeconfig demo.kubeconfig apply --filename app/service.yaml
```

Затем Ingress:

```bash
kubectl --kubeconfig demo.kubeconfig apply --filename app/ingress.yaml
kubectl --kubeconfig demo.kubeconfig --namespace podinfo get ingress podinfo
```

## Шаг 8: проверка

Хост под доменом вашего тенанта уже резолвится на ingress Cozystack через wildcard, отдельная настройка DNS не нужна. Обратитесь к своему хосту:

```bash
curl --silent http://podinfo.<tenant-host>/ | head
```

Должен прийти JSON-приветствие podinfo, а хост открывает UI podinfo в браузере.

## Удаление

Уберите приложение из гостевого кластера:

```bash
kubectl --kubeconfig demo.kubeconfig delete --filename app/
```

Удалите пул нод, затем кластер. Порядок важен: пулы удаляются до кластера, которому они принадлежат. Это можно сделать со страницы каждого приложения в дашборде (действие удаления) или с управляющего кластера:

```bash
kubectl --namespace tenant-root delete kubernetesnodes.apps.cozystack.io demo-md0
kubectl --namespace tenant-root delete kubernetes.apps.cozystack.io demo
```
