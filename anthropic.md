# Feature Proposal: Anthropic Terraform Provider Integration (`anthropics/anthropic`)

## 📌 Overview
Integrate the official **Anthropic Terraform Provider** (`anthropics/anthropic`) into **Zeus** to enable Infrastructure-as-Code (IaC) provisioning, auditing, and lifecycle management for **Claude Managed Agents**, **Cloud Sandboxes (Environments)**, **Encrypted Vaults**, and **Organization IAM** alongside existing multi-cloud resources (AWS & Alibaba Cloud).

---

## 🎯 Value Proposition
- **Agent Lifecycle as Code:** Version-control agent definitions (`system_prompt`, model selection, tools, and memory stores) in Git instead of manual console configuration.
- **Zero-Leak Secret Management:** Provision `anthropic_vault` resources with write-only secrets so external API tokens (GitHub, DBs, Cloud CLI) are securely injected into agent sandboxes without exposing plaintext in `terraform plan` or `.tfstate`.
- **Unified Multi-Cloud AI Orchestration:** Provision Claude agents and sandboxes in the same Terraform execution graph as AWS EC2/Bedrock and Alibaba Cloud ECS/ACK nodes.
- **Governance & Blast-Radius Safety:** Leverage Zeus's `PLAN` vs. `BUILD` modes and Telegram approval gates before modifying production agent prompts or destroying active environments.

---

## 🧩 Planned Integration Architecture

### 1. Progressive Disclosure Skill (`.zeus/skills/anthropic-agents/SKILL.md`)
Create a dedicated skill triggered by keywords like `"claude agent"`, `"anthropic terraform"`, `"managed agent"`, and `"sandbox vault"`:
- **In `PLAN` Mode:**
  - Generate modular HCL (`anthropic_beta_agent`, `anthropic_beta_environment`, `anthropic_vault`).
  - Audit `system_prompt` clarity, model cost-efficiency (e.g., Sonnet vs. Opus), and workspace IAM bindings.
- **In `BUILD` Mode:**
  - Execute `terraform plan` and `terraform apply` with minimal-token error diagnostics.
  - Trigger **Telegram Mobile Blast-Radius Approval** before destroying any `anthropic_beta_environment` or `anthropic_vault`.

### 2. Visual IaC (`Diagram-to-Terraform`) Support
- Extend the Draw.io XML parser and multimodal vision pipeline to recognize **Claude Agent** and **Sandbox/Vault** nodes.
- Automatically synthesize connections between cloud compute nodes (e.g., an Alibaba Cloud ECS instance running Hermes/Zeus) and Anthropic managed environments.

### 3. Unified Infrastructure Audit (`//export infra.md`)
- Parse `anthropic_*` resources from `terraform.tfstate`.
- Add an **AI Agents & Cloud Sandboxes** section to `infra.md` listing active agent IDs, assigned models, workspace boundaries, and linked environments.

### 4. Persistent Project Memory (`.zeus/memory.yaml`)
- Store deployed `agent_id` and `environment_id` outputs in `.zeus/memory.yaml` so Zeus or downstream SDK/CLI sessions can invoke them without manual lookups.

---

## 💻 Example Generated HCL Blueprint

```hcl
terraform {
  required_providers {
    anthropic = {
      source  = "anthropics/anthropic"
      version = "~> 0.1"
    }
  }
}

provider "anthropic" {
  organization_id = var.anthropic_org_id
}

resource "anthropic_beta_environment" "cloud_ops_sandbox" {
  name = "zeus-cloud-ops-sandbox"
}

resource "anthropic_beta_agent" "infra_auditor" {
  name           = "zeus-terraform-auditor"
  model          = "claude-sonnet-4-6"
  system_prompt  = "Audit multi-cloud Terraform plans for security, CIDR overlaps, and cost optimization."
  environment_id = anthropic_beta_environment.cloud_ops_sandbox.id
}

output "agent_id" {
  value = anthropic_beta_agent.infra_auditor.id
}
```

---

## 🗺️ Future Implementation Checklist
- [ ] Add `.zeus/skills/anthropic-agents/SKILL.md` with HCL templates and audit rules.
- [ ] Update `PLAN.md` roadmap to include Anthropic provider support under Visual IaC & Extensibility.
- [ ] Extend `//export infra.md` state parser to summarize `anthropic_beta_agent` and `anthropic_beta_environment` resources.
- [ ] Add destructive-action detection rules in the Blast-Radius engine for `anthropic_beta_environment` and `anthropic_vault`.
- [ ] Add preflight check for `ANTHROPIC_API_KEY` / Workload Identity credentials when `anthropic` provider blocks are detected.
