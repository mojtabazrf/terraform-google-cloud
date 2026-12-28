# Terraform Resource Lifecycle and Dependencies

**Google Cloud hands-on lab · 02 · Passed**

I compared two changes to the same VM. Adding network tags updated it in place. Switching its boot image replaced it. I then attached a static IP, tested creation order and recorded the VM’s address in Cloud Shell.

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

## 1. Creating the VPC

I created `main.tf` and pinned the Google provider to the lab’s version. I used variables for the project, region and zone in these excerpts.

```bash
touch main.tf
```

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "3.5.0"
    }
  }
}

variable "project_id" { type = string }
variable "region" { type = string }
variable "zone" { type = string }

provider "google" {
  project = var.project_id
  region  = var.region
  zone    = var.zone
}

resource "google_compute_network" "vpc_network" {
  name = "terraform-network"
}
```

```bash
terraform init
terraform apply
terraform show
```

**Result** — I verified `terraform-network` in the Google Cloud console and found `google_compute_network.vpc_network` in state.

## 2. Adding a Debian VM

I referenced the VPC by name in the VM’s network interface.

```hcl
resource "google_compute_instance" "vm_instance" {
  name         = "terraform-instance"
  machine_type = "e2-micro"

  boot_disk {
    initialize_params { image = "debian-cloud/debian-12" }
  }

  network_interface {
    network = google_compute_network.vpc_network.name
    access_config {}
  }
}
```

```bash
terraform apply
```

**Result** — Terraform created `terraform-instance` on the existing VPC with an ephemeral external IP.

## 3. Updating the tags and replacing the boot image

I applied these edits separately and compared the action Terraform proposed for each one.

```diff
  machine_type = "e2-micro"
+ tags         = ["web", "dev"]
```

```bash
terraform apply
```

**Result** — The plan marked the VM with `~`. Terraform added both tags to the existing instance.

I then changed the boot image to Container-Optimized OS.

```diff
- image = "debian-cloud/debian-12"
+ image = "cos-cloud/cos-stable"
```

```bash
terraform apply
terraform show
```

**Result** — The plan marked the VM with `-/+`. Terraform deleted the Debian instance and created its replacement under the same name.

## 4. Destroying and rebuilding the environment

I removed the VM and VPC, then rebuilt them from the same configuration.

```bash
terraform destroy
terraform apply
```

**Result** — Terraform deleted the VM before the VPC. During the rebuild, it created the VPC first and then attached the new VM.

## 5. Reserving and attaching a static IP

I added a regional address and checked the plan before editing the VM.

```hcl
resource "google_compute_address" "vm_static_ip" {
  name = "terraform-static-ip"
}
```

```bash
terraform plan
```

**Result** — The first plan proposed one new address and no change to the VM.

I then referenced the reserved address in the VM’s `access_config` block and saved the revised plan.

```hcl
network_interface {
  network = google_compute_network.vpc_network.self_link

  access_config {
    nat_ip = google_compute_address.vm_static_ip.address
  }
}
```

```bash
terraform plan -out=static_ip
terraform apply static_ip
```

**Result** — Terraform reserved `terraform-static-ip` before updating the VM’s interface. The reference to `.address` established that dependency.

## 6. Creating a second VM after a storage bucket

I modeled an application that required a Cloud Storage bucket at startup. The second VM used `depends_on` to declare that requirement.

<details>
<summary>Bucket and second VM in main.tf</summary>

```hcl
resource "google_storage_bucket" "example_bucket" {
  name     = var.project_id
  location = "US"

  website {
    main_page_suffix = "index.html"
    not_found_page   = "404.html"
  }
}

resource "google_compute_instance" "another_instance" {
  depends_on   = [google_storage_bucket.example_bucket]
  name         = "terraform-instance-2"
  machine_type = "e2-micro"

  boot_disk {
    initialize_params { image = "cos-cloud/cos-stable" }
  }

  network_interface {
    network = google_compute_network.vpc_network.self_link
    access_config {}
  }
}
```

</details>

```bash
terraform plan
terraform apply
```

**Result** — Terraform created the bucket before `terraform-instance-2`. Both VMs used the same VPC.

```mermaid
flowchart TD
    VPC["terraform-network"] -->|network| VM1["terraform-instance"]
    IP["terraform-static-ip"] -->|nat_ip| VM1
    VPC -->|network| VM2["terraform-instance-2"]
    Bucket["Cloud Storage bucket"] -->|depends_on| VM2
```

I removed `another_instance` and `example_bucket` from `main.tf` and applied the change.

```bash
terraform apply
```

**Result** — Terraform removed the second VM and bucket. The first VM, static IP and VPC remained in place.

## 7. Recording the VM’s external IP

I added this provisioner inside `google_compute_instance.vm_instance`.

```hcl
provisioner "local-exec" {
  command = "echo ${self.name}: ${self.network_interface[0].access_config[0].nat_ip} >> ip_address.txt"
}
```

```bash
terraform apply
```

**Result** — Terraform reported no changes. The VM already existed, so the creation-time provisioner did not run and `ip_address.txt` was missing.

I marked the VM for replacement with the command used in the lab, applied the plan and checked the file in Cloud Shell.

```bash
terraform taint google_compute_instance.vm_instance
terraform apply
cat ip_address.txt
```

**Result** — The replacement triggered `local-exec`. I found `terraform-instance` and its reserved external IP in the local file.

---

[Project overview](./README.md) · [Previous lab](./01-terraform-compute.md) · [Next lab](./03-terraform-modules.md)
