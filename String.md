# String

This class represents a string of characters in Blink.

## Functions

* [+(object: Object): String](#object-object-string)
* [at(index: Int): String](#atindex-int-string)
* [contains(s: String): Bool](#containss-string-bool)
* [endsWith(s: String): Bool](#endswiths-string-bool)
* [indexOf(s: String): Int](#indexofs-string-int)
* [length(): Int](#length-int)
* [replace(oldStr: String, newStr: String): String](#replaceoldstr-string-newstr-string-string)
* [substring(start: Int): String](#substringstart-int-string)
* [substring(start: Int, end: Int): String](#substringstart-int-end-int-string)
* [toLower(): String](#tolower-string)
* [trim(): String](#trim-string)
* [toUpper(): String](#toupper-string)

### +(obj: Object): String

Returns the current string concatenated to the string representation of the object passed in parameter

```
blink> "Hello, " + 42
res0: String = "Hello, 42"
```

### at(index: Int): String

Returns the character at position ```index``` in the current string or an empty string if ```index``` is less than 0 or greater than the length of string

```
blink> "Hello, World!".at(4)
res0: String = "o"
```

### contains(s: String): Bool

Checks if the current string contains the string provided in parameter.

```
blink> "Hello, World!".contains("World")
res0: Bool = true

blink> "Hello, Africa!".contains("World")
res1: Bool = false
```

### endsWith(s: String): Bool

Checks if the current string ends with the string provided in parameter.

```
blink> "Hello, World!".endsWith("World!")
res0: Bool = true

blink> "Hello, World!".endsWith("Hello")
res1: Bool = false
```

### indexOf(s: String): Int

Returns the index where the string provided in parameter appears in the current string or ```-1``` if it does not appear in the current string.

```
blink> "Hello, World!".indexOf("World")
res0: Int = 7
```

### length(): Int

Returns the number of characters in this current string.

```
blink> "Blink is awesome!".length()
res0: Int = 17
```

### replace(oldStr: String, newStr: String): String

Returns a copy of the current string with the substring ```oldStr``` is replaced by ```newStr```.

```
blink> "Lisp is awesome!".replace("Lisp", "Blink")
res0: String = "Blink is awesome!"
```

### substring(start: Int): String

Returns a substring of the current string starting at ```start```.

```
blink> "Blink is awesome!".substring(9)
res0: String = "awesome!"
```

### substring(start: Int, end: Int): String

Returns a substring of the current string starting at ```start``` and ending at ```end```.

```
blink> "Blink is awesome!".substring(6, 8)
res0: String = "is"
```

### toLower(): String

Returns the current string with all the characters converted to lowercase.

```
blink> "BLinK iS AwesOmE!".toLower()
res0: String = "blink is awesome!"
```

### trim(): String

Returns the current string with (eventual) leading and trailing spaces removed.

```
blink> "   Blink is awesome!   ".trim()
res0: String = "Blink is awesome!"
```

### toUpper(): String

Returns the current string with all the characters converted to uppercase.

```
blink> "blink is awesome!".toUpper()
res0: String = "BLINK IS AWESOME!"
```