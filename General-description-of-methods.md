## GraphQlWhere
#### Required parameters GraphQL
- Name `where`, Type `ListGraphType<WhereExpressionGraph>` [More about WhereExpressionGraph](https://github.com/Uka4me/GraphQl.EfCore.Translate/wiki/Arguments)

#### Overload
```C#
GraphQlWhere(IResolveFieldContext<object> context)
```

## GraphQlOrder
#### Required parameters GraphQL
- Name `orderBy`, Type `StringGraphType`

#### Overload
```C#
GraphQlOrder(IResolveFieldContext<object> context, string defaultOrder = "")
```
`defaultOrder` - indicates the field by which you want to sort by default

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
GraphQlSelect(IResolveFieldContext<object> context, IEnumerable<object> fields)
```
`fields` - allows you to pass a nested part of a GraphQL query (Used if the request root does not belong to the requested object (An example of pagination will be added))