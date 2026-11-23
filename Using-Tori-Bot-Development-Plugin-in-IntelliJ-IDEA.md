# Using Tori Bot Development Plugin in IntelliJ IDEA

The **Tori Bot Development Plugin** makes it easier to create new Discord bot projects for Tori Server directly inside IntelliJ IDEA.

Instead of manually configuring your project structure, dependencies, and build files, the plugin automatically generates a project with the required configuration.

> **Beta Notice:** The Tori Bot Development Plugin is currently in Beta. Some features may be incomplete, and unexpected bugs or compatibility issues may occur. Please report any issues or suggestions through the Tori GitHub repository.

## 1. Download

Download the plugin package below:

**[Download Tori Bot Development Plugin 1.0.0](https://github.com/user-attachments/files/35271694/tori-bot-development-plugin-1.0.0.zip)**

**File information:**

| Property | Value |
|---|---|
| File name | `tori-bot-development-plugin-1.0.0.zip` |
| Version | `1.0.0` |
| Format | ZIP Archive |
| Release channel | Beta |

### Installing the Plugin

1. Download `tori-bot-development-plugin-1.0.0.zip`.
2. Open IntelliJ IDEA.
3. Navigate to **Settings → Plugins**.
4. Click the gear icon and select **Install Plugin from Disk...**.
5. Select the downloaded ZIP file.
6. Click **OK** and restart IntelliJ IDEA if prompted.

After installation, you should see **Tori Bot** in the New Project generator list.

## 2. Plugin Overview

The Tori Bot Development Plugin provides a dedicated project generator for Tori Server.

Features include:

- Create a new Tori bot project directly from IntelliJ IDEA.
- Choose between Maven and Gradle (Kotlin DSL).
- Configure project metadata and the main Java class.
- Select the Tori API version.
- Enable or disable DAVE Protocol support.
- Automatically generate the corresponding build configuration.

## 3. Creating a New Project

Open IntelliJ IDEA and navigate to:

**File → New → Project**

Select **Tori Bot** from the project generator list.

You should see the Tori Bot project configuration window.

<img width="570" height="500" alt="image" src="https://github.com/user-attachments/assets/6ae9ac2f-c59f-448f-bd16-c89a95a95a29" />

## 4. Project Configuration

Configure the following options before creating your project.

### Basic Project Information

| Field | Description |
|---|---|
| Name | The name of your project and generated JAR file. |
| Location | The directory where your project will be created. |
| Create Git repository | Automatically initializes a Git repository for your project. |
| Build system | Select Maven or Gradle (Kotlin DSL). |
| Group | The project's group ID, usually a reverse-domain-style identifier such as `com.example`. |
| Artifact | The project's artifact ID. |

### JDK Selection

Select the JDK used by your project.

- **Java 21 or later:** Required when DAVE Protocol is disabled.
- **Java 25 or later:** Required when DAVE Protocol is enabled.

Make sure the selected JDK is installed and properly configured in IntelliJ IDEA.

### Bot Information

These fields define the metadata of your bot.

| Field | Description |
|---|---|
| Main class | The main Java class of your bot. |
| Version | Your bot project's version. |
| Description | A short description of your bot. |
| Author | The name of the bot author. |
| Owner ID | The Discord user ID of the bot owner. |

The plugin uses this information to generate the bot's `bot.yml` configuration.

**Important:** Owner ID must be a valid Discord user ID. You can enable Developer Mode in Discord and use the Copy User ID option to obtain it.

### Tori Configuration

| Field | Description |
|---|---|
| Tori version | The version of the Tori API used by your project. |
| Use DAVE Protocol | Enables or disables DAVE Protocol support. |

#### Tori Version

You can enter a specific Tori version or use:

```text
latest
```

The `latest` value instructs the generator to use the latest available Tori version from GitHub.

If the network is unavailable, the plugin may use its configured fallback version.

#### DAVE Protocol

The **Use DAVE Protocol** option controls whether your project includes DAVE support.

- Enabled: Uses Java 25 and includes the DAVE extension dependency.
- Disabled: Uses Java 21 and does not include the DAVE extension dependency.

DAVE support is useful for bots that need compatibility with Discord voice sessions requiring the DAVE protocol.

## 5. Creating the Project

After completing the configuration:

1. Review all project settings.
2. Make sure the selected JDK matches your DAVE configuration.
3. Click **Create**.
4. Wait for IntelliJ IDEA to generate and import the project.
5. Allow Gradle or Maven to download the required dependencies.

Once the project has been generated successfully, you can start developing your bot.

## 6. Generated Project Files

The plugin generates the project structure and configuration based on your selected build system.

Typical project files include:

```text
example-bot/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── example/
│       │           └── MyBot.java
│       └── resources/
│           └── bot.yml
│
├── build.gradle.kts
│   or pom.xml
│
└── .gitignore
```

The generated files include:

- `bot.yml`: Bot metadata and main class configuration.
- `MyBot.java`: Your bot's main Java class.
- `build.gradle.kts` or `pom.xml`: Build configuration and Tori API dependencies.

For more information about build configuration, see [Maven and Gradle](Maven-and-Gradle).

To learn how to implement your bot, see [Create a Bot](Create-a-bot).

## 7. Troubleshooting

### Plugin installation fails

- Make sure you downloaded the correct ZIP package.
- Check whether your IntelliJ IDEA version is compatible with the plugin.
- Try restarting IntelliJ IDEA.
- Check the IDE logs for additional error details.

### Project generation fails

- Check your internet connection.
- Make sure the selected JDK is installed.
- Verify that the configured Tori version is valid.
- Try generating the project again.

### Gradle or Maven cannot resolve dependencies

- Check your internet connection.
- Verify that Maven Central and JitPack are accessible.
- Make sure the selected Tori version exists.
- Reload the Maven or Gradle project.

### DAVE Protocol configuration issues

If you enable DAVE Protocol, make sure:

- Your project uses Java 25 or later.
- Your selected Tori version provides the required DAVE extension.
- Your build system successfully resolves the DAVE dependency.

## 8. Beta Feedback

The Tori Bot Development Plugin is still under active development.

If you encounter bugs, unexpected behavior, or have ideas for new features, please report them through the official repository:

**[Tori GitHub Repository](https://github.com/hungdx-t1/Tori)**

Your feedback helps improve the plugin and make bot development with Tori Server easier.

---

**Happy coding with Tori Server!**