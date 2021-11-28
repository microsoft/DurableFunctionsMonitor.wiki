## Overview

**Durable Functions Monitor** aka **DfMon** is a user interface for [Azure Durable Functions](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview). It provides extensive observability, plus lets you debug and manage your orchestrations and entities. Both default and [alternative](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-storage-providers) storage providers are supported (support for [Netherite](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-storage-providers#netherite) is limited so far).

**DfMon** comes in several forms:
* [As a VsCode extension](https://marketplace.visualstudio.com/items?itemName=DurableFunctionsMonitor.durablefunctionsmonitor). Easiest to run and provides richest set of features. Also works in GitHub Codespaces.
* ["Standalone" mode](https://github.com/microsoft/DurableFunctionsMonitor/tree/main/durablefunctionsmonitor.dotnetbackend#durablefunctionsmonitordotnetbackend), aka run as a service either in Azure or outside Azure (Kubernetes clusters, local devboxes etc.).
* ["Injected" mode](https://github.com/microsoft/DurableFunctionsMonitor/blob/main/durablefunctionsmonitor.dotnetbackend/NUGET_README.md), aka installed [as a Nuget package](https://www.nuget.org/profiles/durablefunctionsmonitor) into **your** Azure Functions project (.Net only). 

## Features

Functionality provided in all modes is roughly the same:

## 1. List, filter and search for your orchestration/entity instances

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestrations2.png" height="400px"/>

## 2. Observe and manage individual orchestration/entity instances

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestration-details.png" height="500px"/>

## 3. Perform storage maintenance

### 3.1. Purge instances

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/purge-history-menu.png" height="300px"/>
<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/purge-history-dialog.png" height="300px"/>

### 3.2. Cleanup deleted durable entities

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/clean-entity-storage-menu.png" height="300px"/>
<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/clean-entity-storage-dialog.png" height="300px"/>

### 3.3. (Only in VsCode ext) Delete Task Hubs

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/delete-task-hub.png" height="400px"/>
