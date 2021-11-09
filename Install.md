Install the package

```powershell
Install-Package GraphQl.EfCore.Translate
```

Connect services in Startup.cs file

```C#
public void ConfigureServices(IServiceCollection services)
{
    ...
    services.AddGraphQLTranslate();
    ...
}
```