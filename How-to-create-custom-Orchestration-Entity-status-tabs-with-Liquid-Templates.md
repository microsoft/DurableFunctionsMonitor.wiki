 1. Create a [Liquid](https://shopify.github.io/liquid/) template file and name it like `[My Custom Tab Name].[orchestration-or-entity-name].liquid` or just `[My Custom Tab Name].liquid` (this one will be applied to any kind of entity).
  2. In the same Storage Account (the account where your Durable Functions run in) create a Blob container called `durable-functions-monitor`.
  3. Put your template file into a `tab-templates` virtual folder in that container (the full path should look like `/durable-functions-monitor/tab-templates/[My Custom Tab Name].[orchestration-or-entity-name].liquid`).
  4. Restart Durable Functions Monitor.
  5. Observe the newly appeared `My Custom Tab Name` tab on the Orchestration/Entity Details page:
  
  <img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/custom-liquid-tab.png" width="390">
  
   Sample Liquid Template:
   ```
    <h2>These people were invited:</h2>
    <ul>
    {% for participant in Input.Participants %}
      <li><h3>{{participant}}<h3></li>
    {% endfor %}
    </ul>  
   ```
  
   You can have multiple templates for each Orchestration/Entity type, and also multiple 'common' (applied to any Orchestration/Entity) templates.
   Here is [a couple](https://gist.github.com/scale-tone/13956ec804a70f5f66200c6ec97db673) [of more](https://github.com/scale-tone/repka-durable-func/blob/master/Repka%20Status.the-saga-of-repka.liquid) sample templates.
   
   NOTE1: [this .Net object](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.webjobs.extensions.durabletask.durableorchestrationstatus?view=azure-dotnet) is passed to your templates as a parameter. Mind the property names and their casing.
   
   NOTE2: default [Content Security Policies](https://en.wikipedia.org/wiki/Content_Security_Policy) will prohibit any JavaScript in your template. But you can customize those policies, by putting your custom values into a `custom-meta-tag.htm` file and placing that file into the same `durable-functions-monitor` Blob container.