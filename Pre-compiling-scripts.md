To improve performance GameScriptingEngine provides a mechanism for compiling your scripts into bytecode for the JVM to interpret. This is a blocking operation so if called on the game thread it will block execution - to avoid slowing down the frame rate try to only call this once per frame or on a separate thread.

Compiling a script returns an identifier for that script for later invocation.

```java
int scriptId = scriptingEngine.compileScript("...script content");
```

Scripts can also be read and compiled from input streams.

```java
InputStream inputStream = ....;
int scriptId = scriptingEngine.compileScript(inputStream);
```

Now you can invoke the script.

```java
ScriptBindings scriptBindings = new ScriptBindings();
scriptingEngine.invokeCompiledScript(scriptId, scriptBindings);
```

For more complex scripts you'll probably want to load them from files on your classpath or filesystem.

```java
ScriptBindings scriptBindings = new ScriptBindings();
scriptingEngine.invokeScript("puts \"Hello world!\"", scriptBindings);
```