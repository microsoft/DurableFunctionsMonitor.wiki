**DfMon** is equipped with [az-func-as-a-graph](https://github.com/scale-tone/az-func-as-a-graph) tool, which can visualize your Durable Functions (or any Azure Functions) in form of an interactive (clickable) graph like this one:

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/function-graph.png" width="700px"/>

Clicking on a node leads you to the source code line where that Function is implemented. You can also start new orchestration instances directly from that graph:

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/start-new-instance-btn.png" width="300px"/>

***

When running **DfMon** as [VsCode Extension](https://marketplace.visualstudio.com/items?itemName=DurableFunctionsMonitor.durablefunctionsmonitor), the **Functions Graph** tab should appear automatically, once you have the relevant Functions project opened. Alternatively use the `Visualize Functions as a Graph` command:

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/visualize-functions-as-a-graph.png" width="400px"/>

When running in [standalone](https://github.com/microsoft/DurableFunctionsMonitor/wiki/How-to-run-DfMon-in-Standalone-mode)/[injected](https://github.com/microsoft/DurableFunctionsMonitor/blob/main/durablefunctionsmonitor.dotnetbackend/NUGET_README.md) mode you'll need to generate and upload an intermediate Functions Map JSON file. 
1. Generate it with [az-func-as-a-graph CLI](https://github.com/scale-tone/az-func-as-a-graph/blob/main/README.md#how-to-run-as-part-of-azure-devops-build-pipeline). Specify `dfm-func-map.<my-task-hub-name>.json` (will be applied to that particular Task Hub only) or just `dfm-func-map.json` (will be applied to all Task Hubs) as the output name.
2. Upload this generated JSON file to `function-maps` virtual folder inside `durable-functions-monitor` BLOB container in the underlying Storage Account (the one where your Task Hub resides). The full path should look like `/durable-functions-monitor/function-maps/dfm-func-map.<my-task-hub-name>.json`.
3. Restart **DfMon** instance.
4. Observe the newly appeared **Functions Graph** tab.

Alternatively you can generate this Functions Map JSON file with **DfMon** as [VsCode Extension](https://marketplace.visualstudio.com/items?itemName=DurableFunctionsMonitor.durablefunctionsmonitor). Use the `Visualize Functions as a Graph` command and press 'SAVE AS JSON' button:

<img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/generate-function-graph-json.png" width="500px"/>

Then upload the resulting file to `function-maps` Storage folder, as described above.