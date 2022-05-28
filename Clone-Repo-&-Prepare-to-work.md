## Clone Repository in your local machine
**Run the following command**
* `git clone https://github.com/developerSelim/IPD.git`
## Firstly we will Configure API Section of our application
* `cd IPD`
## Create a Service to Migrate Application Entity into Database
* `cd IPD.Api`
* `mkdir Services`
* `cd Services`
* `touch DatabaseManagementService.cs`
* `nano DatabaseManagementService.cs` 
* [Copy & Past Code From Here](https://github.com/excelbd/IPD/wiki/DatabaseManagementService.cs) and save

## Configure Database Environment Variable From Program.cs File

* `nano Program.cs`

### // Define Environment Variable for SQL Server Configuration

`var server = builder.Configuration["DB_SERVER"];`

`var port = builder.Configuration["DB_PORT"];`

`var user = builder.Configuration["DB_USER"];`

`var password = builder.Configuration["PASSWORD"];`

`var database = builder.Configuration["DATABASE_NAME"];`

`var ServerUrl = $"Server={server}, {port};Initial Catalog={database};User ID={user};Password={password}";`

**// Declare Database Connection String Like this**

`builder.Services.AddDbContext<DataContext>(x => x.UseSqlServer(ServerUrl));`

**//Call Dynamic Service To Migrate Database Considering the apps Entity**

`IPD.Api.Services.DatabaseManagementService.MigrationInitialisation(app);`

**//Comment or Remove HTTPS Redirection Line We will do this later**

`//app.UseHttpsRedirection();`

**Once you have done everything the file look like this [Program.cs](https://github.com/excelbd/IPD/wiki/Program.cs). Now Save and exit**



## Configure Properties 
* `cd Properties`
* `nano launchSettings.json`
* Change this line of code 

`"sslPort":0`

`"applicationUrl": "http://localhost:8032/"` 
* Save and Exit
* `cd ..`

## Create Docker file Make sure to file name should be like this `Dockerfile` 
* `touch Dockerfile`
* `nano Dockerfile`
* Past the following Coder from [here](https://github.com/excelbd/IPD/wiki/Dockerfile-For-API)
* Save & Exit

## Secondly we will Configure WEB Section of our application


* `cd IPD.Web`
* `nano Program.cs`

**`//Comment or Remove HTTPS Redirection Line We will do this later`**

`//app.UseHttpsRedirection();`
* Save & Exit



## Configure Properties 
* `cd Properties`
* `nano launchSettings.json`
* Change this line of code 

`"sslPort":0`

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


[Next](https://github.com/excelbd/IPD/wiki/Add-Compose-File-&-Run)