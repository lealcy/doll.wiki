# Data Types

Doll supports other languages common data types, like `int` and `bool`. Beside this, it has its own data types and it own structure of assignment.

## Declaration and Assignment

All declarations in Doll are made using the syntax below:

    identifier: type expression;

The `type` or `expression` are optional. When a type is omitted, Doll will use the value of the first assigned expression it receives. So, if you do `age: 32;`, `age` will become of type `int`. If the `expression` is omitted, the variable will be initialized with the default value for that data type.

After declarations, you can assign value to the variable using any of the syntaxes below:

    identifier = expression;
    identifier(expression);

## Doll Data Types

### Record

A **record** resembles the `struct` used in C/C++, which means it is a record of different data that behave as an unit. In Doll, record is represented by one or more declarations and/or assignments surrounded by the braces `{` and `}`. A record can be used as a data type. In this case, all assignments will become the default values for the record. Every data inside a record is called a **property** of that record.

To access a property of a record, you use the identifier of the collection followed by a period (`.`) followed by the name of the property (`record.property`).

***Record as a Value***

A record can be use as a value. In this case it'll behave as a unnamed struct, like in C/C++.

    // Record assignment:
    john: {
        name: string "John", // This is a property named "name".
        age: int 32, // This is another property.
    };

In the example above, a record named `john` is created with two properties, `name` and `age`. To access the age of `john`, you do `john.age`, and to change it, you do `john.age = 33`.

***Record as a Data Type***

    // Record declaration:
    Person: {
        name: string, // Name is property of the record Person.
        age: int 32, // If you set a value for a property in a record definition, the value will become the default value for the property in that Record.
    };

    // Declaring a record of type Person:
    john: Person new;
    john.name = "John";

    // Alternative ways to declare a new record value:
    peter: Person new "Peter"; // This is possible because in the memory, "Peter" is the same as { "Peter" }
    rachel: Person new { age: 25, name: "Rachel" }; // Doll will try to match property names when assigning one Record to another.

In the code above, the record `john`, `peter` and `rachel` will be copies of the record `Person`. You can have multiple copies of the same record. Each of them will have the same properties of the record but with its own values.

### List

A list holds a series of values of the same type in a contiguous portion of the memory. It is defined by a fixed dimension. The syntax to declare a list is as follow:

    identifier: [dimension] type expression, expression, expression, expression, ...;
    identifier: type expression, expression, expression, ...;

In the second case, the size of the list will be inferred by the number of elements. The type can be omitted too.

Both type and expression are optional. So, if you want to declare a list to hold ten integer, you can do it in various ways:

    identifier: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10; // Type and dimension are inferred.
    identifier: int 1, 2, 3, 4, 5, 6, 7, 8, 9, 10;
    identifier: [10] int 1, 2, 3, 4, 5, 6, 7, 8, 9, 10; // That's the most complete way.
    identifier: [10] int; // The value of the list will be zero.
    identifier: [10]; // The type will be defined by the first assignment to the list.
    identifier: [10] 1, 2, 3, 4, 5, 6, 7, 8, 9, 10;

To change a value in a list, you do:

    identifier[index] = expression;
    identifier[index] = expression;

### Vector

A vector is a type of list where the dimension can be omitted, but there is no warranty that it will occupy a fixed position in the memory or it will be contiguous. You can declare a vector just as a list, but omitting the dimension:

    identifier: [] int;
    identifier: [];
    identifier: [] 1, 2, 3; // A vector with three first indexed values defined.

A vector only grows and never reduce. If you request the value of a index never used before, a new index will be declared.

### Dictionary

A dictionary is like a vector but using a different data type than int as it index. To declare a dictionary, just pass the index type inside the brackets:

    identifier: [string] int;

Usage:

    ages: [Person] int;
    ages[john] = john.age;
    ages[peter] = 25;
    ages[rachel] = ages[peter];

### Function

Functions works almost as a Data Type, with the exception that it cannot be a property of class because in memory it is not expressed as data.

The syntax to create a function in Doll is as follow:

    identifier := (arguments) -> return_type statement;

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

