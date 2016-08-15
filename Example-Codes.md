## Hello, World

    system.print("Hello, World");

## Get an integer from the user and print it

    i: int;
    i = system.input("Enter an integer: ");
    system.print("You entered ${i}.");

## Adding two integers

    firstNumber: int;
    secondNumber: int;
    firstNumber = system.input("Type the first number: ");
    secondNumber = system.input("Type the second number: ");
    system.print("${firstNumber} + ${secondNumber} = ${firstNumber + secondNumber}");

## Fibonacci Series

    terms: int;
    t1: 0;
    t2: 1;
    next: 0;

    terms = system.input("Enter the number of terms: ");

    
    do {
        system.print(
    