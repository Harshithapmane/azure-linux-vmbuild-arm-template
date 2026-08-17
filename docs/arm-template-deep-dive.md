# Linux VM Build — ARM Template Deep Dive (Line-by-Line)

*A full walkthrough of `azuredeploy_Linux.json`: every section, property, expression, and function, why it's there, and how Azure interprets it at deployment time.*

## How to Read ARM Templates (Quick Legend)

- JSON keys (left of `:`) are property names Azure's ARM engine expects.
- JSON values (right of `:`) can be literals (`"string"`, `true`, `123`) or ARM expressions wrapped in `[...]` that are evaluated at deployment time.
- ARM expressions call functions like `parameters()`, `variables()`, `resourceId()`, `concat()`, etc.
- `null` values are produced with `json('null')` when a property needs to be omitted dynamically.
- Conditions use `condition` at the resource level (deploy or skip a resource), and functions like `if()`, `and()`, `or()`, `equals()` inside expressions.
- JSON is case-sensitive, but ARM's schema matcher is tolerant in many places. Prefer canonical casing like `dependsOn`.

## Top-Level Header

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": { ... },
  "variables": { ... },
  "resources": [ ... ],
  "outputs": { ... }
}
```

- **`$schema`** — points to the JSON schema defining valid template structure; helps tooling and the ARM engine validate fields.
- **`contentVersion`** — an author-controlled version string; not used by Azure to select features, useful for your own change tracking.
- **`parameters`** — inputs supplied at deploy time (or via defaults); affect image selection, sizing, tags, etc.
- **`variables`** — derived values computed from parameters or environment (subscription, resource group); keeps expressions DRY and readable.
- **`resources`** — the declarative desired state (Public IP, NIC, VM, extensions, nested deployments).
- **`outputs`** — values ARM returns after deployment (for pipeline chaining or debugging).

## Parameters (Inputs)

Each parameter block can have: `type` (string, securestring, int, bool), optional constraints (`minLength`, `maxLength`, `allowedValues`), an optional `defaultValue`, and optional `metadata.description` for human context.

### Identity & Access

- **`adminUsername`** (string, default `azureadmin`) — Linux admin user created on the VM.
- **`adminPassword`** (securestring, min 12, max 72) — stored securely in ARM state, not echoed. Enables password SSH logins because the template sets `disablePasswordAuthentication: false` later.

> **Best practice:** prefer SSH keys for Linux. Passwords can still be allowed if policy requires it.

### OS Selection

- **`osVersion`** (string, default `ubuntu 22.04`, with `allowedValues`) — a selector used to index the `variables.images` map. The chosen key must exist there.
- **Gap:** `allowedValues` includes `custom`, but there's no corresponding key in `variables.images`, and `customImageURN` isn't referenced in `imageReference`. Selecting `custom` will fail deployment unless the template is extended (see [Gaps & Improvements](#gaps--improvements)).
- **`customImageURN`** (string) — intended for a Marketplace URN (`Publisher:Offer:Sku:Version`) when `osVersion = custom`. Currently unused.

### Key Vault (present but unused in this template)

- **`KeyVaultName`**, **`KeyVaultRG`** — likely intended to source secrets (passwords/keys) via `reference()`/`list*()`; not consumed elsewhere in the current template.

### Governance & Tags

- **`orgManaged`** (bool, default `true`) — drives a tag on the VM.
- **`orgMonitored`** (bool, default `true`) — if true, and the OS supports AMA and a DCR name is provided, a Data Collection Rule Association is created.
- **`orgBackup`** (bool, default `true`) — if true, deploys a Backup Protection Intent against a Recovery Services Vault.
- **`orgPatchSchedule`** (string) — stored as a tag (stringified JSON). Default: `{ "Required": "False" }`. For a real patch policy, pass a full object string as documented.

### VM Basics

- **`vmName`** (string, max 15) — used across NIC, disks, tags, and child resource names.
- **`vmSize`** (string) — Azure size SKU (e.g., `Standard_DS2_v2`).
- **`vmLocation`** (string) — region (e.g., `westeurope`); must match the VNet's region when attaching NICs.
- **`timeZone`** (string, default `UTC`) — not consumed by the Linux OS in this template; typically used for Windows builds or extensions.

### Azure Monitor (Log Analytics / AMA)

- **`dataCollectionRulesName`** — if given and supported, the VM is associated with this DCR.
- **`dataCollectionRuleResourceGroup`** (string, default `<your-maint-rg>`) — resource group containing the DCR.
- **`workspaceId`**, **`workspaceKey`** — only used in the legacy AMA path (the template labels it "Legacy").

### Disks

- **`OSDiskType`** (`Standard_LRS` | `StandardSSD_LRS` | `Premium_LRS`, default `StandardSSD_LRS`)
- **`numberOfDataDisks`** (int, default `0`, max `64`)
- **`dataDiskType`** — same enum as OS disk
- **`dataDiskSize`** (int, default `128`) — size in GB per created data disk
- **`dataDiskHostCaching`** (`None` | `ReadOnly` | `ReadWrite`, default `None`)

### Boot Diagnostics Storage (existing)

- **`existingBootDiagStorageResourceGroup`**, **`existingBootDiagStorageName`** — used to resolve a Blob endpoint for serial console/boot logs.

### Networking (existing)

- **`existingvNetResourceGroup`**, **`existingvNetName`**, **`subnetName`** — the VNet and subnet the NIC attaches to.
- **`publicIPRequired`** (`yes` | `no`) — drives whether a Public IP resource is deployed and attached to the NIC.

### Availability

- **`Availability`** (`No Availability Required` | `AvailabilitySet` | `AvailabilityZone`, default `No Availability Required`)
- **`existingAvailabilitySetName`** (string) — used only if `AvailabilitySet` is selected.
- **`zone`** (int, default `1`, allowed `1`/`2`/`3`) — used when `Availability` is `AvailabilityZone`.

### Security Agent Selection

- **`orgEPAgent`** (`crowdstrike` | `azureDefender` | `false`) — if `crowdstrike`, deploys a Custom Script Extension to install Falcon.
- **`csCID`** (string) — the CrowdStrike Customer ID.
- **`csUninstallPW`** (securestring) — Falcon uninstall protection password, passed as a protected setting.

### Backup (existing vault & policy)

- **`existingRecoveryServicesVaultRG`** (default `<your-backup-rg>`)
- **`existingRecoveryServicesVault`** (default `<your-backup-vault>`)
- **`existingBackupPolicy`** (default `DefaultPolicy`)
- **`backuplevel`** — stored as a tag separately from the actual policy parameter.

### Business Metadata

`itso`, `fso`, `billingidentifier`, `environmenttype`, `operator`, `schedule` (default `24/7`), `updatelevel` (`prod`|`nonprod`|`sunday1`) — all mapped to VM tags for governance and search.

## Variables (Derived Values)

```json
"availabilityZone": "[array(parameters('zone'))]"
```
Wraps the numeric zone into a single-element array, since the `zones` property expects an array (`[1]`).

```json
"availabilitySet": {
  "id": "[concat('/subscriptions/',subscription().subscriptionId,'/resourceGroups/',toLower(resourceGroup().name),'/providers/Microsoft.Compute/availabilitySets/', parameters('existingAvailabilitySetName'))]"
}
```
Prebuilds the resource ID object for the Availability Set. Uses `subscription().subscriptionId` and `resourceGroup().name` (lower-cased) to ensure the exact path.

Diagnostics variables (`wadperfcounters`, `wadcfgxstart`, `wadmetricsresourceid`, `wadcfgxend`) compose an old Windows Diagnostics XML string — present but unused on this Linux path.

```json
"storageAccountId": "[resourceId(parameters('existingBootDiagStorageResourceGroup'), 'Microsoft.Storage/storageAccounts', parameters('existingBootDiagStorageName'))]"
```
Full resource ID of the boot diagnostics storage account.

```json
"images": { /* map of OS name -> Marketplace image fields */ }
```
Keyed by the `osVersion` parameter; each entry provides `publisher`, `offer`, `sku`, `version` for `imageReference`.

```json
"OSDiskName": "[concat(parameters('vmName'), '-osDisk')]",
"DataDiskName": "[concat(parameters('vmName'), '-dataDisk')]",
"nicName": "[concat(parameters('vmName'),'-Nic')]"
```
Standardized naming for created resources.

```json
"vnetID": "[resourceId(parameters('existingvNetResourceGroup'), 'Microsoft.Network/virtualNetworks', parameters('existingvNetName'))]",
"subnetRef": "[concat(variables('vnetID'),'/subnets/', parameters('subnetName'))]"
```
Forms the subnet ID used by the NIC.

```json
"vmPublicIP": "[concat(parameters('vmName'),'-publicIP')]",
"publicIPAddress": { "id": "[concat('/subscriptions/',subscription().subscriptionId,'/resourceGroups/',toLower(resourceGroup().name),'/providers/Microsoft.Network/publicIPAddresses/',variables('vmPublicIP'))]" }
```
Prepares both the name and resource ID for the VM's Public IP (if required).

```json
"backupFabric": "Azure",
"v2Vm": "vm;iaasvmcontainerv2;"
```
Constants used to compose the Backup Protection Intent name for the vault.

```json
"isAmaSupported": "[or(contains(parameters('osVersion'),'20.04'), contains(parameters('osVersion'),'22.04'), contains(parameters('osVersion'),'RHEL 8'), contains(parameters('osVersion'),'RHEL 9'), contains(parameters('osVersion'),'SUSE Linux 15'))]"
```
Returns `true` for modern OS choices where the Azure Monitor Agent (AMA) is supported.

## Resources — What Gets Created

### 1) Public IP (conditional)

```json
{
  "condition": "[equals(parameters('publicIPRequired'),'yes')]",
  "apiVersion": "[providers('Microsoft.Network','publicIPAddresses').apiVersions[0]]",
  "type": "Microsoft.Network/publicIPAddresses",
  "name": "[variables('vmPublicIP')]",
  "location": "[parameters('vmLocation')]",
  "sku": { "name": "[if(equals(parameters('Availability'),'AvailabilityZone'), 'Standard', 'Basic')]" },
  "zones": "[if(equals(parameters('Availability'),'AvailabilityZone'), variables('availabilityZone'), json('null'))]",
  "properties": {
    "publicIPAllocationMethod": "[if(equals(parameters('Availability'),'AvailabilityZone'), 'Static', 'Dynamic')]"
  }
}
```

- `condition` — deploy only when the user selected a Public IP.
- `apiVersion` uses `providers(...).apiVersions[0]` — the latest known API version at deployment time.
  > **Caution:** this makes deployments non-deterministic across time. Pin to a known `YYYY-MM-DD` for reproducibility.
- `sku.name` — zonal deployments require the Standard SKU; Basic doesn't support zones.
- `zones` — requires an array when used (the `availabilityZone` variable is `[ zoneNumber ]`).
- `publicIPAllocationMethod` — Static for zonal PIPs, otherwise Dynamic (IP assigned at first start).

### 2) Network Interface (NIC)

```json
{
  "type": "Microsoft.Network/networkInterfaces",
  "name": "[variables('nicName')]",
  "location": "[parameters('vmLocation')]",
  "dependsOn": [ "[resourceId('Microsoft.Network/publicIPAddresses', variables('vmPublicIP'))]" ],
  "properties": {
    "ipConfigurations": [{
      "name": "Prod",
      "properties": {
        "privateIPAllocationMethod": "Dynamic",
        "subnet": { "id": "[concat(variables('vnetID'), '/subnets/', parameters('subnetName'))]" },
        "publicIPAddress": "[if(equals(parameters('publicIPRequired'),'yes'), variables('publicIPAddress'), json('null'))]"
      }
    }]
  }
}
```

- `dependsOn` ensures the PIP exists before the NIC attempts to attach it (only meaningful when `publicIPRequired = 'yes'`).
- `ipConfigurations[0].name` is an arbitrary label (`"Prod"`).
- `privateIPAllocationMethod: Dynamic` picks an address from the subnet pool.
- `publicIPAddress` injects the PIP ID object when required, otherwise `null` (property omitted).

### 3) Virtual Machine (core compute)

Key highlights:

- **Availability:** exactly one of `zones` or `availabilitySet` (or neither) is applied, based on the `Availability` parameter.
- **OS login:** `disablePasswordAuthentication: false` enables password SSH logins using `adminPassword`.
- **Image selection:** pulls values from `variables.images` based on `osVersion`. Choosing a key not present (e.g. `custom`) fails deployment.
- **Data disks:** uses a `copy` loop — `copyIndex('dataDisks')` yields `0..count-1` for LUN and name suffix.
- **Boot diagnostics:** resolves the Blob endpoint via `reference()` and selects `primaryEndpoints['blob']` of the storage account.

**Tags on the VM** — governance metadata: `orgManaged`, `orgMonitored`, `orgEPAgent`, etc. The `orgBackup` tag, when backup is enabled, is a stringified JSON including `Required`, `RecoveryVault`, `BackupPolicy`; otherwise only `Required`.

### 3a) Data Collection Rule Association (conditional child)

```json
{
  "condition": "[and(variables('isAmaSupported'),equals(parameters('orgMonitored'), bool('true')),not(empty(parameters('dataCollectionRulesName'))))]",
  "type": "Microsoft.Compute/virtualMachines/providers/dataCollectionRuleAssociations",
  "apiVersion": "2021-04-01",
  "name": "[concat(parameters('vmName'), '/Microsoft.Insights/', 'dcrAssoc')]",
  "dependsOn": [
    "[resourceId('Microsoft.Compute/virtualMachines', parameters('vmName'))]",
    "[concat('Microsoft.Compute/virtualMachines/', parameters('vmName'), '/extensions/AzureMonitorLinuxAgent')]"
  ],
  "properties": {
    "description": "Association of data collection rule. Deleting this association will break the data collection for this virtual machine.",
    "dataCollectionRuleId": "[resourceId(parameters('dataCollectionRuleResourceGroup'), 'Microsoft.Insights/dataCollectionRules', parameters('dataCollectionRulesName'))]"
  }
}
```

Deployed only when the OS supports AMA, monitoring is requested, and a DCR name is supplied. `dependsOn` ensures the VM and the AMA extension exist first.

### 3b) Azure Monitor Linux Agent (AMA)

**Modern path (supported OS)** installs AMA with no workspace binding in `settings` — the DCR association wires up data flow.

**Legacy path (unsupported OS or explicit fallback)** binds explicitly to a Log Analytics workspace using ID/key when the DCR/AMA flow isn't used.

### 3c) CrowdStrike Falcon (conditional)

Deployed via Custom Script Extension when `orgEPAgent = 'crowdstrike'`. Runs a Linux installer fetched via `curl`. Protected settings shield the uninstall password — the command concatenates `-cid` and `-pw` arguments. Note: `settings.fileUris` references a PowerShell script (Windows) that isn't actually executed here — the Linux path uses `commandToExecute` instead; that array can be left or replaced with Linux-appropriate assets.

### 3d) Backup Protection Intent (nested deployment; conditional)

Creates a Protection Intent for the VM in the existing vault and applies the chosen backup policy, when `orgBackup = true`. The name construction follows a known ARM pattern for IaaS v2 VMs: `vault / fabric / container;resourceGroup;vmName`.

## Outputs

```json
"OsVersion": { "type": "string", "value": "[parameters('osVersion')]" },
"offer":     { "type": "string", "value": "[variables('images')[parameters('osVersion')].offer]" },
"publisher": { "type": "string", "value": "[variables('images')[parameters('osVersion')].publisher]" },
"sku":       { "type": "string", "value": "[variables('images')[parameters('osVersion')].sku]" },
"version":   { "type": "string", "value": "[variables('images')[parameters('osVersion')].version]" }
```

Echoes the chosen Marketplace image identity for verification/troubleshooting.

## ARM Functions Used

| Function | Purpose |
|---|---|
| `parameters('name')` | Fetches a parameter's value |
| `variables('name')` | Fetches a variable's value |
| `concat(a, b, ...)` | String concatenation |
| `resourceId([rg], type, name, ...)` | Produces a fully qualified Azure Resource ID |
| `subscription()` | Object with `subscriptionId` |
| `resourceGroup()` | Object with `name`, `location` (the deployment RG) |
| `providers('Namespace','Type').apiVersions[0]` | Lists provider API versions; index 0 is typically latest |
| `reference(resourceId(...), 'YYYY-MM-DD')` | Fetches runtime properties of an existing resource |
| `array(x)` | Wraps a scalar into an array (used for zones) |
| `if(condition, whenTrue, whenFalse)` | In-expression conditional |
| `equals(a, b)` / `and(...)` / `or(...)` / `not(x)` | Boolean logic |
| `contains(haystack, needle)` | Substring check, used to infer AMA support from the OS string |
| `empty(x)` | True when input is empty string/array/object |
| `json('null')` | Produces a JSON null |
| `copyIndex('name')` | Loop index within a `copy` block |
| `toLower(x)` | Lowercase a string |

## End-to-End Flow

1. **Input binding** — ARM ingests parameters (user input or defaults).
2. **Variable resolution** — ARM computes variable expressions from parameters/environment.
3. **Conditional resources** — based on inputs, ARM decides which resources to create: Public IP (if requested), VM with NIC/disks/boot diagnostics, AMA extension (modern or legacy path), DCR association (if monitored + DCR name given), CrowdStrike extension (if selected), Backup intent (if `orgBackup = true`).
4. **Dependency graph** — `dependsOn` ensures order: PIP → NIC → VM → extensions/associations → backup intent.
5. **Outputs** — ARM returns the chosen image identity fields.

## Gaps & Improvements

- **Custom images support** — either remove `custom` from `osVersion.allowedValues`, or implement branching so that when `osVersion = 'custom'`, `customImageURN` is parsed and fed into `imageReference`.
- **Pin API versions** — replace the dynamic `providers(...).apiVersions[0]` with a stable date (e.g. `2023-09-01`) to avoid future drift.
- **Clean unused variables** — remove `wad*`, `fileUris`, `avExtensionName` if not used.
- **Key Vault integration** — if secrets are meant to be sourced from Key Vault, add an actual reference (e.g. via `list*()` or Key Vault parameter references) rather than leaving `KeyVaultName`/`KeyVaultRG` unconsumed.
- **Validate parameter lists** — deduplicate `subnetName` allowed values and ensure they reflect the current environment.
- **Security** — prefer SSH keys; set `linuxConfiguration.ssh` and `disablePasswordAuthentication: true` when policy allows.
- **Tags** — consider storing complex tag objects as proper per-field tags rather than a JSON string, if your tooling prefers that.

## Cheatsheet — What Each Major Parameter Toggles

| Parameter(s) | Controls |
|---|---|
| `osVersion` | Picks `variables.images[osVersion]` → `imageReference` |
| `vmSize` | `hardwareProfile.vmSize` |
| `OSDiskType`, `numberOfDataDisks`, `dataDiskType`, `dataDiskSize`, `dataDiskHostCaching` | Disk configuration |
| `existingvNet*`, `subnetName`, `publicIPRequired` | Networking |
| `Availability` + (`existingAvailabilitySetName` or `zone`) | Availability configuration |
| `orgMonitored` + `dataCollectionRulesName` (+ OS support) | AMA + DCR association |
| `orgEPAgent = 'crowdstrike'` (+ `csCID`, `csUninstallPW`) | Custom Script installs Falcon |
| `orgBackup=true` + `existingRecoveryServicesVault*` + `existingBackupPolicy` | Backup Protection Intent |
| Many others | Flow directly to VM tags for governance/compliance search |

## Example — Enabling Public IP, AMA + DCR, Backup, and Falcon

```
publicIPRequired: yes
orgMonitored: true
dataCollectionRulesName: <your-dcr>
orgBackup: true
existingRecoveryServicesVault: <vault>
existingBackupPolicy: gold
orgEPAgent: crowdstrike
csCID: <cid>
csUninstallPW: <secure>
```

**Result:** PIP + NIC + VM → AMA installed → DCR associated → Falcon installed → Backup intent created.

## Glossary

| Term | Meaning |
|---|---|
| ARM template | JSON file that declares Azure resources |
| DCR | Data Collection Rule (routes logs/metrics from AMA) |
| AMA | Azure Monitor Agent (successor to the Log Analytics agent) |
| Protection Intent | Object that attaches a resource to a Vault + Policy |
| SKU | Stock keeping unit (a specific product flavor, e.g. `StandardSSD_LRS`) |
| URN | `Publisher:Offer:Sku:Version` — uniquely identifies a Marketplace image |

---
*Linux VM Build | ARM Template Deep Dive*
