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
