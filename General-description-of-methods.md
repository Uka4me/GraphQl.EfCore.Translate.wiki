## GraphQlWhere
#### Required parameters
- Name `where`, Type `ListGraphType<WhereExpressionGraph>`

#### Overload
```C#
GraphQlWhere(IResolveFieldContext<object> context)
```

## GraphQlOrder
#### Required parameters
- Name `orderBy`, Type `StringGraphType`

#### Overload
```C#
GraphQlOrder(IResolveFieldContext<object> context, string defaultOrder = "")
```
`defaultOrder` - indicates the field by which you want to sort by default

## GraphQlPagination
#### Required parameters
- Name `take`, Type `IntGraphType`
- Name `skip`, Type `IntGraphType`

#### Overload
```C#
GraphQlPagination(IResolveFieldContext<object> context)
```

## GraphQlSelect
#### Required parameters
- Not required

#### Overload
```C#
GraphQlSelect(IResolveFieldContext<object> context)
GraphQlSelect(IResolveFieldContext<object> context, IEnumerable<object> fields)
```
`fields` - allows you to pass a nested part of a GraphQL query (Used if the request root does not belong to the requested object (An example of pagination will be added))