# Build Infrastructure with Terraform on Google Cloud

**Google Cloud challenge lab · 05 · Passed**

I brought two existing Compute Engine VMs under Terraform management, migrated their state to Cloud Storage and connected them to separate subnets in a new VPC.

*The code excerpts reflect the lab settings. Results are summarized, with the original plan count shown in step 2.*

## Cloud Shell setup

I installed Terraform from HashiCorp’s APT repository using my Cloud Shell startup script.

<details>
<summary>Cloud Shell installation script</summary>

```bash
cat <<'EOF' > ~/.customize_environment
# Set up HashiCorp repository and install Terraform
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
EOF
```

</details>

```bash
bash ~/.customize_environment
terraform --version
```

**Result** — I confirmed that the Terraform CLI was available in Cloud Shell.

## 1. Project structure and provider configuration

I created the root configuration and two local modules, `instances` and `storage`. All three used the same project ID, region and zone.

```bash
PROJECT_ID="$(gcloud config get-value project)"
ZONE="us-east4-c"

mkdir -p modules/{instances,storage}
touch main.tf
touch modules/instances/{instances,outputs}.tf
touch modules/storage/{storage,outputs}.tf

for dir in . modules/instances modules/storage; do
  cat > "$dir/variables.tf" <<EOF
variable "project_id" { default = "$PROJECT_ID" }
variable "region" { default = "us-east4" }
variable "zone" { default = "$ZONE" }
EOF
done
```

I configured the Google provider in `main.tf`.

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 6.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
  zone    = var.zone
}
```

```bash
terraform init
```

**Result** — Terraform initialized the working directory and installed the Google provider.

## 2. Importing the existing Compute Engine VMs

I checked the instance IDs, boot images and machine types in the Google Cloud console. I defined both VMs as `e2-micro` instances running Debian 12 on the default network.

<details>
<summary>Module call and original VM definitions</summary>

```hcl
# main.tf
module "instances" {
  source     = "./modules/instances"
  project_id = var.project_id
  region     = var.region
  zone       = var.zone
}
```

```hcl
# modules/instances/instances.tf
resource "google_compute_instance" "tf-instance-1" {
  name         = "tf-instance-1"
  machine_type = "e2-micro"
  zone         = var.zone

  boot_disk {
    initialize_params { image = "debian-cloud/debian-12" }
  }

  network_interface { network = "default" }

  metadata_startup_script   = "#!/bin/bash\n"
  allow_stopping_for_update = true
}

resource "google_compute_instance" "tf-instance-2" {
  name         = "tf-instance-2"
  machine_type = "e2-micro"
  zone         = var.zone

  boot_disk {
    initialize_params { image = "debian-cloud/debian-12" }
  }

  network_interface { network = "default" }

  metadata_startup_script   = "#!/bin/bash\n"
  allow_stopping_for_update = true
}
```

</details>

I initialized the module, imported each VM by its full resource path and reviewed the plan before applying it.

```bash
terraform init

terraform import module.instances.google_compute_instance.tf-instance-1 \
  "projects/${PROJECT_ID}/zones/${ZONE}/instances/tf-instance-1"

terraform import module.instances.google_compute_instance.tf-instance-2 \
  "projects/${PROJECT_ID}/zones/${ZONE}/instances/tf-instance-2"

terraform plan
terraform apply
```

**Result** — I applied both updates in place. The plan showed no additions or deletions.

```text
Plan: 0 to add, 2 to change, 0 to destroy.
```

## 3. Migrating state to Cloud Storage

I created the state bucket through the storage module while Terraform was still using local state.

<details>
<summary>Cloud Storage resource and module call</summary>

```hcl
# modules/storage/storage.tf
resource "google_storage_bucket" "state" {
  project                     = var.project_id
  name                        = "tf-bucket-256475"
  location                    = "US"
  uniform_bucket_level_access = true
  force_destroy               = true
}
```

```hcl
# main.tf
module "storage" {
  source     = "./modules/storage"
  project_id = var.project_id
  region     = var.region
  zone       = var.zone
}
```

</details>

```bash
terraform init && terraform plan && terraform apply
```

Once the bucket existed, I configured the GCS backend in `main.tf` and confirmed the state migration.

```hcl
terraform {
  backend "gcs" {
    bucket = "tf-bucket-256475"
    prefix = "terraform/state"
  }
}
```

```bash
terraform init -migrate-state
```

**Result** — Terraform stored the default workspace state at `gs://tf-bucket-256475/terraform/state/default.tfstate`.

## 4. Resizing both VMs and adding a third instance

I changed the machine type on both imported VMs in `modules/instances/instances.tf`.

```diff
- machine_type = "e2-micro"
+ machine_type = "e2-standard-2"
```

I added a third Debian 12 VM in the same module.

```hcl
resource "google_compute_instance" "tf-instance-079140" {
  name         = "tf-instance-079140"
  machine_type = "e2-standard-2"
  zone         = var.zone

  boot_disk {
    initialize_params { image = "debian-cloud/debian-12" }
  }

  network_interface { network = "default" }
}
```

```bash
terraform init && terraform plan && terraform apply
```

**Result** — All three VMs used `e2-standard-2` in `us-east4-c`.

## 5. Removing the temporary VM

I removed the `tf-instance-079140` resource block from `instances.tf` and reviewed the planned deletion before applying it.

<details>
<summary>Change to the instances module</summary>

```diff
- resource "google_compute_instance" "tf-instance-079140" {
-   name         = "tf-instance-079140"
-   machine_type = "e2-standard-2"
-   zone         = var.zone
-
-   boot_disk {
-     initialize_params { image = "debian-cloud/debian-12" }
-   }
-
-   network_interface { network = "default" }
- }
```

</details>

```bash
terraform init
terraform plan
terraform apply
```

**Result** — Terraform deleted only `tf-instance-079140`. Both imported VMs and the state bucket remained in place.

## 6. Creating the VPC and connecting both VMs

I used version `10.0.0` of the Terraform Registry network module to create a VPC with global routing and two regional subnets.

```hcl
# main.tf
module "vpc" {
  source       = "terraform-google-modules/network/google"
  version      = "10.0.0"
  project_id   = var.project_id
  network_name = "tf-vpc-777931"
  routing_mode = "GLOBAL"

  subnets = [
    {
      subnet_name   = "subnet-01"
      subnet_ip     = "10.10.10.0/24"
      subnet_region = var.region
    },
    {
      subnet_name   = "subnet-02"
      subnet_ip     = "10.10.20.0/24"
      subnet_region = var.region
    }
  ]
}
```

```bash
terraform init && terraform plan && terraform apply
```

After creating the network, I replaced the original `network_interface` block in each VM resource.

```hcl
# tf-instance-1
network_interface {
  network    = "tf-vpc-777931"
  subnetwork = "subnet-01"
}

# tf-instance-2
network_interface {
  network    = "tf-vpc-777931"
  subnetwork = "subnet-02"
}
```

```bash
terraform plan && terraform apply
```

**Result** — Each VM had its own subnet in `us-east4`.

| Compute Engine VM | Machine type | Subnet | IPv4 range |
| --- | --- | --- | --- |
| `tf-instance-1` | `e2-standard-2` | `subnet-01` | `10.10.10.0/24` |
| `tf-instance-2` | `e2-standard-2` | `subnet-02` | `10.10.20.0/24` |

## 7. Configuring the HTTP firewall rule

I used the network module’s `network_self_link` output to attach the ingress rule to the new VPC.

```hcl
# main.tf
resource "google_compute_firewall" "tf-firewall" {
  name          = "tf-firewall"
  network       = module.vpc.network_self_link
  direction     = "INGRESS"
  source_ranges = ["0.0.0.0/0"]

  allow {
    protocol = "tcp"
    ports    = ["80"]
  }
}
```

```bash
terraform init && terraform plan && terraform apply
```

**Result** — The `tf-firewall` rule allowed inbound TCP traffic on port `80` from `0.0.0.0/0` to both VMs on `tf-vpc-777931`.
