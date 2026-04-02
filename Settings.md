* Client settings stored in WFBC.Client/wwwroot/appsettings.json.
* Server settings stored in WFBC.Server/appsettings.json.
* Settings can be overwritten in development with Secrets in Visual Studio.
   * Left click on project > Manage User Secrets
* Secrets should follow the same object structure as appsettings.json but needs only relevant key/value pairs.
* On Mac and/or VSCode, use terminal
* example: `dotnet user-secrets set "DatabaseSettings:DatabaseName" "wfbc"`
* example: `cd c:\dev\WFBC\wfbc.page\Server && dotnet user-secrets set "Zitadel:Authority" "https://wfbc-edq5hx.us1.zitadel.cloud"`