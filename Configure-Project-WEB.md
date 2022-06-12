## Now we will Configure WEB Section of our application

* `cd IPD.Web`
* `nano Program.cs`

**`//Comment or Remove HTTPS Redirection Line We will do this later`**

`//app.UseHttpsRedirection();`
* Save & Exit

## Create a Json File for Production Setup
* `touch appsettings.Production.json `
* `nano appsettings.Production.json `
* past the following code then save and exit

`{`
  `"Logging": {`
    `"LogLevel": {`
      `"Default": "Information",`
      `"Microsoft.AspNetCore": "Warning"`
    `}`
  `}`
`}`

## Configure Properties 
* `cd Properties`
* `nano launchSettings.json`
* Change this line of code 

`"sslPort":0`

`"ASPNETCORE_ENVIRONMENT": "Production"`
* Save and Exit
* `cd ..`

## Change Application BASE URL 
* `nano appsettings.json`

`"BaseUrl": "http://ipd-api/api"`

* Save and Exit

## Create Docker file Make sure to file name should be like this `Dockerfile` 
* `touch Dockerfile`
* `nano Dockerfile`
* Past the following Coder from [here](https://github.com/excelbd/IPD/wiki/Dockerfile-For-WEB)
* Save & Exit

[Next](https://github.com/excelbd/IPD/wiki/Configure-Admin-Part)

