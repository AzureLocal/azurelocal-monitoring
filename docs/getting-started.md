# Getting Started

> [!WARNING]
> **Under Active Development**
> This repository has no deployable automation yet. The one working guide is [Install the Azure Local workbook](install-azure-local-workbook.md).

## What you can do today

Install an Azure Local monitoring workbook, either the built-in Insights (portal or Azure Policy) or the community LENS workbook (portal import or the PowerShell script on that page). Both work standalone: nothing else in this repository is required.

## Prerequisites

| For | You need |
|---|---|
| Insights | An Azure Local system that is deployed, registered and Arc-connected, with the managed identity enabled; a Log Analytics workspace; the Azure Monitor Agent extension (Insights installs it). See [Monitor a single Azure Local system with Insights](https://learn.microsoft.com/azure/azure-local/manage/monitor-single-23h2) |
| LENS (Instances, System Health, Update Progress tabs) | Reader on the subscriptions that hold the clusters; rights to create a workbook in a resource group |
| LENS (Capacity and Performance tabs) | AMA on each Arc machine, a Log Analytics workspace and the LENS data collection rule |
| The install script | PowerShell 7, Azure CLI signed in with `az login`, and rights to create a resource group and deploy to it |

## Inputs and outputs

| Direction | What |
|---|---|
| In | Subscription ID, resource group, location (script parameters or `AZ_SUBSCRIPTION_ID`, `AZ_WORKBOOK_RG`, `AZ_LOCATION`); optionally a release tag of the LENS workbook |
| Out | An Azure Monitor workbook resource (`Microsoft.Insights/workbooks`) in the resource group |

## Next steps

Follow [Install the Azure Local workbook](install-azure-local-workbook.md). Planned work is in the [Roadmap](roadmap.md).
