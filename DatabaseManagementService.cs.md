```
using IPD.Infrastructure.Sql;
using Microsoft.AspNetCore.Builder;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

namespace IPD.Api.Services
{
    public class DatabaseManagementService
    {

        // Getting the scope of our database context


        public static void MigrationInitialisation(IApplicationBuilder app)
        {
            using (var serviceScope = app.ApplicationServices.CreateScope())
            {

                // Takes all of our migrations files and apply them against the database in case they are not implemented

                serviceScope.ServiceProvider.GetService<DataContext>().Database.Migrate();
            }
        }
    }
}
```