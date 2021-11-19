To add calculated fields, use the following method:

#### GraphQl.EfCore.Translate.DotNet
```C#
using GraphQl.EfCore.Translate.DotNet;

EfCoreExtensionsDotNet.AddCalculatedField<TEntity>(string path, Func<Expression, Expression> func);
```

#### GraphQl.EfCore.Translate.HotChocolate
```C#
using GraphQl.EfCore.Translate.HotChocolate;

EfCoreExtensionsHotChocolate.AddCalculatedField<TEntity>(string path, Func<Expression, Expression> func);
```

- `TEntity` - The type of model to which the calculated field is added
- `path` - Name of the property in the model
- `func` - The function accepts and returns Expression `(source => { return ... })` - `source` - Has the ParameterExpression type and points to the parameter of the called object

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
public Query() {

   EfCoreExtensionsHotChocolate.AddCalculatedField<Student>("CalculatedField", (source) => {
     return Expression.Constant("The \"calculatedField2\" field contains the number of evaluations equal to A for all its subjects", typeof(string));
   });

   EfCoreExtensionsHotChocolate.AddCalculatedField<Student>("CalculatedField2", (source) => {
     var parameter = (ParameterExpression)source;
     Expression<Func<Student, int>> func = x => x.Enrollments.Count(e => e.Grade == Grade.A);
     return Expression.Lambda(Expression.Invoke(func, parameter), parameter).Body;
   });

}
```

- `CalculatedField` - Is a constant and contains the string.
- `CalculatedField2` - This field contains a lambda function where we count the number of "A" grades a student has.

In our example, we change the parameter `x` to `source` by calling 'Expression.Invoke`.