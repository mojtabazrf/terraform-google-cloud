# Using and Building Terraform Modules on Google Cloud

**Google Cloud hands-on lab · 03 · Passed**

I used a Registry module to deploy a VPC with three subnets. In a separate configuration, I built a local Cloud Storage module and uploaded two HTML files to a versioned bucket.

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

## 1. Checking out the network example

I cloned the Google Cloud network module repository and checked out the example at tag `v6.0.1`.

```bash
git clone https://github.com/terraform-google-modules/terraform-google-network
cd terraform-google-network
git checkout tags/v6.0.1 -b v6.0.1
cd examples/simple_project
```

**Result** — I had a separate root configuration in `examples/simple_project`. Its Registry module used the version constraint `~> 6.0`.

## 2. Configuring the VPC and subnets

I set the network name to `example-vpc` and the MTU to 1,460 bytes. I placed all three subnets in the lab region. The excerpts use variables for the project and region.

<details>
<summary>Root inputs and Registry module configuration</summary>

```hcl
# variables.tf
variable "project_id" { type = string }
variable "region" { type = string }

variable "network_name" {
  type    = string
  default = "example-vpc"
}
```

```hcl
# main.tf
module "test-vpc-module" {
  source       = "terraform-google-modules/network/google"
  version      = "~> 6.0"
  project_id   = var.project_id
  network_name = var.network_name
  mtu          = 1460

  subnets = [
    {
      subnet_name   = "subnet-01"
      subnet_ip     = "10.10.10.0/24"
      subnet_region = var.region
    },
    {
      subnet_name           = "subnet-02"
      subnet_ip             = "10.10.20.0/24"
      subnet_region         = var.region
      subnet_private_access = "true"
      subnet_flow_logs      = "true"
    },
    {
      subnet_name               = "subnet-03"
      subnet_ip                 = "10.10.30.0/24"
      subnet_region             = var.region
      subnet_flow_logs          = "true"
      subnet_flow_logs_interval = "INTERVAL_10_MIN"
      subnet_flow_logs_sampling = 0.7
      subnet_flow_logs_metadata = "INCLUDE_ALL_METADATA"
      subnet_flow_logs_filter   = "false"
    }
  ]
}
```

</details>

I exposed the module’s network and subnet attributes through the root outputs.

<details>
<summary>Network outputs in outputs.tf</summary>

```hcl
output "network_name" { value = module.test-vpc-module.network_name }
output "network_self_link" { value = module.test-vpc-module.network_self_link }
output "project_id" { value = module.test-vpc-module.project_id }
output "subnets_names" { value = module.test-vpc-module.subnets_names }
output "subnets_ips" { value = module.test-vpc-module.subnets_ips }
output "subnets_regions" { value = module.test-vpc-module.subnets_regions }
output "subnets_private_access" { value = module.test-vpc-module.subnets_private_access }
output "subnets_flow_logs" { value = module.test-vpc-module.subnets_flow_logs }
output "subnets_secondary_ranges" { value = module.test-vpc-module.subnets_secondary_ranges }
output "route_names" { value = module.test-vpc-module.route_names }
```

</details>

```bash
terraform init
terraform apply
```

**Result** — Terraform created `example-vpc` and returned the following subnet settings.

| Subnet | CIDR | VPC Flow Logs | Additional settings |
| --- | --- | --- | --- |
| `subnet-01` | `10.10.10.0/24` | Off | Default settings |
| `subnet-02` | `10.10.20.0/24` | On | Private Google Access enabled |
| `subnet-03` | `10.10.30.0/24` | On | 10-minute aggregation, 70% sampling, all metadata |

The `subnet-03` logging flag was on. Its `false` filter excluded all records.

## 3. Removing the network

I destroyed the network resources and removed the example checkout before starting the storage deployment.

```bash
terraform destroy
cd ~
rm -r -- ./terraform-google-network
```

**Result** — Terraform removed the VPC and its three subnets.

## 4. Creating the local module

I created a new root configuration and separated the bucket resource, input variables and output into three files. I also added a README and the lab’s Apache 2.0 license notice.

```bash
touch main.tf variables.tf outputs.tf
module_dir="modules/gcs-static-website-bucket"
mkdir -p "$module_dir"
touch "$module_dir"/{website.tf,variables.tf,outputs.tf,README.md,LICENSE}
```

**Result** — My root configuration could reference the child module at `./modules/gcs-static-website-bucket`.

## 5. Defining the bucket and its inputs

I enabled uniform bucket-level access and object versioning. I used dynamic blocks for lifecycle rules, retention and encryption so the root configuration could supply those settings separately.

<details>
<summary>Child module inputs in variables.tf</summary>

```hcl
variable "name" { type = string }
variable "project_id" { type = string }
variable "location" { type = string }

variable "storage_class" {
  type    = string
  default = null
}

variable "labels" {
  type    = map(string)
  default = null
}

variable "bucket_policy_only" {
  type    = bool
  default = true
}

variable "iam_members" {
  type    = list(object({ role = string, member = string }))
  default = []
}

variable "versioning" {
  type    = bool
  default = true
}

variable "force_destroy" {
  type    = bool
  default = true
}

variable "retention_policy" {
  type = object({
    is_locked        = bool
    retention_period = number
  })
  default = null
}

variable "encryption" {
  type    = object({ default_kms_key_name = string })
  default = null
}

variable "lifecycle_rules" {
  type = list(object({
    action    = any
    condition = any
  }))
  default = []
}
```

</details>

<details>
<summary>Bucket resource in website.tf</summary>

```hcl
resource "google_storage_bucket" "bucket" {
  name                        = var.name
  project                     = var.project_id
  location                    = var.location
  storage_class               = var.storage_class
  labels                      = var.labels
  force_destroy               = var.force_destroy
  uniform_bucket_level_access = true

  versioning {
    enabled = var.versioning
  }

  dynamic "retention_policy" {
    for_each = var.retention_policy == null ? [] : [var.retention_policy]
    content {
      is_locked        = var.retention_policy.is_locked
      retention_period = var.retention_policy.retention_period
    }
  }

  dynamic "encryption" {
    for_each = var.encryption == null ? [] : [var.encryption]
    content {
      default_kms_key_name = var.encryption.default_kms_key_name
    }
  }

  dynamic "lifecycle_rule" {
    for_each = var.lifecycle_rules
    content {
      action {
        type          = lifecycle_rule.value.action.type
        storage_class = lookup(lifecycle_rule.value.action, "storage_class", null)
      }
      condition {
        age                   = lookup(lifecycle_rule.value.condition, "age", null)
        created_before        = lookup(lifecycle_rule.value.condition, "created_before", null)
        with_state            = lookup(lifecycle_rule.value.condition, "with_state", null)
        matches_storage_class = lookup(lifecycle_rule.value.condition, "matches_storage_class", null)
        num_newer_versions    = lookup(lifecycle_rule.value.condition, "num_newer_versions", null)
      }
    }
  }
}
```

</details>

```hcl
# modules/gcs-static-website-bucket/outputs.tf
output "bucket" {
  value = google_storage_bucket.bucket
}
```

**Result** — The child module exposed the bucket object to the root configuration. I left the optional retention policy and customer-managed encryption key unset.

## 6. Applying the lifecycle rule

I used the project ID as the bucket name and passed a 365-day deletion rule to the local module.

```hcl
# Root variables.tf
variable "project_id" { type = string }
variable "name" { type = string }
variable "region" { type = string }

# Root main.tf
module "gcs-static-website-bucket" {
  source     = "./modules/gcs-static-website-bucket"
  name       = var.name
  project_id = var.project_id
  location   = var.region

  lifecycle_rules = [{
    action    = { type = "Delete" }
    condition = { age = 365, with_state = "ANY" }
  }]
}
```

In the root output below, I corrected the quoted expression in the lab text to return the bucket’s name.

```hcl
# Root outputs.tf
output "bucket-name" {
  value = module.gcs-static-website-bucket.bucket.name
}
```

```bash
terraform init
terraform apply
```

**Result** — Terraform created the versioned bucket. The rule covered both live and noncurrent object versions once they reached 365 days of age.

## 7. Uploading and checking the HTML files

I downloaded the two sample pages and uploaded them with the Google Cloud CLI. The commands below use the raw file URL for both downloads.

```bash
site="https://raw.githubusercontent.com/hashicorp/learn-terraform-modules/master/modules/aws-s3-static-website-bucket/www"
curl -fsSL "$site/index.html" -o index.html
curl -fsSL "$site/error.html" -o error.html

bucket="$(gcloud config get-value project)"
gcloud storage cp index.html error.html "gs://${bucket}/"
```

**Result** — I uploaded `index.html` and `error.html` and opened `index.html` through the signed-in Cloud Storage browser endpoint. I did not configure anonymous access.

---

[Project overview](./README.md) · [Previous lab](./02-terraform-lifecycle.md) · [Next lab](./04-terraform-state.md)
