Usage of ArgLib is a quick and simple process. Instead of focusing on argument handling, developers should be able to focus on actual development instead of boilerplate code.

You can use ArgLib without any configuring if you don't need to use any additional functionality ArgLib provides.
ArgLib can parse all primitives, Strings (obviously), `BigInteger` and `BigDecimal` objects. It also contains a few convenience methods for commonly used objects like `File`, `URL`, `URI`, `InputStream `and `OutputStream`.

All of above are accessed using getter methods contained within `ParsedArguments` object.
All arguments are parsed when the getter method is called to avoid parsing unnecessary arguments.
### Getter methods
_Kotlin:_
```kotlin
object Kotlin {
    @JvmStatic
    fun main(args: Array<String>) {
        val parsed = ArgLib.parse(args)

        val integer = parsed.getInteger("intArg")
        
        if (integer == null) {
            println("'intArg' value not specified in arguments.")
        }
        
        val string = parsed.getString("stringArg")

        println(string)
    }
}
```
_Java:_
```java
public class Java {
    public static void main(String[] args) {
        ParsedArguments parsed = ArgLib.parse(args);
        
        Integer integer = parsed.getInteger("intArg");
        
        if (integer == null) {
            System.out.println("'intArg' value not specified in arguments.");
        }
        
        String string = parsed.getString("stringArg");
        System.out.println(string);
    }
}
```
If an expected argument is not given or if it's malformed, a `null` will be returned.

### Default values
ArgLib also allows default values to be specified to avoid null values. Default values can't be `null`.
```kotlin
parsed.getInteger("intArg", 128)
```
As ArgLib is written entirely in Kotlin, this allows developers to use arguments directly without null checking.