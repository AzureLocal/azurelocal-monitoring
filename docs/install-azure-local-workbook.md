# Install the Azure Local workbook

> [!NOTE]
> All values on this page (subscription, resource group, workspace, names) are examples. Replace them with your own.

Azure Local has two workbook families. Pick the one that matches what you want to see.

| Workbook | Source | Scope | Cost |
|---|---|---|---|
| **Azure Local Insights** (the Insights workbook, plus the feature workbooks **ReFS deduplication and compression** and **Dell hardware monitoring**) | Built in to Azure Monitor and the cluster resource. Microsoft supported. | One cluster or many clusters | Log Analytics ingestion for the data it reads |
| **Azure Local LENS** (Lifecycle, Events and Notification Status) | Community workbook on GitHub: `Azure/AzureLocal-LENS-Workbook`, file `AzureLocal-LENS-Workbook.json`. MIT licence, not supported by Microsoft. | Whole fleet, across subscriptions | Workbook and Azure Resource Graph views are free. Capacity and Performance views need Log Analytics data |

If the name you are trying to remember is "Lens", it is the LENS workbook. The Insights workbook is simply called Insights.

## Azure Local Insights (built in)

Prerequisites:

- Cluster deployed, registered and Arc-connected, with the managed identity enabled.
- Azure Monitor Agent (AMA) extension installed on the machines.
- A Log Analytics workspace.
- A data collection rule (DCR). Let Insights create it. The `AzureStackHCI-` prefixed DCR includes a special data stream Insights needs, so do not hand-build one.

The DCR collects two event channels (`microsoft-windows-health/operational`, `microsoft-windows-sddc-management/operational`) and five performance counters (available memory, network bytes total, processor time, RDMA inbound and outbound bytes). Data lands in the workspace `Event` and `Perf` tables. Allow up to an hour for data to appear.

Portal steps:

1. In the Azure portal open the Azure Local cluster resource.
2. Under **Capabilities** select **Insights**, then **Get Started**.
3. On **Insights configuration**, pick an existing DCR or accept the one Insights creates, then select **Set up**. You land on the **Extensions** page, where the agent install status shows; Azure Monitor Agent is installed on all nodes for you.
4. Open **Insights** again to view the workbook. For several clusters use **Azure Monitor > Insights hub > Azure Local**.
5. Optional feature workbooks: **Insights > Overview** tab, select a feature (for example ReFS deduplication and compression), then **Enable**. This adds counters and event channels to the DCR.

At scale, enable Insights with the Azure Local Azure Policy initiative instead of per cluster.

Cost: Insights is free, but the DCR data is billed per GB ingested and retained. Metrics (60+ platform metrics) are free.

## Azure Local LENS (community)

Prerequisites:

- Reader on the subscriptions that hold the clusters. This alone covers every tab except part of Capacity and Performance.
- Rights to create a workbook in a resource group (Workbook Contributor or Contributor).
- Only for the Capacity and Performance views: AMA on each Arc machine, a Log Analytics workspace, and the LENS DCR from the repo folder `example-dcr-template` (26 performance counters at 60 second sampling, plus event 3002 from SDDC-Management). Tables used: `Perf` and `Event`. If you already run Insights, review the overlap guidance first, because two DCRs sending the same counters to one workspace duplicate data and cost.

Portal steps:

1. Download `AzureLocal-LENS-Workbook.json` from the GitHub repo (prefer a release tag over `main`).
2. In the portal open **Monitor > Workbooks > New**.
3. Select the **Advanced Editor** (`</>`), then the **Gallery Template** tab. Clear it, paste the JSON, select **Apply**.
4. Select **Done Editing**, then **Save**. Name it (for example "Azure Local LENS Workbook"), and choose subscription, resource group and region.
5. Optional: set auto refresh to 30 or 60 minutes, and pin tiles to a dashboard.

The upstream project plans to publish LENS in the Azure Monitor gallery (Workbooks > New > Public Templates > Azure Local) in v1.2.0 or later. Until then, import the JSON.

## Automated install (LENS workbook)

The script below deploys the workbook as an ARM resource of type `Microsoft.Insights/workbooks`. It changes only the workbook. It does not deploy a DCR; for that use `deploy-lens-capacity-dcr.ps1` from the upstream repo.

```powershell
#Requires -Version 7.0
<#
.SYNOPSIS
Installs the Azure Local LENS workbook as a shared Azure Monitor workbook.
.EXAMPLE
./Install-AzureLocalWorkbook.ps1 -WhatIf
#>
[CmdletBinding(SupportsShouldProcess, ConfirmImpact = 'Medium')]
param(
    [string]$SubscriptionId = $env:AZ_SUBSCRIPTION_ID,
    [string]$ResourceGroup  = $env:AZ_WORKBOOK_RG,
    [string]$Location       = $env:AZ_LOCATION,
    [string]$DisplayName    = 'Azure Local LENS Workbook',
    # Pin to a release tag or commit for controlled deployments.
    [string]$SourceRef      = 'main',
    [string]$SourceUrl      = "https://raw.githubusercontent.com/Azure/AzureLocal-LENS-Workbook/$SourceRef/AzureLocal-LENS-Workbook.json"
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

foreach ($name in 'SubscriptionId', 'ResourceGroup', 'Location') {
    if ([string]::IsNullOrWhiteSpace((Get-Variable $name -ValueOnly))) {
        throw "Parameter or environment variable for '$name' is required."
    }
}
if (-not (Get-Command az -ErrorAction SilentlyContinue)) {
    throw 'Azure CLI not found. Install it and run az login.'
}

$work = Join-Path ([IO.Path]::GetTempPath()) ("lens-" + [guid]::NewGuid())
New-Item -ItemType Directory -Path $work | Out-Null
try {
    $workbookJson = Join-Path $work 'workbook.json'
    Invoke-WebRequest -Uri $SourceUrl -OutFile $workbookJson
    $serialized = Get-Content -LiteralPath $workbookJson -Raw
    $null = $serialized | ConvertFrom-Json   # fail early on bad JSON

    # Stable GUID from the display name so reruns update rather than duplicate.
    $md5 = [Security.Cryptography.MD5]::Create()
    $workbookId = [guid]::new($md5.ComputeHash([Text.Encoding]::UTF8.GetBytes("$SubscriptionId/$ResourceGroup/$DisplayName"))).ToString()

    $template = [ordered]@{
        '$schema'      = 'https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#'
        contentVersion = '1.0.0.0'
        parameters     = [ordered]@{
            workbookId          = @{ type = 'string' }
            workbookDisplayName = @{ type = 'string' }
            workbookSource      = @{ type = 'string'; defaultValue = 'Azure' }
            serializedData      = @{ type = 'string' }
        }
        resources      = @(
            [ordered]@{
                type       = 'Microsoft.Insights/workbooks'
                apiVersion = '2022-04-01'
                name       = "[parameters('workbookId')]"
                location   = "[resourceGroup().location]"
                kind       = 'shared'
                properties = [ordered]@{
                    displayName    = "[parameters('workbookDisplayName')]"
                    serializedData = "[parameters('serializedData')]"
                    version        = '1.0'
                    sourceId       = 'azure monitor'
                    category       = 'workbook'
                }
            }
        )
    }
    $templateFile = Join-Path $work 'template.json'
    $template | ConvertTo-Json -Depth 10 | Set-Content -LiteralPath $templateFile -Encoding utf8

    $paramFile = Join-Path $work 'parameters.json'
    [ordered]@{
        '$schema'      = 'https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#'
        contentVersion = '1.0.0.0'
        parameters     = [ordered]@{
            workbookId          = @{ value = $workbookId }
            workbookDisplayName = @{ value = $DisplayName }
            serializedData      = @{ value = $serialized }
        }
    } | ConvertTo-Json -Depth 10 | Set-Content -LiteralPath $paramFile -Encoding utf8

    $target = "workbook '$DisplayName' in resource group '$ResourceGroup'"
    if ($PSCmdlet.ShouldProcess($target, 'Deploy')) {
        az group create --subscription $SubscriptionId --name $ResourceGroup --location $Location --only-show-errors | Out-Null
        if ($LASTEXITCODE -ne 0) { throw 'Resource group create failed.' }
        az deployment group create --subscription $SubscriptionId --resource-group $ResourceGroup `
            --name "lens-workbook-$($workbookId.Substring(0, 8))" `
            --template-file $templateFile --parameters "@$paramFile" --only-show-errors
        if ($LASTEXITCODE -ne 0) { throw 'Workbook deployment failed.' }
    }
}
finally {
    Remove-Item -LiteralPath $work -Recurse -Force -ErrorAction SilentlyContinue
}
```

Run it:

```powershell
$env:AZ_SUBSCRIPTION_ID = '00000000-0000-0000-0000-000000000000'
$env:AZ_WORKBOOK_RG     = 'rg-monitoring-example'
$env:AZ_LOCATION        = 'eastus'
./Install-AzureLocalWorkbook.ps1 -WhatIf   # preview
./Install-AzureLocalWorkbook.ps1           # deploy
```

To install the built-in Insights workbook, enable Insights in the portal or by policy. There is no separate workbook file to deploy.

## Verify

1. **Monitor > Workbooks** (or the resource group) shows the new workbook. Open it. The Instances, System Health and Update Progress tabs populate straight away from Azure Resource Graph.
2. For Capacity and Performance, confirm data in the workspace:

```kusto
Perf | where TimeGenerated > ago(30m) | summarize count() by ObjectName
```

## References

- [Monitor a single Azure Local system with Insights](https://learn.microsoft.com/azure/azure-local/manage/monitor-single-23h2)
- [Monitor Azure Local features with Insights](https://learn.microsoft.com/azure/azure-local/manage/monitor-features)
- [Azure Local LENS Workbook repo](https://github.com/Azure/AzureLocal-LENS-Workbook)
- [Azure Monitor pricing](https://azure.microsoft.com/pricing/details/monitor/)

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Insights shows a blank Workbooks page | Insights was enabled less than an hour ago (wait up to one hour for the agent to gather data), or the DCR lacks the two event channels and five performance counters. Fix the DCR, or select **Update** on the Insights tile when it shows **Needs update** |
| Insights tile shows **Needs update** | The DCR was changed, a health event was removed, or one of the five counters was deleted from the workspace. Open the tile and select **Update** |
| LENS Capacity and Performance tabs are empty | Those tabs need AMA, a workspace and the LENS DCR. Run the verify query below; no `Perf` rows means the DCR is not associated with the machines |
| LENS Instances, System Health or Update Progress are empty | Those tabs read Azure Resource Graph. Check you have Reader on the subscriptions that hold the clusters |
| Two DCRs duplicate data and cost | Insights and LENS both collect performance counters. Review the overlap guidance in the LENS repo before running both |
| The script throws "Azure CLI not found" or a parameter error | Install Azure CLI and run `az login`; set the three environment variables or pass the parameters |
| Re-running the script created a second workbook | The workbook ID is derived from subscription, resource group and display name. Changing any of those makes a new workbook |

## What this repository contains today

This repository does not yet ship deployable code. `src/`, `scripts/` and `tests/` hold only `.gitkeep` placeholders. The only working content is this page (portal steps and a copy-paste PowerShell script for the community LENS workbook) and the example variable file `config/variables.example.yml` with its schema. See the [Roadmap](roadmap.md) for what is planned.
