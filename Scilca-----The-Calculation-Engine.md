# Scilca Calculation Engine

## Operators 

The engine solves expression using operators. The default operators are +, -, *, x, / which have their own meanings. These operators are specified under the org.scilca.calculation.operator package having separate operator classes for separate engines. You may pass a operator array to the engine to use those operators instead of the default ones.

Each operator has its own name (a char) and a priority (between 0 and 10 inclusive). This forms a proper system for solving expressions using BODMAS. Creating a custom operator is simple - by extending the abstract class of Operator for a engine. For example, the ScientificEngine supports the ScientificOperator objects.

## Functions 

The engine accepts functions which are like unary operators. These accept one expression (in a String) allowing customized operations in the expression like trigonometric and logarithmic functions. The default functions include trigonometric and log functions. You may specify your own functions for customized operations.

### The getArguments() feature

There is a static method 

    static String[] getArguments(String Expression)

in the Operator classes. This allows getting multiple expressions (separated by commas) for arguments. This feature may be used in functions like average solver, mean deviation, etc.

## The Calculation Engine

### The Calculate(String Expression) Method - 

Every mathematical engine has this method which returns the result.

The calculation engine is divided into specific engines for simplicity - 

1. Scientific Engine

2. Complex Engine

### The Scientific Engine

This engine solves normal expressions with real numbers. The trigonometric and logarithmic functions are support fully. Expressions are solved following BODMAS. 

### The Complex Engine

This engine solves expression bit slower, but supports complex numbers. This makes it flexible against complex number, but it deprecates default functions (trigonometric and log functions should be implemented by the user if needed) and the exponent operator. Custom functions may be inserted to the engine