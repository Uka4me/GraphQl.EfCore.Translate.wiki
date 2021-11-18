## WhereExpressionGraph

- `path` - This is a full path to a, possible nested, property.
>Use the separator `.` To specify the path to the related data. for objects and `[]` for collections. See an example below.
- `comparison` - Comparison operator:
  + `EQUAL` - the default value
  + `GREATER_THAN`
  + `GREATER_THAN_OR_EQUAL`
  + `LESS_THAN`
  + `LESS_THAN_OR_EQUAL`
  + `CONTAINS`
  + `STARTS_WITH`
  + `ENDS_WITH`
  + `IN`
  + `INDEX_OF`
- `negate` - Negation of expression. Accepts the values ​​`true` or `false`
- `value` - `string` or `string[]`
- `connector` - Boolean operator for groupedExpressions:
  + `AND` - the default value
  + `OR`
- `groupedExpressions` - Expression Grouping (List<WhereExpressionGraph>)

#### Example
```graphql
query {
  students(
    where: [
      { path: "enrollmentDate", comparison: LESS_THAN_OR_EQUAL, value: "2005-01-01" },
      {
        groupedExpressions: [
          {path: "enrollments[course.title]", comparison: EQUAL, value: "Chemistry", connector: "or"},
          {path: "enrollments[course.title]", comparison: EQUAL, value: "Literature"}
        ]
      },
      { path: "enrollments[course.title]", comparison: IN, value: ["Trigonometry", "Calculus"], negate: true }
    ]
  ) {
    iD
    lastName
    enrollmentDate
    enrollments(
      where: [
        {
          path: "grade", comparison: IN, value: ["A", "B"]
        }
      ]
    ) {
      grade
      course {
        title
      }
    }
  }
}
```