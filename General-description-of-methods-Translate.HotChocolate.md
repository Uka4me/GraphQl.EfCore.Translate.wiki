## GraphQl
#### Required parameters GraphQL
- Name `where`, Type `ListType<WhereExpressionGraph>`

#### Overload
```C#
GraphQl(IResolverContext context, string? path = null, string defaultOrder = "")
```
- `path` - allows you to pass a nested part of a GraphQL query (used if the root of the query does not belong to the requested object, such as when injecting PageInfo)
- `defaultOrder` - indicates the field by which you want to sort by default

## GraphQlWhere
#### Required parameters GraphQL
- Name `where`, Type `ListType<WhereExpressionGraph>`

#### Overload
```C#
GraphQlWhere(IResolverContext context)
```

[More about WhereExpressionGraph and Example](https://github.com/Uka4me/GraphQl.EfCore.Translate/wiki/Arguments#where)

## GraphQlOrder
#### Required parameters GraphQL
- Name `orderBy`, Type `StringType`

#### Overload
```C#
GraphQlOrder(IResolverContext context, string defaultOrder = "")
```
- `defaultOrder` - indicates the field by which you want to sort by default

## GraphQlPagination
#### Required parameters GraphQL
- Name `take`, Type `IntType`
- Name `skip`, Type `IntType`

#### Overload
```C#
GraphQlPagination(IResolverContext context)
```

## GraphQlSelect
#### Required parameters GraphQL
- Not required

#### Overload
```C#
GraphQlSelect(IResolverContext context, string? path = null)
```
- `path` - allows you to pass a nested part of a GraphQL query (used if the root of the query does not belong to the requested object, such as when injecting PageInfo)