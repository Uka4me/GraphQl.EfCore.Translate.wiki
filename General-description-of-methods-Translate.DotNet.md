## GraphQl
#### Required parameters GraphQL
- Name `where`, Type `ListGraphType<WhereExpressionGraph>`

#### Overload
```C#
GraphQl(IResolveFieldContext<object> context, string? path = null, string defaultOrder = "")
```
- `path` - allows you to pass a nested part of a GraphQL query (used if the root of the query does not belong to the requested object, such as when injecting PageInfo)
- `defaultOrder` - indicates the field by which you want to sort by default

## GraphQlWhere
#### Required parameters GraphQL
- Name `where`, Type `ListGraphType<WhereExpressionGraph>`

#### Overload
```C#
GraphQlWhere(IResolveFieldContext<object> context)
```

[More about WhereExpressionGraph and Example](https://github.com/Uka4me/GraphQl.EfCore.Translate/wiki/4.-Arguments#where)

## GraphQlOrder
#### Required parameters GraphQL
- Name `orderBy`, Type `StringGraphType`

#### Overload
```C#
GraphQlOrder(IResolveFieldContext<object> context, string defaultOrder = "")
```
- `defaultOrder` - indicates the field by which you want to sort by default

## GraphQlPagination
#### Required parameters GraphQL
- Name `take`, Type `IntGraphType`
- Name `skip`, Type `IntGraphType`

#### Overload
```C#
GraphQlPagination(IResolveFieldContext<object> context)
```

## GraphQlSelect
#### Required parameters GraphQL
- Not required

#### Overload
```C#
GraphQlSelect(IResolveFieldContext<object> context)
GraphQlSelect(IResolveFieldContext<object> context, string? path = null)
```
- `path` - allows you to pass a nested part of a GraphQL query (used if the root of the query does not belong to the requested object, such as when injecting PageInfo)