**Configure Database Environment Variable From Program.cs File**

`nano Program.cs`

**Define Environment Variable**

```
var server = builder.Configuration["DB_SERVER"];

var port = builder.Configuration["DB_PORT"];

var user = builder.Configuration["DB_USER"];

var password = builder.Configuration["PASSWORD"];

var database = builder.Configuration["DATABASE_NAME"];

var ServerUrl = $"Server={server}, {port};Initial Catalog={database};User ID={user};Password={password}";
```
**Declare Database Connection**

* Comment previous database connection
* Now add database connection like this

```
builder.Services.AddDbContext<DataContext>(x => x.UseSqlServer(ServerUrl));
```

**Comment HTTPS Redirection**

```
//app.UseHttpsRedirection();
```

**Once you have applied  all changes then save and exit**

# Configure Properties

* `cd Properties`
* `nano launchSettings.json`
* Change ssl port `"sslPort":0`
* Change environment `"ASPNETCORE_ENVIRONMENT": "Production"`
* Save and Exit

**Create a Json File for Production**
* `touch appsettings.Production.json`
* `nano appsettings.Production.json`
* `past the following code then save and exit`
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

# Create Docker file for Admin

Make sure to file name should be like this `Dockerfile`

* `touch Dockerfile`
* `nano Dockerfile`
* Past the following Coder from [here](https://github.com/excelbd/IPD/wiki/Dockerfile-For-Admin)
* Save & Exit


[Next](https://github.com/excelbd/IPD/wiki/Create-Docker-Image)







