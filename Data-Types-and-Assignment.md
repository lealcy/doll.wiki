# Data Types

Doll supports other languages common data types, like `int` and `bool`. Beside this, it has its own data types and it own structure of assignment.

## Assignment

All assignments in Doll are made using the syntax below:

    name: type = value;

The `type` and `value` are optional. When a type is omitted, Doll will use the value of the first assigned value it receives. So, if you do `age := 32;`, `age` will become of type `int`.

The `value` can be omitted. In this case, the assignment will be considered an declaration. Declarations only declares the existence of the data to the program, but no memory is reserved and the value os the data is undefined, which means, it can be anything. The syntax for declaration is `name: type;`, as in `age: int;`. After that you can assign a value to the data usign `name = value`, in the example, `age = 32`.

