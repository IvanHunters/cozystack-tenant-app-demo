# Прохождение через дашборд

Это вариант лабы «мышкой». Вместо применения манифестов из `tenant/` через `kubectl` ты создаёшь тенант-кластер Kubernetes и его пул нод из дашборда Cozystack, забираешь kubeconfig кластера, подключаешься к нему через `kubectl` по OIDC (`kubelogin`) и разворачиваешь пример приложения внутрь.

Путь только через `kubectl` лежит в [README](../README.md). Этот гайд и тот приводят к одному итогу: podinfo, отдаваемый через ingress тенанта.

## Про скриншоты

Скриншоты шагов создания (Marketplace и формы деплоя) сняты с реального дашборда и обрезаны: верхняя плашка с хостом и email убрана, в кадре только generic-элементы. Скриншоты шагов «Ready» и «Secrets» будут добавлены позже. Если делаешь свои снимки, клади их в `docs/images/` и обрезай всё, что указывает на конкретный кластер (хосты, имена тенантов, email), перед коммитом: репозиторий публичный.

## Требования

- Управляющий кластер Cozystack версии **v1.8.0 или новее** и доступ к его дашборду.
- Тенант, в который можно разворачивать (например `tenant-root`), и вход в дашборд под ним.
- Для пути доступа через `kubelogin`: на платформе должен быть включён OIDC-сервер (`authentication.oidc.enabled`). См. [доки Cozystack по OIDC](https://cozystack.io/docs/operations/oidc/enable_oidc/). Без него используй аварийный путь через `admin.conf` в Шаге 6.
- `kubectl` на твоей машине плюс [krew](https://krew.sigs.k8s.io/) для установки плагина `kubelogin`.
- DNS-имя, которое резолвится на ingress Cozystack и направлено на этот тенант-кластер. В гайде используется плейсхолдер `podinfo.demo.example.com`.

## Шаг 1: открыть дашборд и переключиться на свой тенант

Войди в дашборд Cozystack. В зависимости от настройки платформы ты попадёшь либо на кнопку OIDC-входа, которая перекидывает в Keycloak, либо на вход по токену, куда вставляешь токен из kubeconfig тенанта.

В верхней панели есть разделы **Console**, **Marketplace** и **Admin**, а рядом селектор **Tenant**. Переключи его на тот тенант, в который разворачиваешь (например `root`).

## Шаг 2: создать тенант-кластер Kubernetes

Открой раздел **Marketplace** и выбери приложение **Kubernetes** (секция IaaS).

![Marketplace с приложением Kubernetes](images/02-marketplace.png)

_Скриншот: раздел Marketplace, карточка приложения Kubernetes._

В форме деплоя сверху переключатель **Form** / **YAML**. В режиме **Form** выстави следующее:

- **Name**: `demo`. После деплоя кластера изменить нельзя.
- **Version**: минорную версию Kubernetes от `v1.31` до `v1.35` (в лабе `v1.33`).
- **Storage class**: `replicated` (после создания изменить нельзя).
- **etcd replicas**: `3` для отказоустойчивого control plane или `1` для одной ноды или небольшого кластера. Три члена разъезжаются по трём разным нодам, и каждому нужен том из дефолтного StorageClass кластера; если этот класс есть не минимум на трёх нодах, третий член останется в Pending.
- **Ingress-контроллер**: включи addon ingress-nginx, выставь способ публикации `Proxied` и добавь своё имя хоста (`podinfo.demo.example.com`) в список hosts. `Proxied` публикует ingress тенанта через родительский ingress Cozystack.
- **cert-manager**: включи, если хочешь TLS-сертификаты внутри тенант-кластера.

![Форма деплоя Kubernetes](images/03-kubernetes-deploy-form.png)

_Скриншот: верх формы деплоя Kubernetes (name `demo`, namespace, storageClass, version). Поля etcd, oidc и addons ниже по форме._

Если нужен доступ `kubectl` по OIDC (Шаг 7), переключись в **YAML-редактор** и добавь блок `oidc`. В режиме `System` кластер доверяет realm платформенного Keycloak и привязывает перечисленных пользователей по email:

```yaml
spec:
  oidc:
    mode: System
    users:
      - email: you@example.com
        role: admin   # привязка к ClusterRole/cluster-admin; "view" привязывает к ClusterRole/view
```

Нажми **Deploy**.

## Шаг 3: создать пул рабочих нод

Начиная с Cozystack v1.8.0 приложение Kubernetes само рабочих нод не создаёт. Пулы нод вынесены в отдельный ресурс, по одному на пул, каждый назван `<cluster>-<pool>` и указывает на свой кластер.

Снова в **Marketplace** выбери приложение **KubernetesNodes** (секция IaaS). Выстави:

- **Name**: `demo-md0` (именование `<cluster>-md0` и привязывает пул к кластеру `demo`).
- **Cluster**: `demo`.
- **Min replicas**: `1` (хотя бы одна, иначе ingress-контроллеру негде запуститься).
- **Roles**: добавь `ingress-nginx`, чтобы ingress-контроллер встал на этот пул.
- **Instance type / disk size / storage class**: для лабы хватит маленьких значений (например `u1.medium`, `20Gi`, `replicated`).
- **Version**: держи равной версии кластера (`v1.33`).

![Форма деплоя Kubernetes Nodes](images/04-kubernetes-nodes-form.png)

_Скриншот: форма деплоя Kubernetes Nodes для `demo-md0`._

Нажми **Deploy**.

## Шаг 4: дождаться статуса Ready

Открой страницу приложения `demo` в разделе **Console** и смотри статус. Дождись, пока control plane, etcd, рабочая нода и ingress-контроллер поднимутся, а кластер сообщит Ready.

## Шаг 5: найти kubeconfig в дашборде

Открой страницу приложения `demo` и перейди на его вкладку **Secrets**. Там будет несколько файлов kubeconfig:

- `admin.conf`: обычный kubeconfig кластера.
- `super-admin.conf`: расширенные права, для диагностики и обслуживания.

Если ты включил OIDC в Шаге 2, платформа также пишет OIDC-kubeconfig в Secret с именем `kubernetes-demo-oidc-kubeconfig` в твоём тенант-namespace. Этот файл содержит CA кластера, внешний URL API-сервера и exec-блок `kubectl oidc-login`.

## Шаг 6: забрать kubeconfig

**Путь OIDC (рекомендуется).** Забери OIDC-kubeconfig с управляющего кластера:

```bash
kubectl --namespace tenant-root get secret kubernetes-demo-oidc-kubeconfig \
  --output=jsonpath='{.data.kubeconfig}' | base64 -d > demo.kubeconfig
```

**Аварийный путь (без OIDC).** Если OIDC-сервера на платформе нет, используй статический admin-kubeconfig и пропусти Шаг 7:

```bash
kubectl --namespace tenant-root get secret kubernetes-demo-admin-kubeconfig \
  --output=go-template='{{ printf "%s\n" (index .data "admin.conf" | base64decode) }}' > demo.kubeconfig
```

## Шаг 7: поставить kubelogin и подключиться

Поставь плагин `kubelogin`:

```bash
kubectl krew install oidc-login
```

Сделай первый вызов к гостевому кластеру. `kubectl oidc-login` откроет страницу входа Keycloak в браузере на `localhost:8000` (с запасным `localhost:18000`), поймает токен и закэширует его локально. Последующие вызовы идут молча, пока токен не истечёт:

```bash
kubectl --kubeconfig demo.kubeconfig get nodes
```

Рабочая нода должна быть в `Ready`.

Про CA: сгенерированный kubeconfig несёт CA API-сервера, но не CA OIDC-издателя. Если твой Keycloak на приватном CA, передай его в `kubelogin`; см. [доки Cozystack по приватному CA](https://cozystack.io/docs/operations/oidc/self-signed-certificates/).

## Шаг 8: развернуть приложение в гостевом кластере

Отредактируй `app/ingress.yaml` и выставь `spec.rules[0].host` в имя хоста из Шага 2. Затем примени манифесты `app/` к гостевому кластеру:

```bash
kubectl --kubeconfig demo.kubeconfig apply --filename app/
```

```bash
kubectl --kubeconfig demo.kubeconfig --namespace podinfo get pods,svc,ingress
```

## Шаг 9: проверка

Когда DNS для твоего хоста будет указывать на ingress Cozystack:

```bash
curl --silent http://podinfo.demo.example.com/ | head
```

Должен прийти JSON-приветствие podinfo, а хост открывает UI podinfo в браузере.

## Удаление

Убери приложение из гостевого кластера:

```bash
kubectl --kubeconfig demo.kubeconfig delete --filename app/
```

Удали пул нод, затем кластер. Порядок важен: пулы удаляются до кластера, которому они принадлежат. Это можно сделать со страницы каждого приложения в дашборде (действие удаления) или с управляющего кластера:

```bash
kubectl --namespace tenant-root delete kubernetesnodes.apps.cozystack.io demo-md0
kubectl --namespace tenant-root delete kubernetes.apps.cozystack.io demo
```
