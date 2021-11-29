**DfMon** (in **Standalone** and **Injected** mode) uses AAD to authenticate users and supports both [server-directed and client-directed login flows](https://docs.microsoft.com/en-us/azure/app-service/overview-authentication-authorization#authentication-flow). 

**Server-directed** (cookie-based) flow is the easiest to configure, but relies on [Easy Auth](https://docs.microsoft.com/en-us/azure/app-service/overview-authentication-authorization) module and therefore only works in Azure. **Client-directed** (token-based) flow works everywhere, but is generally slower and more error-prone.

## Configuring DfMon for server-directed login flow

1. Go to **Azure Portal->Azure Active Directory->App Registrations** and press **New registration**:

   <img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/aad-new-app-registration.png" width="500px"/>

2. Give your app registration a name and put `https://<my-dfm-function-app-name>.azurewebsites.net/.auth/login/aad/callback` as the **Redirect URI**:

   <img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/aad-new-app-registration-2.png" width="700px"/>

3. Go to **Authentication** tab and make sure **ID tokens** are enabled:

   <img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/aad-new-app-registration-3.png" width="700px"/>

4. Deploy **DfMon** with 

   [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fmicrosoft%2FDurableFunctionsMonitor%2Fmain%2Fdurablefunctionsmonitor.dotnetbackend%2Farm-template.json)

   button and set **Aad App Client Id** setting to this newly created app registration's **Client Id**:

   <img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/deploy-template-to-azure.png" width="700px"/>

5. Restrict the list of allowed users by configuring either `DFM_ALLOWED_USER_NAMES` or `DFM_ALLOWED_APP_ROLES` config settings. See more details on these settings in [Config Settings Reference](Config-Settings-Reference).

***

## Configuring DfMon for client-directed login flow

1. Go to **Azure Portal->Azure Active Directory->App Registrations** and press **New registration**:

   <img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/aad-new-app-registration.png" width="500px"/>

2. Give your app registration a name and put `https://<my-dfm-endpoint-url>` as the **Redirect URI**:

   <img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/aad-new-app-registration-4.png" width="700px"/>

3. Go to **Authentication** tab and make sure **ID tokens** are enabled:

   <img src="https://raw.githubusercontent.com/microsoft/DurableFunctionsMonitor/main/readme/screenshots/aad-new-app-registration-3.png" width="700px"/>

4. Deploy **DfMon** with [whatever method you prefer](How-to-run-DfMon-in-Standalone-mode) and set the following config settings:

   * `WEBSITE_AUTH_CLIENT_ID` to the newly created app registration's **Client Id**;

   * `WEBSITE_AUTH_OPENID_ISSUER` to `https://login.microsoftonline.com/<my-azure-tenant-id>/v2.0`.


5. Restrict the list of allowed users by configuring either `DFM_ALLOWED_USER_NAMES` or `DFM_ALLOWED_APP_ROLES` config settings. See more details on these settings in [Config Settings Reference](Config-Settings-Reference).
