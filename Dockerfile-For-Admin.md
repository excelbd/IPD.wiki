```
#See https://aka.ms/containerfastmode to understand how Visual Studio uses this Dockerfile to build your images for faster debugging.

FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
WORKDIR /src
COPY ["CMIS.IPD.Admin/IPD.Admin.csproj", "CMIS.IPD.Admin/"]
COPY ["IPD.Domain/IPD.Domain.csproj", "IPD.Domain/"]
COPY ["IPD.Infrastructure.Sql/IPD.Infrastructure.Sql.csproj", "IPD.Infrastructure.Sql/"]
RUN dotnet restore "CMIS.IPD.Admin/IPD.Admin.csproj"
COPY . .
WORKDIR "/src/CMIS.IPD.Admin"
RUN dotnet build "IPD.Admin.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "IPD.Admin.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "IPD.Admin.dll"]
```