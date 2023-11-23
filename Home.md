nuget commands:
```
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 6.0.24
dotnet add package Microsoft.AspNetCore.Identity.UI --version 6.0.24
dotnet add package Microsoft.AspNetCore.JsonPatch --version 6.0.20
dotnet add package Microsoft.AspNetCore.Mvc.NewtonsoftJson --version 6.0.20
dotnet add package Microsoft.EntityFrameworkCore.Design --version 7.0.13
dotnet add package Microsoft.EntityFrameworkCore.Proxies --version 7.0.13
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 7.0.13
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 7.0.13
dotnet add package Microsoft.EntityFrameworkCore.Tools --version 6.0.23
dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design --version 6.0.16
dotnet add package Serilog.Extensions.Logging.File --version 3.0.0
```

dotnet commands:
```
dotnet tool install --global dotnet-ef

//ctrl + B
dotnet ef migrations add InitDb
dotnet ef database update
```