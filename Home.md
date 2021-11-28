**Durable Functions Monitor** is a user interface for [Azure Durable Functions](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview). It provides extensive observability, plus lets you debug and manage your orchestrations and entities.

**Durable Functions Monitor** comes in several forms:
* As a VsCode extension. [Quick link to VsCode marketplace](https://marketplace.visualstudio.com/items?itemName=DurableFunctionsMonitor.durablefunctionsmonitor).
* "Standalone" mode, aka run as a service either in Azure or outside Azure (Kubernetes clusters, local devboxes etc.).
* "Injected" mode, aka installed [as a Nuget package](https://www.nuget.org/profiles/durablefunctionsmonitor) into **your** Azure Functions project (.Net only). 