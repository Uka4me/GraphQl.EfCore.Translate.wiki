Install the package

```powershell
Install-Package GraphQl.EfCore.Translate.DotNet
```

Connect services in `Startup.cs` file

```C#
using GraphQl.EfCore.Translate.DotNet;
public void ConfigureServices(IServiceCollection services)
{
    ...
    services.AddEFCoreGraphQLDotNet();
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