# Logic App

Azure Logic Apps is a **cloud platform where you can create and run automated workflows with little to no code**. By using the visual designer and selecting from prebuilt operations, you can quickly build a workflow that integrates and manages your apps, data, services, and systems.

The best options are **Consumption** (for small loads, ad-hoc taks, experiments, development) or **Standard** (for business critical loads, big throughput, network isolation requirement).

## Overview

![Logic App - Options](https://raw.githubusercontent.com/dominik-a-wojciechowski/Azure-Cloud/main/wiki/AzureServices/LogicApp/diagram-logicapp-001.png)

## Technical details

> **Warning**
> ISE will be retired on 31 August 2024 - [more details](https://azure.microsoft.com/en-us/updates/integration-services-environment-will-be-retired-on-31-august-2024-transition-to-logic-apps-standard/)

> **Note**
> Logic Apps on Kubernetes - Now in preview, Logic Apps can run on pre-provisioned Kubernetes clusters in Azure Kubernetes Service or on Arc-enabled clusters on-premises and in other clouds. This capability is free during preview - [more details](https://learn.microsoft.com/en-us/azure/app-service/overview-arc-integration)

| | Consumptions | Consumption + ISE <sup>[3]</sup> <br> *(classic)*| Standard <br> *(modern)* | Standard (ASEv3) | 
| --- | --- | --- | --- | --- |
| Overview | Best for entry-level. Pay only as much as your workflow runs. | For enterprise-level, serverless applications, with event-based scaling and networking isolation with dedicated Integated Service Environment (ISE)  | Best for enterprise-level, serverless applications, with event-based scaling and networking isolation | Best for enterprise-level, serverless applications, with event-based scaling and networking isolation with dedicated App Service Environment (ASE) |
| Benefits | - Easiest to get started <br>- Pay for what you use<br>- Fullly managed<br>| - Enterprise scale for large workloads <br> - 20+ ISE-specific connectors that connect directly to virtual networks <br> - Predictable pricing with included usage and customer-controlled scaling | - Run using the single-tenant Azure Logic Apps runtime. Deployment slots are currently not supported. <br> - More built-in connectors for higher throughput and lower costs at scale <br> - More control and fine-tuning capability around runtime and performance settings <br> - Integrated support for virtual networks and private endpoints. <br> - Create your own built-in connectors. | Same capabilities as single-tenant plus the following benefits: <br> - Fully isolate your logic apps. <br> - Create and run more logic apps than in single-tenant Azure Logic Apps. <br> - Pay only for the ASE App Service plan, no matter the number of logic apps that you create and run. <br> - Can enable autoscaling or manually scale with more virtual machine instances or a different App Service plan. <br> - Inherit the network setup from the selected ASEv3. For example, when deployed to an internal ASE, workflows can access the resources in a virtual network associated with the ASE and have internal access points. |
| **Hosting** |
| Details | Runs on public cloud resources, shared for multiple tenants. | Runs on dedicated resources as part of ISE, deployed to the dedicated RG and Vnet. |  Runs on dedicated resources, this is an extenstion for Azure Functions. AF loads LA and exectutes. | Runs on dedicated resources as part of ASEv3, deployed to the dedicated RG and Vnet.
| Mode | Multi-tenant <sup>[1]</sup> | Single-tenant <sup>[2]</sup> | Single-tenant <sup>[2]</sup> | Single-tenant <sup>[2]</sup>
| Performance | Default limits, with limited options to increase | Default limits, with limited options to increase | Increased limits on run duration, storage retention, throughput, etc. | Increased limits on run duration, storage retention, throughput, etc.
| Networking | - Shared IP adresses in the multi-tenant service. <br> - Shared network infrastructure |  - Dedicated static IP adress. <br> - VNet integrations |  - Dedicated static IP adress <br> - VNet integrations |  - Dedicated static IP adress. <br> - VNet integrations |
| Worklows per Logic App | One | One | Multiple | Multiple |
| Shares the same compute, storage, network and so on: | Logic Apps across Tenants | Logic Apps across ISE | Workflows in a single Logic App and tenant | Workflows in a single Logic App and tenant
| Data | For high availability, geo-redundant storage (GRS) is enabled. | The same region where ISE is deployed | The same region where logic app is deployed | The same region where logic app is deployed.
| SKUs | - Consumption | - Premium <br> - Developer (No SLA) | - Production <br>  - Developer (No SLA) | - Isolated (ASE)
| Availability |  99.9% or 99.99% with Availability Zones | 99.9% | 99.9% or 99.99% with Availability Zones | 99.9% or 99.99% with Availability Zones |
| Zone redundancy | | Enabled / Disabled | ? 

## Pricing

| | Consumptions | Consumption + ISE | Standard | Standard (ASEv3) | 
| --- | --- | --- | --- | --- |
| Model | Consumption (pay-per-execution) |ISE (Fixed) | Standard, based on a hosting plan with a selected pricing tier. | App Service Plan
| Pay for | - Operations (actions) <br> - Connectors (calls) <br> - Storage operations <br> - Integration account (if apply) | - Units (Number of ISE instances) | - Plan (vCPU + Memory) <br> - Connectors (calls) <br> - Storage operations <br> - Integration account (if apply)  | - ASEv3 <sup>[4]</sup> <br>- Connectors (calls) <br> - Storage operations <br> - Integration account (if apply)
| Price details | - [Action] $0.000025 per execution * First 4,000 actions free <br> - [Standard Connector] $0.000124 per call <br> - [Enterprise Connector] $0.001 per call <br> - [Data retention] $0.12 GB/month |PREMIUM  <br> - [Base unit] $6.64 per hour <br> - [Scale unit] $3.32 per hour <br><br> DEVELOPER <br> - [Base init] $1.03 per hour | - [ASEv3] $0.192/hour <br> - [Standard Connector] $0.000125 per call <br> - [Enterprise Connector] $0.001 per call | - [vCPU] $0.192/hour <br> - [Memory] $0.0137/hour <br> - [Standard Connector] $0.000125 per call <br> - [Enterprise Connector] $0.001 per call 

### Simulation

![Logic App - Options](https://raw.githubusercontent.com/dominik-a-wojciechowski/Azure-Cloud/main/wiki/AzureServices/LogicApp/diagram-logicapp-002.png)
**NOTE**: The presented calculations are only illustrative to show the difference between the options. For detailed calculation use Azure Calculator. 

## References

1. [Microsoft - Azure Logic Apps documentation](https://learn.microsoft.com/en-us/azure/logic-apps/)
1. [Microsoft - Choose between Logic Apps, WebJobs and Power Automate](https://learn.microsoft.com/en-us/azure/azure-functions/functions-compare-logic-apps-ms-flow-webjobs)
1. [Microsoft - Pricing](https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-pricing)

1. [YouTube - Azure Logic App - Hosting Options](https://www.youtube.com/watch?v=8jd8z6SVje0&ab_channel=JohnSavill%27sTechnicalTraining)

## Dictionary

 [1] - Multi-tenant hosting <br>
 [2] - Single-tenant - Dedicated Single-tenant infrastructure. Both Azure Logic Apps (Standard) and an ISE (Integration Service Environment) are dedicated instances of the Azure Logic Apps service that use dedicated resources and run separately from the global multi-tenant Azure Logic Apps service. <br>
 [3] - ISE - Integration Service Environment. Fully isolated and dedicated environment for connecting securely to cloud and on-premises applications at high scale. <br>
 [4] - ASEv3 - An App Service Environment is an Azure App Service feature that provides a fully isolated and dedicated environment for running App Service apps securely at high scale.