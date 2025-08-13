# Ansi - ANSI Color Utility for Java Strings

## Overview

The `Ansi` class is a simple, **utility class** designed to apply ANSI escape codes for **foreground and background colors** to text strings in Java. This allows your console or terminal output to include colored text easily, enhancing readability and visual appeal in CLI applications, logs, or debugging output.

This class is authored by **Simangaliso Innocent Phakwe**.

---

## Features

- **Easy to use**: Apply color by wrapping your text with static method calls like `Ansi.red("Error!")` or `Ansi.onBlue("Highlight")`.
- **Supports 8 standard foreground colors**:
    - Black, Red, Green, Yellow, Blue, Purple, Cyan, White
- **Supports 8 standard background colors**:
    - Black, Red, Green, Yellow, Blue, Purple, Cyan, White
- **Automatic reset** after the colored text to avoid bleeding colors into subsequent console output.
- **Final utility class**: No instantiation possible, ensuring a stateless helper.

---

## Why Use ANSI Colors?

- **Improves terminal output clarity** by highlighting errors, warnings, successes, or informational messages in different colors.
- Makes debugging and reading logs easier by visually distinguishing text types.
- Adds professional polish to CLI apps or tools with minimal overhead.

---

## Usage

### Adding Color to Text

```java
System.out.println(Ansi.red("This text will appear red"));
System.out.println(Ansi.green("Success!"));
System.out.println(Ansi.yellow("Warning!"));
```

## Adding Background Colors

```java
System.out.println(Ansi.onBlue("This text has a blue background"));
System.out.println(Ansi.onRed("This text has a red background"));
```

## Combine with Normal Text

Colors only apply to the string passed in; afterward, formatting resets automatically:

```java
System.out.print("Status: ");
System.out.println(Ansi.green("OK")); // Only "OK" is green, rest is default color
```

## Supported Colors

| Foreground Methods    | Background Methods      |
| --------------------- | ----------------------- |
| `black(String text)`  | `onBlack(String text)`  |
| `red(String text)`    | `onRed(String text)`    |
| `green(String text)`  | `onGreen(String text)`  |
| `yellow(String text)` | `onYellow(String text)` |
| `blue(String text)`   | `onBlue(String text)`   |
| `purple(String text)` | `onPurple(String text)` |
| `cyan(String text)`   | `onCyan(String text)`   |
| `white(String text)`  | `onWhite(String text)`  |

## How It Works

The class applies ANSI escape codes by prefixing your string with the appropriate code, then appending a reset code (\u001B[0m) so the color formatting ends immediately after your string.

For example, red text:

```java
"\u001B[31m" + text + "\u001B[0m"
```

## Limitations and Considerations

- ANSI color codes work in most UNIX-based terminals (Linux, macOS) and some Windows terminals (Windows 10+ with ANSI support enabled).

- Colors may not render properly in IDE consoles or non-ANSI terminals.

- Only supports the basic 8 colors; extended 256-color or RGB modes are not supported.

- Does not support text styles like bold, underline, or blinking.

- This is a utility class meant for console output, not for GUIs or web.

## Integration

Simply include the `Ansi.java` file in your project and call the static methods wherever colored terminal output is needed.

No external dependencies.

### Maven Central (Coming Soon)

Once published to Maven Central (or another Maven repository), you will be able to add the dependency to your `pom.xml` like this:

```xml
<dependency>
    <groupId>phakwe.si.com.github</groupId>
    <artifactId>ansi-utils</artifactId>
    <version>1.0.0</version>
</dependency>
```

## Author

Simangaliso Innocent Phakwe

## License

#### TODO:

