# Configuration System

VertexCore provides an annotation-based configuration system.

Configuration files are defined using Java classes and annotations.
Files are automatically generated, loaded and validated.

## Basic Example

```java
@StoreAt("config.yml")
public class Settings implements ConfigObject {

    @ConfigKey("debug")
    public boolean debug = false;

    @ConfigKey("cache.size")
    @Min(1)
    @Clamp
    public int cacheSize = 100;
}
```

## Loading a Configuration

```java
Settings settings = vertexCore
    .getConfigManager()
    .load(Settings.class);
```

## Features

- Automatic file creation
- Default values
- Nested configuration paths
- YAML comments
- Value validation and clamping
