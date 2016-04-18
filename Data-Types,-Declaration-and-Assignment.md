# Data Types

Doll supports other languages common data types, like `int` and `bool`. Beside this, it has its own data types and it own structure of assignment.

## Declaration and Assignment

All assignments in Doll are made using the syntax below:

    name: type = value;

The `type` and `value` are optional. When a type is omitted, Doll will use the value of the first assigned value it receives. So, if you do `age := 32;`, `age` will become of type `int`.

The `value` can be omitted. In this case, the assignment will be considered an declaration. Declarations only declares the existence of the data to the program, but no memory is reserved and the value os the data is undefined, which means, it can be anything. The syntax for declaration is `name: type;`, as in `age: int;`. After that you can assign a value to the data usign `name = value`, in the example, `age = 32`.

If you omit the type and value of an assignment, the data will be declared as undefined until it receives some assignment of a known value:

    age; // Unknown type with undefined value.
    age = 32; // age now becomes an integer of value 32.

## Doll Data Types

Doll has two principal data type: `collection` and `function`.

### Collection

A collection resembles the `struct` used in C/C++, which means it is a collection of different data that behave as an unit. In Doll any list of assignments surrounded by the braces `{` and `}` are a collection. A collection can be a data type or a value. If it's used as a data type, the name of the assignment will become a data type itself. In this case we call it a **class**. If used as value, it will become a structured data, or a unnamed class. You can call it a **record**. Every data inside a collection is called a **property** of that collection.

To access a property of a collection, you use the name of the collection followed by a period (`.`) followed by the name of the property (`collection.property`).

***Record: Collection as a Value***

    // Record Assignment:
    john := {
        name: string = "John"; // This is a property named "name".
        age: int = 32; // This is another property.
    };

In the example above, a record named `john` is created with two properties, `name` and `age`. To access the age of `john`, you do `john.age`, and to change it, you do `john.age = 33`.

***Class: Collection as a Data Type***

    // Class Definition:
    Person {
        name: string; // Name is property of the class Person.
        age: int = 32; // If you set a value for a property in a class definition, the value will become the default value for the property in that class.
    };

    // Declaring a collection of type Person:
    john: Person;
    john.name = "John".

In this instance `john` will represent a **record** of the class `Person`. You can have multiple records of the same class. Each one will have the same properties of the class but with its own values.

### Function

Functions works almost as a Data Type, with the exception that it cannot be a property of class because in memory it is not expressed as data.

The syntax to create a function in Doll is as follow:

    name := (arguments) -> return_type statement;

`arguments` and the `return_type` are optional.

As the functions are assigned as the other values, it can have a type. Consider the follow:

    power2 := (n: int) -> int n * n;

The type for this function is `(int) -> int`, which, in this case, means "a function that receives an integer and returns an integer. So, this assignment would be rewrite as:

    power2: (int) -> int = (n: int) -> n * n;

This don't seen to have much of advantage here, but, if you want to pass a function as a callback to another function, this syntax makes more sense:

    power4 := (n: int, power2Callback: (int) -> int) -> int power2Callback(n) * power2Callback(n);

    // Calling power4() passing power2() as a callback:
    power4(2, power2);

The argument type and the return type can be omitted to create generic functions:

    // Sum everything that can be summed:
    sum := (a, b) a + b;

The type to generic arguments will be inferred at compiler time.

***Assessing Functions***

Assessing Functions are functions that can be tied to a data type to provide functionality to it, much like methods in a class. As Doll don't have proper classes, assessing functions allow you to specialize algorithms to operate on collections of certain types or domains. For example, an assessing function to check if a `Person` is above eighteen years old would look like this:

    aboveLegalAge := (p: Person) -> bool p.age >= 18;

It looks like a normal function definition, but in Doll, a function which receives a class data type as its first parameter, can be called using the bellow syntax:

    john: Person = { "John"; 32; };
    john.aboveLegalAge;

Of course, you can use it the normal way:

    aboveLegalAge(john);

It's up to you.

Assessing function can be made generic as well. The assessing function above could be expressed as:

    aboveLegalAge := (t) -> bool t.age >= 18;

And it will work everywhere it applies (classes or records that have an `age` property).

### Protecting Properties

You can use assessing functions to protect properties of a class. To do so, just create a assessing function with the same name of the class property you want to protect. The assessing function will work like a getter/setter function for that property.

    age:= (p: Person, value: int) p.age = value if value;
    john.age = -10; // Will not change the `age` property on `john`.

This overwrite of properties will not work inside assessing functions for that class. The properties will be naked to it. If you want to access the the getter/setter of a property inside this assessing function you need to use the normal function syntax:

    name := (p: Person) p.name;
    age := (p: Person, value) if p.name != "Benjamin Burton" { p.age = value if value; else: p.age = value; };

The `p.name` inside the `age` assessing function will be the true property of `Person`instead of the `name` assessing function, because assessing function always see the naked values of a class. To force the `age` assessing function to use the assessing form of the `name`, the function should be rewrite as follow:

    age := (p: Person, value) if name(p) != "Benjamin Burton" { p.age = value if value; else: p.age = value; };

