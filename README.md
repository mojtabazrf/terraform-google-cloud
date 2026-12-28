# Terraform on Google Cloud

**4 hands-on labs and 1 challenge lab passed** · Terraform · Google Cloud · Docker

I used Terraform to manage both new and existing infrastructure. In the [final challenge](./05-terraform-challenge.md), I imported two Compute Engine VMs, reviewed the plan and applied the initial changes without replacing either instance.

## Project log

| Lab | What I changed | Result |
| --- | --- | --- |
| [01 · Compute Engine](./01-terraform-compute.md) | Provisioned a Debian VM on the default VPC. | I matched the deployed VM to its resource in local state. |
| [02 · Resource lifecycle](./02-terraform-lifecycle.md) | Updated tags, switched boot images and attached a static IP. | The tag change kept the VM in place. The image change replaced it. |
| [03 · Terraform modules](./03-terraform-modules.md) | Used a Registry network module and built a local storage module. | I deployed three subnets and a versioned bucket with a 365-day lifecycle rule. |
| [04 · State and imports](./04-terraform-state.md) | Migrated state, tracked a manual label change and imported NGINX. | I changed the container’s host port from `8080` to `8081` through Terraform. |
| [05 · Final challenge](./05-terraform-challenge.md) | Resized both VMs, added and removed a third, then configured networking. | The two remaining VMs used separate subnets. Terraform stored state in Cloud Storage. |

## Final challenge

My first plan after importing the existing VMs showed **two in-place updates**.

```text
Plan: 0 to add, 2 to change, 0 to destroy.
```

I then migrated the state, resized both VMs from `e2-micro` to `e2-standard-2` and connected them to separate subnets in `us-east4`. I applied the lab’s TCP port 80 ingress rule to the new VPC.

```mermaid
flowchart TD
    TF["Terraform in Cloud Shell"] -->|Remote state| GCS["Cloud Storage · terraform/state"]
    TF -->|Network module 10.0.0| VPC["tf-vpc-777931 · Global routing"]
    FW["tf-firewall · TCP 80 from 0.0.0.0/0"] -->|Ingress| VPC
    VPC --> S1["subnet-01 · 10.10.10.0/24"]
    VPC --> S2["subnet-02 · 10.10.20.0/24"]
    S1 --- VM1["tf-instance-1 · e2-standard-2"]
    S2 --- VM2["tf-instance-2 · e2-standard-2"]
```

[View the code and results for all seven challenge tasks](./05-terraform-challenge.md)

## About the lab records

Each Markdown file follows the order in which I changed the infrastructure, including resources I later removed. The HCL and shell snippets are excerpts from those steps. I summarized the results and omitted credentials, raw state files and saved plans.
