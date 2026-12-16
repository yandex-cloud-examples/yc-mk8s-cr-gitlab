# Continuous deployment of containerized applications to a Yandex Managed Service for Kubernetes® cluster using GitLab

You can:

* Deploy applications from a container to a [Managed Service for Kubernetes®](https://yandex.cloud/en/docs/managed-kubernetes) cluster via GitLab using Yandex Cloud tools. See the [tutorial](https://yandex.cloud/en/docs/managed-gitlab/tutorials/gitlab-containers).
* Scan Docker images for vulnerabilities in [Yandex Cloud Registry](https://yandex.cloud/en/docs/cloud-registry) during continuous deployment of Managed Service for Kubernetes® applications via GitLab. See the [tutorial](https://yandex.cloud/en/docs/managed-gitlab/tutorials/cr-scanner-with-k8s-and-gitlab).

Setting up the infrastructure for Managed Service for Kubernetes® and Cloud Registry using Terraform is described in the tutorials. The required configuration files [k8s-and-registry-for-gitlab.tf](k8s-and-registry-for-gitlab.tf) and [k8s-and-registry-for-gitlab.auto.tfvars](k8s-and-registry-for-gitlab.auto.tfvars) are located in this repository.

Before applying the configuration, specify the variable values in the `k8s-and-registry-for-gitlab.auto.tfvars` file:

* `folder_id` — folder ID.
* `k8s_version` — Kubernetes version.
* `sa_name` — service account name.
* `registry_name` — Cloud Registry name.
* `zone_id` — availability zone for the subnet and the Kubernetes node group.

After running `terraform apply`, the API key for GitLab access to Cloud Registry is created automatically by the `yandex_iam_service_account_api_key` resource. Retrieve the key value from Terraform output:

```
terraform output -raw registry_api_key_secret
```

Use the retrieved value as the `CI_REGISTRY_KEY` variable in your GitLab CI/CD settings.
