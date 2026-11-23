
Tori Server supports both **Maven** and **Gradle Kotlin DSL** for building Discord bot projects.

This guide explains how to configure your project using either build system, including Tori API dependencies, DAVE Protocol support, and Fat JAR generation.

## 1. Choosing a Build System

You can choose either Maven or Gradle depending on your experience and project requirements.

| Feature | Maven | Gradle Kotlin DSL |
|---|---|---|
| Configuration | XML (`pom.xml`) | Kotlin (`build.gradle.kts`) |
| Dependency management | Supported | Supported |
| Tori API integration | Supported | Supported |
| DAVE Protocol | Supported through dependency configuration | Built-in configuration toggle |
| Fat JAR generation | Maven Shade Plugin | Gradle Shadow Plugin |
| Build configuration | More structured and declarative | More flexible and concise |

### Which One Should You Use?

**Recommended: Gradle Kotlin DSL**

For new projects, Gradle Kotlin DSL is recommended because:

- Its configuration is relatively concise and readable.
- It supports conditional dependency configuration.
- DAVE Protocol can be enabled or disabled using a single configuration variable.
- It provides flexible build customization.

However, Maven is also a great choice, especially if you are already familiar with `pom.xml` or prefer a conventional XML-based configuration.

Both build systems are supported by Tori Server.

---

## 2. Maven Configuration

If you choose Maven, create a `pom.xml` file in your project root directory.

### Example `pom.xml`

Use the following template:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>{{GROUP_ID}}</groupId>
    <artifactId>{{NAME}}</artifactId>
    <version>{{VERSION}}</version>
    <packaging>jar</packaging>

    <name>{{NAME}}</name>

    <properties>
        <maven.compiler.source>{{JAVA_VERSION}}</maven.compiler.source>
        <maven.compiler.target>{{JAVA_VERSION}}</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <tori.version>{{TORI_VERSION}}</tori.version>
    </properties>

    <build>
        <finalName>{{NAME}}</finalName>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
                <configuration>
                    <source>{{JAVA_VERSION}}</source>
                    <target>{{JAVA_VERSION}}</target>
                </configuration>
            </plugin>

            <!-- Keep this plugin. Do not remove it. -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.6.0</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <createDependencyReducedPom>false</createDependencyReducedPom>
                            <transformers>
                                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                    <manifestEntries>
                                        <Multi-Release>true</Multi-Release>
                                    </manifestEntries>
                                </transformer>
                                <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                            </transformers>
                            <filters>
                                <filter>
                                    <artifact>*:*</artifact>
                                    <excludes>
                                        <exclude>META-INF/*.SF</exclude>
                                        <exclude>META-INF/*.DSA</exclude>
                                        <exclude>META-INF/*.RSA</exclude>
                                        <exclude>META-INF/LICENSE*</exclude>
                                        <exclude>META-INF/NOTICE*</exclude>
                                        <exclude>META-INF/DEPENDENCIES</exclude>
                                        <exclude>META-INF/MANIFEST.MF</exclude>
                                        <exclude>module-info.class</exclude>
                                        <exclude>META-INF/versions/**/module-info.class</exclude>
                                    </excludes>
                                </filter>
                            </filters>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

    <repositories>
        <repository>
            <id>jitpack</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>com.github.hungdx-t1.Tori</groupId>
            <artifactId>tori-api</artifactId>
            <version>${tori.version}</version>
            <scope>provided</scope>
        </dependency>

        {{DAVE_DEPENDENCY}}
    </dependencies>
</project>
```

### Maven Template Variables

Replace the template variables with your project information.

| Variable | Description |
|---|---|
| `{{GROUP_ID}}` | Your project's Maven group ID |
| `{{NAME}}` | Your bot's project name |
| `{{VERSION}}` | Your bot's project version |
| `{{JAVA_VERSION}}` | Java compiler version |
| `{{TORI_VERSION}}` | Tori Server API version |
| `{{DAVE_DEPENDENCY}}` | Optional DAVE Protocol dependency configuration |

**Important:** These are template placeholders, not valid values to leave in your final `pom.xml`. Replace them with actual values before building.

### Tori API Dependency

The Tori API dependency is configured with Maven's `provided` scope:

```xml
<dependency>
    <groupId>com.github.hungdx-t1.Tori</groupId>
    <artifactId>tori-api</artifactId>
    <version>${tori.version}</version>
    <scope>provided</scope>
</dependency>
```

This allows your bot project to compile against the Tori API without bundling the API itself into your Fat JAR.

### DAVE Protocol Dependency

The `{{DAVE_DEPENDENCY}}` placeholder is where the optional DAVE dependency configuration is inserted when generating the Maven project.

For projects using DAVE Protocol, the corresponding dependency should be configured according to the selected Tori version.

Remember that DAVE Protocol requires Java 25 or later.

### Maven Shade Plugin

The Maven Shade Plugin is required to generate a Fat JAR containing your bot's runtime dependencies.

**Do not remove the Maven Shade Plugin configuration.**

The configuration also:

- Preserves multi-release JAR information.
- Merges service provider configuration files.
- Excludes signature files and unnecessary metadata.
- Prevents dependency-reduced POM generation.

To build your project, run:

```bash
mvn clean package
```

The generated JAR will be available in:

```text
target/
```

---

## 3. Gradle Kotlin DSL Configuration

If you choose Gradle, create a `build.gradle.kts` file in your project root directory.

### Example `build.gradle.kts`

```kotlin
plugins {
    id("java")

    // Use Shadow Plugin to generate Fat JARs
    id("com.github.johnrengelman.shadow") version "8.1.1"
}

group = "{{GROUP_ID}}"
version = "{{VERSION}}"

repositories {
    mavenCentral()
    maven("https://jitpack.io")
}

val toriVersion = "{{TORI_VERSION}}"
val useDaveProtocol = {{USE_DAVE}} // Requires Java 25 when enabled

java {
    toolchain {
        languageVersion.set(
            JavaLanguageVersion.of(if (useDaveProtocol) 25 else 21)
        )
    }
}

dependencies {
    compileOnly("com.github.hungdx-t1.Tori:tori-api:$toriVersion")

    if (useDaveProtocol) {
        compileOnly(
            "com.github.hungdx-t1.Tori:tori-extension-dave:$toriVersion"
        )
    }
}

tasks.withType<JavaCompile> {
    options.encoding = "UTF-8"
}

tasks.withType<Jar> {
    archiveFileName.set("{{NAME}}.jar")
}

tasks.shadowJar {
    archiveClassifier.set("")

    exclude("META-INF/*.SF")
    exclude("META-INF/*.DSA")
    exclude("META-INF/*.RSA")
    exclude("META-INF/LICENSE*")
    exclude("META-INF/NOTICE*")
    exclude("META-INF/DEPENDENCIES")
    exclude("META-INF/MANIFEST.MF")
    exclude("module-info.class")
    exclude("META-INF/versions/**/module-info.class")
}

tasks.build {
    dependsOn(tasks.shadowJar)
}
```

### Gradle Template Variables

| Variable | Description |
|---|---|
| `{{GROUP_ID}}` | Your project's group ID |
| `{{NAME}}` | Your bot's project name |
| `{{VERSION}}` | Your bot's project version |
| `{{TORI_VERSION}}` | Tori Server API version |
| `{{USE_DAVE}}` | `true` to enable DAVE, `false` to disable it |

As with Maven, replace all placeholders with actual values before building.

### Enabling or Disabling DAVE Protocol

One advantage of this Gradle template is that DAVE Protocol can be configured using a single Boolean variable:

```kotlin
val useDaveProtocol = true
```

When enabled:

- Uses Java 25.
- Adds the `tori-extension-dave` dependency.

When disabled:

- Uses Java 21.
- Does not add the DAVE extension dependency.

**Note:** The selected Java version must also match your actual runtime environment.

### Gradle Shadow Plugin

The Gradle Shadow Plugin generates a Fat JAR containing your bot's runtime dependencies.

The following configuration:

```kotlin
tasks.shadowJar {
    archiveClassifier.set("")
}
```

Removes the default `-all` classifier from the generated JAR name.

The build task is also configured to generate the Shadow JAR automatically:

```kotlin
tasks.build {
    dependsOn(tasks.shadowJar)
}
```

To build your project, run:

```bash
./gradlew clean build
```

On Windows, use:

```powershell
.\gradlew.bat clean build
```

The generated JAR will be available in:

```text
build/libs/
```

---

## 4. Understanding Fat JAR and Compile-Only Dependencies

Both templates use a Fat JAR plugin:

- Maven: `maven-shade-plugin`
- Gradle: `com.github.johnrengelman.shadow`

A Fat JAR bundles your bot's runtime dependencies into a single JAR file, making deployment easier.

However, the Tori API is intentionally configured differently:

| Build System | Configuration | Meaning |
|---|---|---|
| Maven | `provided` | Available during compilation but not bundled |
| Gradle | `compileOnly` | Available during compilation but not included as a runtime dependency |

This is important because Tori Server provides the API at runtime.

Do not change these configurations to ordinary runtime dependencies unless you understand the consequences of bundling the Tori API into your bot.

---

## 5. Build and Deploy

After configuring your build system, compile your project.

**Maven:**

```bash
mvn clean package
```

**Gradle:**

```bash
./gradlew clean build
```

After a successful build, locate the generated JAR:

- Maven: `target/`
- Gradle: `build/libs/`

Place the generated bot JAR in the appropriate bot directory used by your Tori Server installation.

Make sure the JAR contains your bot implementation and its required runtime dependencies, but does not bundle the Tori API itself.

---

## 6. Recommendations

For most new Tori Server bot projects, **Gradle Kotlin DSL is recommended**.

It offers a concise configuration and makes it easy to switch between Java 21 and Java 25 depending on whether DAVE Protocol is enabled.

Maven remains fully supported and is a good option for developers who prefer XML configuration or already maintain Maven-based projects.

Choose the build system that best fits your workflow. Both can produce a Fat JAR suitable for deployment on Tori Server.