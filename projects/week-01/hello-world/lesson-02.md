# Compile-Time vs Runtime
---------------------------------------------------------------------------------
  ## Compile-Time                   |       Runtime
---------------------------------------------------------------------------------
  Before execution.                 | During execution
  Compiler is working.              | JVM is working
  Checks syntaxes                   | Executes instructions
  Checks types                      | Handles real data
  Produces .class                   | Runs bytecodes

> Real world analogy
   ### Compile-time -- An architects who checks measurement, validates a building structure (Before someone leaves in the house)
   ### Runtime -- Door won't open, broken faucet, pipe leakages (During someone living in the house) --

## Example 1
```java
int java = "Twenty";
```
> Runtime or Compile ? Compile 

## Example 2
```java
int x = 10/0;
```
> Runtime or Compile ? Both runtime and compile will work. *WRONG* -- *CORRECT ANSWER*: Compile time means the compiler knows the value before-hand to be able to evaluate it. In this case, the 10 and 0 are constants. So during compilation, the compiler performs what's known as *constant expression evaluation* which will evaluate those two constants and know that the results can't be put inside an integer.
## Example 2.1
```java
int x = 10;
int y = 0;
int z = x/y;
```
> Runtime or Compile ? Runtime - Why because compile time knows constants whiles runtime knows actual execution values. So in this case, since the value of variable x, y can come from user inputs, it's not evaluated during compilation. It will only be caught at runtime as an arithmetic error.

## Example 3
```java
String name = null;

System.out.println(name.length());
```
> Runtime or Compile ? Runtime

## Example 4
```java
File file = new File("customers.csv");
```
> Runtime or Compile ? Compile time because it's only at the time of the application running that it will determine whether the path exists or not.

# Mental model
                You
                 │
                 ▼
         Write Java Code
                 │
                 ▼
            COMPILER
            (Compile-Time)
                 │
                 ▼
         Produces Bytecode
                 │
                 ▼
         Start Application
                 │
                 ▼
              JVM
            (Runtime)
                 │
                 ▼
        Executes Bytecode
                 │
                 ▼
        Real World Happens

Answer these five questions.

1. In your own words, what is compile-time? *The time when is being converted from a human readable code to a machine readable code* *CORRECT ANSWER*: **Compile-time is the stage where the compiler analyzes your source code, checks that it follows the language rules, and transforms it into bytecode.**
2. In your own words, what is runtime? *The time when a machine runs/executes a code it understands.* *CORRECT ANSWER*: **Runtime is the stage where the JVM loads, verifies, and executes the bytecode, interacting with the operating system and the outside world.**
3. Give me three compile-time errors you’ve seen before. **Answers: Invalid EOF or missing semicolons, Datatype mismatch, FileNotFound -- as in importing a class file who's path does not exist**.*
4. Give me three runtime errors you’ve seen before (they don’t have to be Java; Node.js examples count too). *Eg. NullPointerException, Maximum heap size exceeded, IllegalArgumentException*
5. Explain to a brand-new programmer why javac and the JVM have different responsibilities. *Answer: javac is a utility library existing in the Java development toolkti that compiles a java class (.java) file to a file (.class) that can be understood and executed by a machine. JVM on the other hand is responsible for loading the bytecode(what's inside the .class file after the compiler is done the compilation), verifies the content and executes it when the application is running.*