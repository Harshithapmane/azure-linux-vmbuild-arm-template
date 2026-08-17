# Azure Linux VM Build — ARM Template

A single, parameter-driven ARM template that deploys a fully governed Linux VM on Azure — networking, disks, monitoring, endpoint protection, and backup all wired together and toggled entirely through deployment parameters. No manual post-deployment configuration required.

![Platform](https://img.shields.io/badge/platform-Azure%20Resource%20Manager-0078D4?logo=microsoftazure&logoColor=white)
![Format](https://img.shields.io/badge/format-ARM%20JSON-informational)
![OS](https://img.shields.io/badge/OS-RHEL%20%7C%20Ubuntu%20%7C%20SUSE-lightgrey)

## Overview

| | |
|---|---|
| **Capability** | Standardized, governed Linux VM provisioning |
| **Platform** | Azure Resource Manager (ARM / JSON) |
| **Technology used** | ARM template functions, conditional resources, nested deployments |
| **Implemented by** | Cloud Analyst |
| **OS support** | RHEL 6.10–9.6, Ubuntu 18.04–24.04, SUSE Linux 12–15.x, or a custom Marketplace image |

## The Problem

Standing up a new Linux VM "properly" — with monitoring wired in, the right endpoint protection agent, backup configured against the correct vault and policy, and consistent governance tags — usually means a checklist of manual post-deployment steps that are easy to skip or get slightly wrong, especially across different teams and environments.

## The Solution

One ARM template, driven entirely by parameters, that deploys:

- **The VM itself** — OS image selected from a supported matrix (RHEL, Ubuntu, or SUSE, at multiple versions), configurable size, disk type, and data disk count/size.
- **Networking** — attaches to an existing VNet/subnet, with an optional Public IP (Standard SKU + Static allocation automatically applied when using Availability Zones, Basic + Dynamic otherwise).
- **Availability** — a single `Availability` parameter switches between no redundancy, an existing Availability Set, or an Availability Zone, with the correct resource shape applied automatically for whichever is chosen.
- **Monitoring** — installs the Azure Monitor Agent, using the modern Data Collection Rule association path on supported OS versions and falling back to a legacy workspace ID/key binding on older ones — decided automatically from the OS string.
- **Endpoint protection** — optionally installs CrowdStrike Falcon via a Custom Script Extension, with the uninstall password passed as a protected setting.
- **Backup** — optionally creates a Backup Protection Intent against an existing Recovery Services vault and policy, via a nested deployment.
- **Governance tags** — a full set of business and technical tags (managed/monitored/backup flags, patch schedule, ITSO/FSO/billing identifiers, operator, schedule, environment type) applied consistently to every VM this template creates.

## Why This Design Is Useful

- **One template, many OS families** — a single `osVersion` parameter selects the correct Marketplace image from a maintained map, instead of separate templates per distro.
- **Conditional logic does the thinking** — whether to use the modern or legacy monitoring path, whether to attach a Public IP, whether to use an Availability Set vs. Zone — all resolved automatically from a handful of parameters, so the person deploying doesn't need to know the underlying resource-shape differences.
- **Nothing is forgotten** — monitoring, backup, and endpoint protection are part of the same deployment as the VM itself, not a manual follow-up task.
- **Governance is baked in** — every VM gets the same tag schema every time, making fleet-wide reporting and compliance checks reliable.

## What Gets Deployed

```
Public IP (conditional)
        │
        ▼
Network Interface ──────────► attaches to existing VNet/subnet
        │
        ▼
Virtual Machine ──┬─► Azure Monitor Agent (modern DCR path OR legacy workspace path)
                   ├─► DCR Association (if monitored + DCR name supplied)
                   ├─► CrowdStrike Falcon extension (if selected)
                   └─► Backup Protection Intent (nested deployment, if enabled)
```

Full line-by-line breakdown of every parameter, variable, resource, and ARM function used: [`docs/arm-template-deep-dive.md`](docs/arm-template-deep-dive.md)

## Repository Contents

```
azure-linux-vmbuild/
├── templates/
│   └── azuredeploy_Linux.json      # The ARM template
└── docs/
    └── arm-template-deep-dive.md   # Full line-by-line explanation of the template
```

> **Note:** Organization-specific defaults (Key Vault names, resource group names, internal tools storage URL) have been replaced with generic placeholders. Swap in your own values before deploying — see the Parameters section below.

## Deploying

```bash
az deployment group create \
  --resource-group <your-resource-group> \
  --template-file templates/azuredeploy_Linux.json \
  --parameters vmName=<name> vmLocation=<region> vmSize=Standard_DS2_v2 \
               osVersion="ubuntu 22.04" \
               existingvNetResourceGroup=<rg> existingvNetName=<vnet> subnetName=<subnet> \
               adminUsername=<user> adminPassword=<password>
```

Or deploy interactively via the Azure Portal's "Deploy a custom template" flow, uploading `templates/azuredeploy_Linux.json` directly.

## Key Parameters

| Parameter | Default | Description |
|---|---|---|
| `osVersion` | `ubuntu 22.04` | Selects the Marketplace image; see the template for the full supported matrix |
| `vmSize` | — | Azure VM size SKU |
| `Availability` | `No Availability Required` | `No Availability Required` \| `AvailabilitySet` \| `AvailabilityZone` |
| `publicIPRequired` | — | `yes` \| `no` |
| `orgMonitored` | `true` | Enables AMA + DCR association (on supported OS) |
| `orgEPAgent` | — | `crowdstrike` \| `azureDefender` \| `false` |
| `orgBackup` | `true` | Creates a Backup Protection Intent against the configured vault/policy |
| `numberOfDataDisks` | `0` | Number of empty data disks to attach (max 64) |

Full parameter reference with types and constraints: [`docs/arm-template-deep-dive.md`](docs/arm-template-deep-dive.md#parameters-inputs)

## Known Gaps (documented, not yet fixed)

Captured directly from the template's own review notes:

- `osVersion` allows `custom` but there's no matching branch to actually consume `customImageURN` — selecting it currently fails deployment.
- The Public IP resource's `apiVersion` is resolved dynamically via `providers(...).apiVersions[0]`, which makes deployments non-deterministic across time; pinning to a fixed date is recommended.
- A few variables (`wad*` diagnostics strings, `fileUris`, `avExtensionName`) are defined but unused in the current Linux path.
- `KeyVaultName` / `KeyVaultRG` parameters exist but aren't yet wired into an actual Key Vault reference for secret sourcing.

Full list with suggested fixes: [`docs/arm-template-deep-dive.md`](docs/arm-template-deep-dive.md#gaps--improvements)

## Tech Stack

- **Azure Resource Manager (ARM) JSON templates**
- **Azure Monitor Agent** — modern DCR-association path and legacy workspace-key path, chosen automatically
- **Azure Recovery Services** — Backup Protection Intent via nested deployment
- **CrowdStrike Falcon** — Custom Script Extension-based install with protected settings

---
*One template, every governed Linux VM build — networking, monitoring, protection, and backup, deployed together every time.*
