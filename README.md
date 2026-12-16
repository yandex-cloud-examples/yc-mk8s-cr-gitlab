# Непрерывное развертывание контейнеризованных приложений в кластере Yandex Managed Service for Kubernetes® с помощью GitLab

Вы можете:

* Развертывать приложения из контейнера в кластере [Managed Service for Kubernetes®](https://yandex.cloud/ru/docs/managed-kubernetes) через GitLab с помощью инструментов Yandex Cloud. См. [практическое руководство](https://yandex.cloud/ru/docs/managed-gitlab/tutorials/gitlab-containers).
* Сканировать уязвимости Docker-образов в [Yandex Cloud Registry](https://yandex.cloud/ru/docs/cloud-registry) при непрерывном развертывании приложений Managed Service for Kubernetes® через GitLab. См. [практическое руководство](https://yandex.cloud/ru/docs/managed-gitlab/tutorials/cr-scanner-with-k8s-and-gitlab).

Подготовка инфраструктуры для Managed Service for Kubernetes® и Cloud Registry через Terraform описана в практических руководствах. Необходимые для настройки конфигурационные файлы [k8s-and-registry-for-gitlab.tf](k8s-and-registry-for-gitlab.tf) и [k8s-and-registry-for-gitlab.auto.tfvars](k8s-and-registry-for-gitlab.auto.tfvars) расположены в этом репозитории.

Перед применением конфигурации укажите значения переменных в файле `k8s-and-registry-for-gitlab.auto.tfvars`:

* `folder_id` — идентификатор каталога.
* `k8s_version` — версия Kubernetes.
* `sa_name` — имя сервисного аккаунта.
* `registry_name` — имя реестра Cloud Registry.
* `zone_id` — зона доступности для подсети и группы узлов кластера.

После применения конфигурации (`terraform apply`) API-ключ для доступа к реестру из GitLab создаётся автоматически ресурсом `yandex_iam_service_account_api_key`. Значение ключа доступно в выводе Terraform как `sensitive`-переменная:

```
terraform output -raw registry_api_key_secret
```

Используйте полученное значение в качестве переменной `CI_REGISTRY_KEY` в настройках GitLab CI/CD.
