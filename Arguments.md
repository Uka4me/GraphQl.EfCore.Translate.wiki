## WhereExpressionGraph

- `path` - This is a full path to a, possible nested, property.
>Use the separator `.` To specify the path to the related data. for objects and `[]` for collections. See an example below.
- `comparison` - Comparison operator:
  + `EQUAL` - the default value - Determines whether two objects have the same value
  + `GREATER_THAN` - Comparison "more"
  + `GREATER_THAN_OR_EQUAL` - Greater than or equal to comparison
  + `LESS_THAN` - Comparison "less"
  + `LESS_THAN_OR_EQUAL` - Less than or equal to comparison
  + `CONTAINS` - Whether the specified substring occurs in the string
  + `STARTS_WITH` - Determines if the beginning of a line matches the specified string
  + `ENDS_WITH` - Determines if the end of the line matches the specified string
  + `IN` - Determines if the object matches any of the specified in the array
  + `INDEX_OF`
- `case` - Case-sensitive for comparison. Used only with `comparison` type string: `IN`, `EQUAL`, `STARTS_WITH`, `ENDS_WITH`, `CONTAINS`, `INDEX_OF`
  + `ORIGINAL`
  + `IGNORE`
- `negate` - Negation of expression. Accepts the values ​​`true` or `false`
- `value` - `string` or `string[]`
- `connector` - Boolean operator for groupedExpressions:
  + `AND` - the default value
  + `OR`
- `groupedExpressions` - Expression Grouping (`List<WhereExpressionGraph>`)

### Applying `comparison` to data types:
- String
  + `EQUAL`
  + `IN`
  + `CONTAINS`
  + `STARTS_WITH`
  + `ENDS_WITH`
  + `INDEX_OF`
- Object
  + `EQUAL`
  + `IN`
  + `GREATER_THAN`
  + `GREATER_THAN_OR_EQUAL`
  + `LESS_THAN`
  + `LESS_THAN_OR_EQUAL`

### Example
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