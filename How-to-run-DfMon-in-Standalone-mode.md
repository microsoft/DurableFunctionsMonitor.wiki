**Durable Functions Monitor** is itself an [Azure Function](https://docs.microsoft.com/en-us/azure/azure-functions/functions-overview), so you can run it in same ways as a typical Azure Function can be run.
Client-side HTML statics are self-hosted, so no need to host them anywhere separately.

NOTE: the below instructions are relevant to a Durable Function that uses default Storage Provider.

For monitoring [Durable Task SQL Provider](https://microsoft.github.io/durabletask-mssql/#/) use [DfMon for Durable Task SQL Provider](https://github.com/microsoft/DurableFunctionsMonitor/tree/main/custom-backends/mssql#durable-functions-monitor-for-mssql-storage-provider)

For monitoring [Netherite](https://microsoft.github.io/durabletask-netherite/#/) use [DfMon for Netherite](https://github.com/microsoft/DurableFunctionsMonitor/tree/main/custom-backends/netherite#durable-functions-monitor-for-netherite-storage-provider).

## 1. Deploy to Azure

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fmicrosoft%2FDurableFunctionsMonitor%2Fmain%2Fdurablefunctionsmonitor.dotnetbackend%2Farm-template.json) 

This button will deploy a new DfMon instance into your Azure Subscription from [this (latest) NuGet package](https://www.nuget.org/packages/DurableFunctionsMonitor.DotNetBackend/). You will need to have an AAD app created and specify its Client Id as one of the template parameters. 

See instructions on [how to configure authentication/authorization here](How-to-configure-authentication).

NOTE: the instance will be deployed to the selected Resource Group's location. The default **Region** parameter in Azure Portal's *Deploy from a custom template* wizard has no effect here. It only defines where the deployment metadata will be stored, so feel free to leave it to default.

## 2. Run [as a Docker container](https://hub.docker.com/r/scaletone/durablefunctionsmonitor)

* `docker pull scaletone/durablefunctionsmonitor:[put-latest-tag-here]`
* `docker run -p 7072:80 -e AzureWebJobsStorage="your-azure-storage-connection-string" -e DFM_NONCE="i_sure_know_what_i_am_doing" scaletone/durablefunctionsmonitor:[put-latest-tag-here]`

   WARNING: setting **DFM_NONCE** to `i_sure_know_what_i_am_doing` **turns authentication off**. Please, protect your endpoint as appropriate.
* Navigate to http://localhost:7072

   The home page will show you the list of existing Task Hubs to choose from. WARNING: by default, *all* Task Hubs in the underlying Storage account are accessible. To restrict the list of allowed Task Hubs specify an extra **DFM_HUB_NAME** environment variable with a comma-separated list of Task Hub names.

## 3. Deploy to your Kubernetes cluster

```
kubectl create secret generic dfm-secret \
  --from-literal=AzureWebJobsStorage='<your-azure-storage-connection-string>' \
  --from-literal=WEBSITE_AUTH_CLIENT_ID='<your-aad-app-client-id>' \
  --from-literal=WEBSITE_AUTH_OPENID_ISSUER='<your-token-issuer>' \
  --from-literal=DFM_ALLOWED_USER_NAMES='<your-email>'

kubectl apply -f https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/durablefunctionsmonitor.dotnetbackend/dfm-aks-deployment.yaml
```
   
   This will create a secret with all required config settings and then run [this Docker container](https://hub.docker.com/r/scaletone/durablefunctionsmonitor) with [this deployment yaml](https://github.com/microsoft/DurableFunctionsMonitor/blob/main/durablefunctionsmonitor.dotnetbackend/dfm-aks-deployment.yaml).
   
   WARNING: by default, *all* Task Hubs in the underlying Storage account are accessible. To restrict the list of allowed Task Hubs specify an extra **DFM_HUB_NAME** secret value with a comma-separated list of Task Hub names. 

   See instructions on [how to configure authN/authZ here](How-to-configure-authentication).

***

You can find the detailed list of supported configuration settings here: [Config Settings Reference](Config-Settings-Reference).