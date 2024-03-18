When you attempt to use this library, please make sure you have imported Android Tools R8 dependency. 

## Special Thanks
- [nb-javac-android](https://github.com/AndroidIDEOfficial/nb-javac-android): the core of compiling java codes with `javac` compiler on Android. Although this is currently marked as "archived", it is still usable and it just had been migrating to the another project.

In this library, I want to make the things as simple as possible. To compile and analyze the java codes, you have to declare a project of `JavaProject`. With this project, you can declare two directories for the tasks.

- `rootDir`: The directory that is for generating classpath or any other compiling resources.
- `projectDir`: The directory containing java codes inside `src/main/java`.

Currently, you need to create the directories by yourself and put jar files e.g. `android.jar` manually. These are planned to be made through `JavaProject`, stay tuned.

## Compiler

I highly recommend you that when compiling the java codes, you are advised to compile in **background task** i.e. `Dispatchers.IO` from Kotlin coroutine. As the compilation requires fetching the available classes and reflection, which are likely to freeze the application if they are done through a main thread.

To get the compilation result, you can simply use the `compile()` function of `JavaCompiler`, which returns the data of `JavaCompilationResult`, there is `output` property available for the compilation result. You can also print the errors (if there's any), you can print the stack trace via the `error` property.

By default, the `JavaCompiler` will choose `Main.java` to compile, but if you want to compile other classes. You can specify it through adjusting the `JavaCompileOption`'s `className` property.

```kotlin
val project = JavaProject(
    envDir = File(...),
    projectDir = File(...)
)
val compiler = JavaCompiler(
    context = context,
    project = project,
    className = "Main"
)
var compilationResult by remember { mutableStateOf(
    JavaCompilationResult()
) }

Column {
    Button(
        onClick = { 
            scope.launch(Dispatchers.IO) {
                compilationResult = compiler.compile()
            }
        }
    ) { Text(text = "Compile") }
    compilationResult.output?.let { output ->
        Text(text = output)
    }
    compilationResult.error?.let { error ->
        Text(text = error.stackTraceToString())
    }
}
```

### Diagnostics

If you are using sora-editor, you can add diagnostic problem marker for Java language. Declare a `JavaAnalyzer` and bind it into editor.

**Note:** The following action will save the file when editing content so as to keep the diagnostic to be detected.

```kotlin
val analyzer = JavaAnalyzer(
    project = project,
    file = file // the current file opened,
    diagnosticDetail = { diagnostic ->
        DiagnosticDetail(
            briefMessage = diagnostic.getMessage(Locale.getDefault())
        )
    }
)
editor.addJavaDiagnosticsMarker(analyzer)
```