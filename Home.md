Welcome to the GraphQl.EfCore.Translate wiki!

The package adds extensions to EntityFrameworkCore that allow you to transform a GraphQL query into an EntityFrameworkCore query. The project solves the problem of a large amount of data dumping :elephant:, filtering related data :vertical_traffic_light: and adding calculated fields :bomb:. 

The project is split into two libraries:
- `GraphQl.EfCore.Translate.DotNet` [![NuGet version](https://badge.fury.io/nu/GraphQl.EfCore.Translate.DotNet.svg)](https://badge.fury.io/nu/GraphQl.EfCore.Translate.DotNet)
- `GraphQl.EfCore.Translate.HotChocolate` [![NuGet version](https://badge.fury.io/nu/GraphQl.EfCore.Translate.HotChocolate.svg)](https://badge.fury.io/nu/GraphQl.EfCore.Translate.HotChocolate)

The library is designed to work with [GraphQL](https://github.com/graphql-dotnet/graphql-dotnet) and [HotChocolate](https://github.com/ChilliCream/hotchocolate) projects.