## Where

- path - This is a full path to a, possible nested, property.
- comparison - Comparison operator:
  + equal: (the default value)
  + greaterThan
  + greaterThanOrEqual
  + lessThan
  + lessThanOrEqual:
  + contains: Only works with string
  + startsWith: Only works with string
  + endsWith: Only works with string
  + in: Check if a member existing in a given collection of values
  + like: Performs a SQL Like by using EF.Functions.Like
- negate - Negation of expression. Accepts the values ​​`true` or `false`
- value - `string` or `string[]`
- connector - Boolean operator for groupedExpressions. Accepts the values ​​`and` or `or`
- groupedExpressions - Expression Grouping

#### Example
```graphql
query {
  students(
    where: [
      { path: "enrollmentDate", comparison: "lessThanOrEqual", value: "2005-01-01" },
      {
        groupedExpressions: [
          {path: "enrollments[course.title]", comparison: "equal", value: "Chemistry", connector: "or"},
          {path: "enrollments[course.title]", comparison: "equal", value: "Literature"}
        ]
      },
      { path: "enrollments[course.title]", comparison: "in", value: ["Trigonometry", "Calculus"], negate: true }
    ]
  ) {
    iD
    lastName
    enrollmentDate
    enrollments(
      where: [
        {
          Path: "grade", Comparison: "in", Value: ["A", "B"]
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