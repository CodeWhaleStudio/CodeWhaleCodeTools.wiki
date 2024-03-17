When you attempt to use this library, please make sure you have imported Android Tools R8 dependency. 

### Special Thanks
- [nb-javac-android](https://github.com/AndroidIDEOfficial/nb-javac-android): the core of compiling java codes with `javac` compiler on Android. Although this is currently marked as "archived", it is still usable and it just had been migrating to the another project.

### Prepare a `JavaProject`

Due to the java compiler is needed to be compiling with the `main()` method, which is the entry point for the program. Therefore, the java compiler does not normally compile the plain java file. For this library, I have provided a `JavaProject` for you easier managing the projects in Java.

### Print the compilation result

If you want to print the compilation result of the java program e.g. "Hello, World!", you can use `JavaCompiler#compile()` to receive the result. The result to be returned is a type of `JavaCompilationResult`, which includes `output` property.