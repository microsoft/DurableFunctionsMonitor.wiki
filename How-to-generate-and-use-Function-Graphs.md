**DfMon** is equipped with [az-func-as-a-graph](https://github.com/scale-tone/az-func-as-a-graph) tool, which visualizes your Durable Functions (or any Azure Functions) in form of an interactive (clickable) graph like this one:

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

***

When running **DfMon** in [Injected mode](https://github.com/microsoft/DurableFunctionsMonitor/blob/main/durablefunctionsmonitor.dotnetbackend/NUGET_README.md) you can also deploy `dfm-func-map.json` file(s) along with your Function App (instead of putting them into Storage). 
1. Add a `my-dfm-templates` folder to your Functions project, adjacent to your `host.json` file. The folder's name could be anything.
2. Make sure this folder and its subfolders are copied to publishing output. This is typically done by adding the following to your `.CSPROJ` file:
```
  <ItemGroup>
    <Content Include="my-dfm-templates\**">
      <CopyToOutputDirectory>Always</CopyToOutputDirectory>
    </Content>
  </ItemGroup>
```
3. Place your `dfm-func-map.json` file(s) into `my-dfm-templates/function-maps` folder.
4. Set the `DfmSettings.CustomTemplatesFolderName` property to `my-dfm-templates` during [DfMon's endpoint initialization](https://github.com/microsoft/DurableFunctionsMonitor/blob/main/durablefunctionsmonitor.dotnetbackend/NUGET_README.md#how-to-use):
```
DfmEndpoint.Setup(new DfmSettings {CustomTemplatesFolderName = "my-dfm-templates"});
```
