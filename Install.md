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

Set the converter in your schema to "DefaultNameConverter", for example

```C#
public GraphQLSchema(IServiceProvider services) : base(services)
{
  Query = services.GetRequiredService<MainQuery>();
  NameConverter = new DefaultNameConverter();
}
```