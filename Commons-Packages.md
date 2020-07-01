[Home](Home) > [rhjoerg-java-commons](Commons) > Packages

## Usage

```java
import static ch.rhjoerg.commons.reflect.Packages.normalizePackages;
```

```java
String[] input = { "a.c", "a", "b", "c.c", "a.d" };
SortedSet<String> output = normalizePackages(input);
// returns { "a", "b", "c.c" }
```
