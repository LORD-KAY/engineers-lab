1. Why does a Java class without a main() method compile successfully but fail when executed? Because these two activities are performed at different stages in the event of a Java application being executed. First, a java class with a main() class compiles successfully because it's handled by the compiler who's responsibility is to convert the java class code to a bytecode that can be read,verified and executed by the JVM. On execution, the jvm reads the bytecode and verifies it. it will need an entry point to start the execution from, and that's why it will look for the main method. Hence, it will fail because without the main() method,there's no entrypoint for the jvm to execute the bytecode.  Mental model: Loads class --> Verify bytecode --> Locate main() --> Start execution
2. Now let’s connect this to your work.
Think about one of the Reactor Netty production issues we discussed.
Was that a compile-time problem?
Or a runtime problem?
Why?
I don’t want “runtime” as the answer.
I want you to explain why it could never have been detected by the compiler.
### Answer:  Compiler could never detect a reactor netty network call issues because it needs to be in action for whatever issues existing to surface, and that's not the responsibility of the compiler, It's job is to analyse the syntaxes, structure, format of the java language and compile it to something that is executable by the JVM.
### However, it's a runtime problem because this error can only happen during execution.