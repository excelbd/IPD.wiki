**Now we will Configure WEB Section of our application**

* `cd IPD.Web`
* `nano Program.cs`

**Comment HTTPS Redirection**

* `//app.UseHttpsRedirection();`
* Save & Exit

**Create a Json File for Production**
* `touch appsettings.Production.json `
* `nano appsettings.Production.json `
* past the following code then save and exit
```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "BaseUrl": "http://ipd-api/api"
}
```

## Configure Properties 
* `cd Properties`
* `nano launchSettings.json`
* Change ssl port `"sslPort":0`
* Change environment `"ASPNETCORE_ENVIRONMENT": "Production"`
* Save and Exit

## Change Application BASE URL 
* `nano appsettings.json`
* Change BaseUrl `"BaseUrl": "http://ipd-api/api"`
* Save and Exit

## Create Docker file for WEB
Make sure to file name should be like this `Dockerfile`
* `touch Dockerfile`
* `nano Dockerfile`
* Past the following Coder from [here](https://github.com/excelbd/IPD/wiki/Dockerfile-For-WEB)
* Save & Exit

[Next](https://github.com/excelbd/IPD/wiki/Configure-Admin-Part)

