We are already completed all of server configuration to deploy our project into production server.
So, our server part is okay. Now, we will configure our project. 

## Let's get started

**Clone Repository**
* `git clone https://github.com/developerSelim/IPD.git`

**Firstly we will Configure API part of our application**

* `cd IPD`

**Create a Service to Migrate Entity**

* `cd IPD.Api`
* `mkdir Services`
* `cd Services`
* `touch DatabaseManagementService.cs`
* `nano DatabaseManagementService.cs` 
* [Copy & Past Code From Here](https://github.com/excelbd/IPD/wiki/DatabaseManagementService.cs) and save

**Configure Environment Variable From `Program.cs` File**

* `nano Program.cs`

**Define all of this Variable for SQL Server Configuration**
```
var server = builder.Configuration["DB_SERVER"];
var port = builder.Configuration["DB_PORT"];
var user = builder.Configuration["DB_USER"];
var password = builder.Configuration["PASSWORD"];
var database = builder.Configuration["DATABASE_NAME"];
var ServerUrl = $"Server={server}, {port};Initial Catalog={database};User ID={user};Password={password}";
```
**Declare Database Connection**

`builder.Services.AddDbContext<DataContext>(x => x.UseSqlServer(ServerUrl));`

**Call Dynamic Service To Migrate Database**

`IPD.Api.Services.DatabaseManagementService.MigrationInitialisation(app);`

**Comment HTTPS Redirection**

`//app.UseHttpsRedirection();`


Once you have done everything then `Program.cs` file look like this [Program.cs](https://github.com/excelbd/IPD/wiki/Program.cs). 

Now Save and exit

## Configure Properties 
* `cd Properties`
* `nano launchSettings.json`
* Change ssl port `"sslPort":0`
* Change environment `"ASPNETCORE_ENVIRONMENT": "Production"`
* Change applicationUrl `"applicationUrl": "http://ipd-api"`
* Save and Exit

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
  "AllowedHosts": "*"
}
```

## Create Docker file for API
**Make sure to file name should be like this `Dockerfile`**
* `touch Dockerfile`
* `nano Dockerfile`
* Past the following Coder from [here](https://github.com/excelbd/IPD/wiki/Dockerfile-For-API)
* Save & Exit

[Next](https://github.com/excelbd/IPD/wiki/Configure-Project-WEB)