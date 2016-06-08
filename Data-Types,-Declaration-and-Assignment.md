# Data Types

Doll supports other languages common data types, like `int` and `bool`. Beside this, it has its own data types and it own structure of assignment.

## Declaration and Assignment

All declarations in Doll are made using the syntax below:

    identifier: type expression;

The `type` or `expression` are optional. When a type is omitted, Doll will use the value of the first assigned expression it receives. So, if you do `age: 32;`, `age` will become of type `int`. If the `expression` is omitted, the variable will be initialized with the default value for that data type.

After declarations, you can assign a value to the variable using any of the syntaxes below:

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

In the example above, a record named `john` is created with two properties, `name` and `age`. To access the age of `john`, you do `john.age`, and to change it, you do `john.age = 33` or `john.age(32)`.

***Record as a Data Type***

    // Record declaration:
    Person: {
        name: string, // Name is property of the record Person.
        age: int 32, // If you set a value for a property in a record definition, the value will become the default value for the property in that Record.
    };

    // Declaring a record of type Person:
    john: Person;
    john.name = "John";

In the code above, the record `john`is a copy of the record `Person`. You can have multiple copies of the same record. Each of them will have the same properties of the record but with its own values.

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
    identifier[index](expression);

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

### Functions and Assessors

Function declaration is as follow:

    identifier: type (arguments) statements;

Type and arguments can be omitted. The type of a function is the return type of it. If the type is omitted the function will return nothing. If the arguments are empty, the function will receive nothing.

Consider the example:

    power2: type (n: int) return n * n;

power2 is a function that receives an argument (n), and returns an int, which is n multiplied by itself.

As function are equivalent to data type, they can be passed as arguments to other functions. The function above can be passed along as follow:

    power4: int (n: int, callback: int (int)) return callback(n) * callback(n);

    // Calling power4() passing power2() as a callback:
    power4(2, power2);

The argument type and the return type can be omitted to create generic functions:

    // Sum everything that can be summed:
    sum: (a, b) return a + b;

The type to generic arguments will be inferred at compiler time.

***Assessor Functions***

Assessor functions are functions that can be tied to a data type to provide functionality to it, much like methods in a class. Assessor function has a especial call syntax, allowing it to operate directly with the first argument it receives. Any function can be used as an assessor function. For example, the power2() function above can be invoked as follow:

    x: int 10;
    x.power2(); // Will return x * x;

If you want the power4(), do as follow:

    x.power4(power2); // It's the same as you're calling power4(x, power2);

The true power of a assessor function comes when you pass a structured data type to it, like a record. To the record Person, if you want a easy way to know if someone is above the legal age, you can do as this:

    aboveLegalAge: bool (p: Person) return p.age >= 18;

Then:

    john: Person("John", 32);
    john.aboveLegalAge; // returns true;

Of course, you can use it the normal way:

    aboveLegalAge(john);

As you will see below, assessor functions can be use to create getters and setters for records. When you call an assessor with the second syntax, the assessor will subject to any getter/setter that record might have.

Assessing function can be made generic as well. The assessing function above could be expressed as:

    aboveLegalAge: bool (t) return t.age >= 18;

And it will work everywhere it applies (records that have an `age` property).

### Assessor as Getters and Setters

You can use assessors to protect properties of a record. To do so, just create am assessor with the same name of the record property you want to protect. The assessor will work like a getter/setter function for that property.

    age: (p: Person, value: int) if value > 0 then p.age = value; // a setter assessor doesn't need a return type
    john.age = -10; // Will not change the `age` property on `john`.

This overwrite of properties will not work inside assessor functions for that record. The properties will be naked to it. If you want to access the the getter/setter of a property inside this assessor you need to use the normal function syntax:

    name: string (p: Person) return "NO NAME"; // A getter assessor doesn't need to receive a value.
    age: (p: Person, value) if p.name != "Benjamin Burton" && p.age > 0 then p.age = value else p.age = -value;

The `p.name` inside the `age` assessor will be the true property of `Person` instead of the `name` assessor function, because assessor function always see the naked values of the register it receives as first argument. To force the `age` assessor to use the assessor form of the `name`, the function should be rewritten as follow:

    age: (p: Person, value) if name(p) != "Benjamin Burton" && p.age > 0 then p.age = value else p.age = -value;