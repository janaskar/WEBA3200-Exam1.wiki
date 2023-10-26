Welcome to the WEBA3200-Exam1 wiki!

dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design --version 6.0.16
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 7.0.13
dotnet add package Microsoft.EntityFrameworkCore.Proxies --version 7.0.13
dotnet add package Microsoft.EntityFrameworkCore.Design --version 7.0.13
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 7.0.13
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 6.0.24
dotnet add package Microsoft.AspNetCore.Identity.UI --version 6.0.24
dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design --version 6.0.16
dotnet add package Serilog.Extensions.Logging.File --version 3.0.0

//ctrl + B
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitDb
dotnet ef migrations add CreateIdentitySchema
dotnet ef migrations add IdentityAdded
dotnet ef migrations add InitialCreate
dotnet ef database update

dotnet ef migrations add InitDb
dotnet ef migrations add InitialCreate
dotnet ef database update