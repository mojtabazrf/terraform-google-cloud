# Provisioning a Compute Engine VM with Terraform

**Google Cloud hands-on lab · 01 · Passed**

I deployed a Debian VM from Cloud Shell and matched the instance in the Google Cloud console to the resource Terraform recorded in local state.

## 1. Installing Terraform in Cloud Shell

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

## 2. Defining the VM

I created `instance.tf` and used the lab’s project, zone and Debian image. I represented those three values as inputs in this excerpt.

```bash
touch instance.tf
ls
```

```hcl
# instance.tf
variable "project_id" { type = string }
variable "zone" { type = string }
variable "debian_image" { type = string }

resource "google_compute_instance" "default" {
  project      = var.project_id
  zone         = var.zone
  name         = "terraform"
  machine_type = "e2-medium"

  boot_disk {
    initialize_params {
      image = var.debian_image
    }
  }

  network_interface {
    network = "default"
    access_config {}
  }
}
```

**Result** — I defined one `e2-medium` VM on the existing `default` VPC with a Debian boot disk and an ephemeral external IPv4 address.

## 3. Initializing the provider and reviewing the plan

I initialized the working directory and checked the proposed changes before creating the instance.

```bash
terraform init
terraform plan
```

**Result** — Terraform installed the Google provider and planned to create `google_compute_instance.default`.

| Add | Change | Destroy |
| ---: | ---: | ---: |
| 1 | 0 | 0 |

## 4. Deploying the instance

I reviewed the plan again at the approval prompt, confirmed the deployment and opened **Compute Engine → VM instances**.

```bash
terraform apply
```

**Result** — I found the VM named `terraform` in the assigned zone.

## 5. Verifying local state

I inspected `terraform.tfstate` from Cloud Shell.

```bash
terraform show
```

**Result** — The instance ID was unknown during planning. After deployment, I could see the assigned ID alongside the VM name, zone, boot disk and network interface.

| Terraform address | Compute Engine name | Machine type | VPC |
| --- | --- | --- | --- |
| `google_compute_instance.default` | `terraform` | `e2-medium` | `default` |

---

[Project overview](./README.md) · [Next lab](./02-terraform-lifecycle.md)
