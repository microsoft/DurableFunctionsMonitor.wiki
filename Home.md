## Overview

**Durable Functions Monitor** aka **DfMon** is a user interface for [Azure Durable Functions](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview). It provides extensive observability, plus lets you debug and manage your orchestrations and entities. Both default and [alternative](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-storage-providers) storage providers are supported (support for [Netherite](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-storage-providers#netherite) is limited so far).

**DfMon** comes in several forms:
* [As a VsCode extension](https://marketplace.visualstudio.com/items?itemName=DurableFunctionsMonitor.durablefunctionsmonitor). Easiest to run and provides richest set of features. Also works in [GitHub Codespaces](https://github.com/features/codespaces).
* ["Standalone" mode](How-to-run-DfMon-in-Standalone-mode), aka run as a service either in Azure or outside Azure (Kubernetes clusters, local devboxes etc.).
* ["Injected" mode](https://github.com/microsoft/DurableFunctionsMonitor/blob/main/durablefunctionsmonitor.dotnetbackend/NUGET_README.md), aka installed [as a Nuget package](https://www.nuget.org/profiles/durablefunctionsmonitor) into **your** Azure Functions project (.Net only). **IMPORTANT**: in this mode DfMon's HTTP endpoint **will be exposed by your Functions instance**, so make sure it is [configured and protected properly](https://github.com/microsoft/DurableFunctionsMonitor/blob/main/durablefunctionsmonitor.dotnetbackend/NUGET_README.md#how-to-use).

***

## Features

Functionality provided in all modes is roughly the same.

## 1. List, filter and search for your orchestration/entity instances

### 1.1. Filter by date/time range, instance type/status and/or by column values

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestrations2.png" height="300px"/>

### 1.2. View results in form of a sortable list with infinite scrolling

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestrations-list.png" width="700px"/>

### 1.3. ... Or in form of a time histogram

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestrations-histogram.png" height="300px"/>

### 1.4. ... Or in form of a Gantt chart

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestrations-gantt.png" height="200px"/>

### 1.5. ... Or in form of an interactive (clickable) [Functions Graph](https://github.com/scale-tone/az-func-as-a-graph)

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestrations-graph.png" height="250px"/>

   Here is [how to generate and use these Function Graphs](How-to-generate-and-use-Function-Graphs).

### 1.6. Start new orchestration instances

<img width="300px" src="https://user-images.githubusercontent.com/5447190/131139060-eb06ef4d-2cc2-48ff-932c-c227f28f1f36.png"/>
<img width="300px" src="https://user-images.githubusercontent.com/5447190/130657962-c1c32575-c82c-4e29-ad88-3951eb821fe8.png"/>
<img width="500px" src="https://user-images.githubusercontent.com/5447190/130658737-e51e259d-e7ec-43a2-902b-79907936fb82.png"/>

### 1.7. Quickly navigate to an instance by its id

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/goto-instance.png" height="200px"/>


***

## 2. Observe and manage individual orchestration/entity instances

### 2.1. View instance details, list and filter its execution history

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestration-details2.png" width="800px"/>

### 2.2. ... Or view its sequence diagram

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestration-sequence.png" width="500px"/>

### 2.3. ... Or view its Gantt chart

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestration-gantt.png" width="700px"/>

### 2.4. ... Or view its interactive (clickable) [Functions Graph](https://github.com/scale-tone/az-func-as-a-graph)

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestration-graph.png" width="700px"/>

   Here is [how to generate and use these Function Graphs](How-to-generate-and-use-Function-Graphs).

### 2.5. ... Or visualize it with your custom [Liquid Templates](https://shopify.github.io/liquid/)

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/custom-liquid-tab.png" width="390px"/>

   Here is [how to create custom instance status tabs with Liquid Templates](How-to-create-custom-Orchestration%5CEntity-status-tabs-with-Liquid-Templates).

### 2.6. Restart, Purge, Rewind, Terminate, Raise Events, Set Custom Status

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/orchestration-raise-event2.png" width="700px"/>

***

## 3. Perform storage maintenance

### 3.1. Purge instances

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/purge-history-menu.png" height="250px"/>
<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/purge-history-dialog.png" height="250px"/>

### 3.2. Cleanup deleted durable entities

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/clean-entity-storage-menu.png" height="250px"/>
<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/clean-entity-storage-dialog.png" height="250px"/>

### 3.3. (Only in VsCode ext) Delete Task Hubs

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/delete-task-hub.png" height="400px"/>
