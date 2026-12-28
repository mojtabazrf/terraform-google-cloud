# Terraform State Migration and Docker Import

**Google Cloud hands-on lab · 04 · Passed**

I migrated Terraform state to Cloud Storage and back, tracked a manual bucket change and imported an existing NGINX container. I then changed its published port through Terraform.

## Cloud Shell setup

I configured Cloud Shell to install Terraform from HashiCorp’s APT repository at startup.

<details>
<summary>Cloud Shell installation script</summary>

```bash
cat <<'EOF' > ~/.customize_environment
wget -O - https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
EOF
```

</details>

```bash
bash ~/.customize_environment
terraform --version
```

**Result** — I verified the Terraform CLI installation in Cloud Shell.

## 1. Configuring a local backend

I set a custom path for local state and created a bucket with uniform bucket-level access. I used the project ID as its name, shown as `<lab-bucket>` in the backend excerpt.

```hcl
# main.tf
terraform {
  backend "local" {
    path = "terraform/state/terraform.tfstate"
  }
}

variable "project_id" { type = string }
variable "region" { type = string }

provider "google" {
  project = var.project_id
  region  = var.region
}

resource "google_storage_bucket" "test-bucket-for-state" {
  name                        = var.project_id
  location                    = "US"
  uniform_bucket_level_access = true
}
```

```bash
terraform init
terraform apply
terraform show
```

**Result** — I found `google_storage_bucket.test-bucket-for-state` in the local state at `terraform/state/terraform.tfstate`.

## 2. Moving state to Cloud Storage

I replaced the local backend with the GCS backend and confirmed the state migration.

```hcl
terraform {
  backend "gcs" {
    bucket = "<lab-bucket>"
    prefix = "terraform/state"
  }
}
```

```bash
terraform init -migrate-state
```

**Result** — I verified the object `terraform/state/default.tfstate` in the Cloud Storage console.

## 3. Detecting a manual change

I added the label `key=value` directly to the bucket in the console, then refreshed Terraform state.

```bash
terraform refresh
terraform show
```

**Result** — The refreshed state included the label I had added outside Terraform.

```hcl
labels = {
  "key" = "value"
}
```

## 4. Returning to local state and removing the bucket

I restored the original local backend and migrated state back before deleting the bucket.

```hcl
terraform {
  backend "local" {
    path = "terraform/state/terraform.tfstate"
  }
}
```

```bash
terraform init -migrate-state
```

I then updated the lab bucket so Terraform could delete the remaining state object with the bucket.

```diff
  uniform_bucket_level_access = true
+ force_destroy               = true
```

```bash
terraform apply
terraform destroy
```

**Result** — Terraform removed the bucket and its contents while the active backend remained local.

## 5. Starting NGINX outside Terraform

I launched a Docker container from the Cloud Shell terminal and opened the web preview on port `8080`.

```bash
docker run --name hashicorp-learn --detach --publish 8080:80 nginx:latest
docker ps
```

**Result** — I saw the NGINX welcome page through the host mapping `8080:80`.

## 6. Preparing the Docker provider

I cloned the import example, updated its Docker provider constraint and initialized the workspace.

```bash
git clone https://github.com/hashicorp/learn-terraform-import.git
cd learn-terraform-import
sed -i 's/version = "~> 3.0.2"/version = ">= 3.5"/' terraform.tf
terraform init -upgrade
```

I removed the Windows named-pipe setting from `main.tf` and declared the import target in `docker.tf`.

```hcl
# main.tf
provider "docker" {}

# docker.tf
resource "docker_container" "web" {}
```

**Result** — The provider used the Cloud Shell Docker environment, and `docker_container.web` was ready for import.

## 7. Importing the running container

I retrieved the full container ID, imported it and inspected the resulting state.

```bash
docker ps
terraform import docker_container.web "$(docker inspect -f '{{.Id}}' hashicorp-learn)"
terraform show
terraform plan
```

**Result** — The running container appeared in Terraform state. The first plan reported that the empty resource block was missing `image` and `name`.

## 8. Matching the configuration to the imported state

I used the state output as a starting point for `docker.tf` in this single-resource workspace.

```bash
terraform show -no-color > docker.tf
terraform plan
```

**Result** — The plan flagged the deprecated `links` argument and read-only fields such as `id` and `network_data`.

I removed those fields and kept the image, name and port configuration.

```hcl
resource "docker_container" "web" {
  name  = "hashicorp-learn"
  image = "nginx:latest"

  ports {
    external = 8080
    internal = 80
    ip       = "0.0.0.0"
    protocol = "tcp"
  }
}
```

```bash
terraform plan
terraform apply
```

**Result** — The configuration errors cleared. Terraform managed the existing container with its original port mapping.

## 9. Managing the NGINX image

I checked the image tag, declared the image as a separate resource and applied it before changing the container reference.

```bash
image_id="$(docker inspect -f '{{.Image}}' hashicorp-learn)"
docker image inspect "$image_id" -f '{{.RepoTags}}'
```

```hcl
resource "docker_image" "nginx" {
  name = "nginx:latest"
}
```

```bash
terraform apply
```

I then referenced the managed image ID inside `docker_container.web`.

```diff
- image = "nginx:latest"
+ image = docker_image.nginx.image_id
```

```bash
terraform apply
```

**Result** — Terraform tracked the image and container separately. The matching image ID left the container in place.

## 10. Changing the published port

I changed the host port while keeping NGINX on port `80` inside the container.

```diff
- external = 8080
+ external = 8081
  internal = 80
```

```bash
terraform apply
docker ps
```

**Result** — Terraform replaced the container. I verified the new container ID and the updated port mapping.

| Check | Before | After |
| --- | --- | --- |
| Host → container | `8080 → 80/tcp` | `8081 → 80/tcp` |
| Container name | `hashicorp-learn` | `hashicorp-learn` |
| Container ID | Imported ID | New ID |

## 11. Removing the Docker resources

I destroyed the managed container and image, then checked for a running container with the original name.

```bash
terraform destroy
docker ps --filter "name=hashicorp-learn"
```

**Result** — The final query returned no matching containers.

---

[Project overview](./README.md) · [Previous lab](./03-terraform-modules.md) · [Next lab](./05-terraform-challenge.md)
