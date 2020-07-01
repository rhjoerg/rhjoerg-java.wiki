[Home](Home) > [rhjoerg-java-commons](Commons) > ExcludingClassLoader

## Features

Excludes the loading of resources given their names.

Not yet implemented:
- exclusions of classes or packages
- patterns (e.g. `**/foo.xml`) or wildcards (e.g. `ba?.txt` or `bar.*`)

## Usage

```java
ClassLoader parent = Thread.currentThread().getContextClassLoader();
ClassLoader loader = new ExcludingClassLoader(parent, List.of("META-INF/plexus/components.xml"));
```

As a result the following holds:

```java
assertFalse(loader.getResources("META-INF/plexus/components.xml").hasMoreElements());
assertNull(loader.getResource("META-INF/plexus/components.xml"));
assertNull(loader.getResourceAsStream("META-INF/plexus/components.xml"));
```