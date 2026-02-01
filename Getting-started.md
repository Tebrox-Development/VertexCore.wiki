# Getting Started

This page explains how to integrate VertexCore into your plugin using **jitpack.io**.

VertexCore is distributed via JitPack and must be declared as a dependency
in your build system and in your plugin configuration.

---

## Requirements

- Paper server (1.21+)
- Java 17+
- VertexCore installed on the server

---

## Adding VertexCore via JitPack

### Gradle (Groovy DSL)

#### Step 1: Add JitPack repository

Add this to your **settings.gradle** (recommended) or `build.gradle`:

```gradle
dependencyResolutionManagement {
    repositories {
        mavenCentral()
        maven { url "https://jitpack.io" }
    }
}
```

#### Step 2: Add the dependency

```gradle
dependencies {
    compileOnly("com.github.Tebrox:VertexCore:v1.0.0")
}
```

---

### Gradle (Kotlin DSL)

```kotlin
dependencyResolutionManagement {
    repositories {
        mavenCentral()
        maven("https://jitpack.io")
    }
}

dependencies {
    compileOnly("com.github.Tebrox:VertexCore:v1.0.0")
}
```

---

### Maven

#### Step 1: Add JitPack repository

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

#### Step 2: Add the dependency

```xml
<dependency>
    <groupId>com.github.Tebrox</groupId>
    <artifactId>VertexCore</artifactId>
    <version>v1.0.0</version>
    <scope>provided</scope>
</dependency>
```

---

## Declaring the Plugin Dependency

VertexCore must be present at runtime.

Add it to your `paper-plugin.yml`:

```yaml
depend: [VertexCore]
```

---

## Next Steps

- Configure your plugin using the configuration system
- Integrate the command framework if needed
- Use the database abstraction for persistent data

Further documentation can be found in the remaining wiki pages.
