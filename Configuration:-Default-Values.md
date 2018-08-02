What differentiates ArgLib from most other argument parsing libraries is the simplicity of its configuration.

While you can specify a default value every time you're using a getter method it's far more convenient to use global defaults when you know you'll be using the same default value every time you need to access argument value. Global defaults are one of the things parser configuration can be used for. Parser configuration is stored in `ParserConfiguration` object. Defaults are basically a `String` to `String` `HashMap` in `ParserConfiguration` class named `defaults`. `defaults` map can be accessed directly from `ParserConfiguration` object in both Kotlin and Java.
### Configuration: Defaults
```kotlin
object Kotlin {
    @JvmStatic
    fun main(args: Array<String>) {
        val conf = ParserConfiguration().apply {
            defaults["unspecified"] = "true"
        }

        val parsed = ArgLib.parse(args, conf)

        if (parsed.getBoolean("unspecified", false)) {
            println("This message is printed unless user sets 'unspecified' to 'false'.")
        }
    }
}
```
```java
public class Java {
    public static void main(String[] args) {
        ParserConfiguration conf = new ParserConfiguration();
        conf.defaults.put("unspecified", "true");

        ParsedArguments parsed = ArgLib.parse(args, conf);

        if (parsed.getBoolean("unspecified", false)) {
            System.out.println("This message is printed unless user sets 'unspecified' to 'false'.");
        }
    }
}
```
Above code will always print the message within the if clause unless user passes `-unspecified false` to arguments.
Local defaults are ignored if global default is set. This behavior ensures consistency.