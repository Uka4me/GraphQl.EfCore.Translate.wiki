Install the package

```powershell
Install-Package GraphQl.EfCore.Translate.HotChocolate
```

Connect services in `Startup.cs` file

```C#
using GraphQl.EfCore.Translate.HotChocolate;
public void ConfigureServices(IServiceCollection services)
{
    ...
    services.AddEFCoreGraphQLHotChocolate();
    /*
      Or
      services.AddSingleton<CaseStringGraph>();
      services.AddSingleton<WhereExpressionGraph>();
      services.AddSingleton<ComparisonGraph>();
      services.AddSingleton<ConnectorGraph>();
    */
    ...
}
```