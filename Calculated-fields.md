To add calculated fields, use the following method:

```C#
using GraphQl.EfCore.Translate;

EfCoreExtensions.AddCalculatedField<TSource, TValue>(Expression<Func<TSource, TValue>> selector, Expression<Func<TSource, TValue>> func);
```

- `TSource` - The type of model to which the calculated field is added
- `TValue` - Property type in model
- `selector` - Specifying a Property in a Model
- `func` - Lambda function to calculate a value

## Let's get started

You need to start by preparing the model, namely, adding the same field to the class. For example, let's add 2 fields to the Student model:

```C#
using System.ComponentModel.DataAnnotations.Schema;

public class Student
{
   ...
   [NotMapped]
   public virtual string CalculatedField { get; set; }
   [NotMapped]
   public virtual int CalculatedField2 { get; set; }
   ...
}
```

>ATTENTION: Calculated fields in the model should be marked with the attribute `[NotMapped]`

The hardest part is over :sweat_smile:

Now we can call `AddCalculatedField`. It is advisable to select a select location that is a Singlton in DI to add. For example, I will add calls to Query classes.

```C#
using GraphQl.EfCore.Translate;

public Query() {

   EfCoreExtensions.AddCalculatedField<Student, string>(
	x => x.CalculatedField,
	x => @"The ""calculatedField2"" field contains the number of evaluations equal to A for all its subjects"
   );

   EfCoreExtensions.AddCalculatedField<Student, int>(
	x => x.CalculatedField2,
	x => x.Enrollments.Count(e => e.Grade == Grade.A)
   );

}
```

- `CalculatedField` - Is a constant and contains the string.
- `CalculatedField2` - This field contains a lambda function where we count the number of "A" grades a student has.