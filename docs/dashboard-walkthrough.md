# Прохождение через дашборд

Это вариант лабы «мышкой». Вместо применения манифестов из `tenant/` через `kubectl` ты создаёшь тенант-кластер Kubernetes и его пул нод из дашборда Cozystack, забираешь kubeconfig кластера, подключаешься к нему через `kubectl` по OIDC (`kubelogin`) и разворачиваешь пример приложения внутрь.

Путь только через `kubectl` лежит в [README](../README.md). Этот гайд и тот приводят к одному итогу: podinfo, отдаваемый через ingress тенанта.

## Про скриншоты

Картинки ниже: плейсхолдеры. Положи свои снимки в `docs/images/` под теми именами файлов, что указаны здесь. Снимай их на чистом кластере и обрезай всё, что относится к конкретному кластеру (реальные хосты, имена тенантов, email пользователей), перед коммитом, потому что это публичный репозиторий.

## Требования

- Управляющий кластер Cozystack версии **v1.8.0 или новее** и доступ к его дашборду.
- Тенант, в который можно разворачивать (например `tenant-root`), и вход в дашборд под ним.
- Для пути доступа через `kubelogin`: на платформе должен быть включён OIDC-сервер (`authentication.oidc.enabled`). См. [доки Cozystack по OIDC](https://cozystack.io/docs/operations/oidc/enable_oidc/). Без него используй аварийный путь через `admin.conf` в Шаге 6.
- `kubectl` на твоей машине плюс [krew](https://krew.sigs.k8s.io/) для установки плагина `kubelogin`.
- DNS-имя, которое резолвится на ingress Cozystack и направлено на этот тенант-кластер. В гайде используется плейсхолдер `podinfo.demo.example.com`.

## Шаг 1: открыть дашборд и переключиться на свой тенант

Войди в дашборд Cozystack. В зависимости от настройки платформы ты попадёшь либо на кнопку OIDC-входа, которая перекидывает в Keycloak, либо на вход по токену, куда вставляешь токен из kubeconfig тенанта.

Внутри переключи активный тенант на тот, в который разворачиваешь (например `tenant-root`), через переключатель тенантов.

![Переключатель тенантов в дашборде](images/01-tenant-switch.png)

_Скриншот: дашборд с переключателем тенантов, выставленным на твой тенант._

## Шаг 2: создать тенант-кластер Kubernetes

Открой вкладку **Catalog**, найди приложение **Kubernetes** и нажми **Deploy**.

![Catalog с приложением Kubernetes](images/02-catalog-kubernetes.png)

_Скриншот: вкладка Catalog, выбрано приложение Kubernetes._

В форме деплоя есть **визуальный редактор** и **YAML-редактор**; между ними можно переключаться. Выстави следующее:

- **Name**: `demo`. После деплоя кластера изменить нельзя.
- **Version**: минорную версию Kubernetes от `v1.31` до `v1.35` (в лабе `v1.33`).
- **Storage class**: `replicated` (после создания изменить нельзя).
- **etcd replicas**: `3` для отказоустойчивого control plane или `1` для одной ноды или небольшого кластера. Три члена разъезжаются по трём разным нодам, и каждому нужен том из дефолтного StorageClass кластера; если этот класс есть не минимум на трёх нодах, третий член останется в Pending.
- **Ingress-контроллер**: включи addon ingress-nginx, выставь способ публикации `Proxied` и добавь своё имя хоста (`podinfo.demo.example.com`) в список hosts. `Proxied` публикует ingress тенанта через родительский ingress Cozystack.
- **cert-manager**: включи, если хочешь TLS-сертификаты внутри тенант-кластера.

![Форма деплоя Kubernetes](images/03-kubernetes-deploy-form.png)

_Скриншот: форма деплоя Kubernetes с выставленными name, version, storage class, etcd и addon ingress._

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

Снова в **Catalog** найди приложение **Kubernetes Nodes** и нажми **Deploy**. Выстави:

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

Открой страницу приложения `demo` в дашборде и смотри статус. Дождись, пока control plane, etcd, рабочая нода и ingress-контроллер поднимутся, а кластер сообщит Ready.

![Статус приложения Kubernetes](images/05-cluster-ready.png)

_Скриншот: страница приложения `demo` с кластером в статусе Ready._

## Шаг 5: найти kubeconfig в дашборде

Открой страницу приложения `demo` и перейди на его вкладку **Secrets**. Там будет несколько файлов kubeconfig:

- `admin.conf`: обычный kubeconfig кластера.
- `super-admin.conf`: расширенные права, для диагностики и обслуживания.

Если ты включил OIDC в Шаге 2, платформа также пишет OIDC-kubeconfig в Secret с именем `kubernetes-demo-oidc-kubeconfig` в твоём тенант-namespace. Этот файл содержит CA кластера, внешний URL API-сервера и exec-блок `kubectl oidc-login`.

![Вкладка Secrets с файлами kubeconfig](images/06-secrets-kubeconfig.png)

_Скриншот: вкладка Secrets на странице приложения `demo`._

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
