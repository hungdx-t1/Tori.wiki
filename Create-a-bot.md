
This guide explains how to create and configure a Discord bot for **Tori Server** using Java.

Tori Server provides the `JavaDiscordBot` base class, allowing you to create bots with a simple structure while integrating with the server's bot management system.

## 1. Project Structure

A basic bot project should contain the following files:

```text
YourBot/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── example/
│       │           └── ExampleBot.java
│       └── resources/
│           └── bot.yml
└── .env
```

- `ExampleBot.java`: Your bot's main Java class.
- `bot.yml`: Contains the bot's metadata and configuration.
- `.env`: Stores environment variables, including your Discord bot token.

**Important:** The `bot.yml` file is required and must be located in `src/main/resources`. The bot cannot start if this file is missing.

## 2. Configure bot.yml

Create a file named `bot.yml` inside `src/main/resources`.

Example configuration:

```yaml
name: ExampleBot
desc: ExampleBot description
version: 1.0
author: hungdx-t1
contributors:
  - Contributor1
  - Contributor2
main: com.example.ExampleBot
ownerId: 0000000000000000
website: https://example.com
```

### Configuration Options

| Option | Required | Description |
|---|---|---|
| `name` | Yes | The name of your bot |
| `desc` | No | A short description of your bot |
| `version` | No | The bot's version |
| `author` | Yes | The bot author's name |
| `contributors` | No | A list of contributors |
| `main` | Yes | The fully qualified name of the main Java class |
| `ownerId` | Yes | The Discord user ID of the bot owner |
| `website` | No | Your bot's website |

### Understanding the `main` Field

The `main` field specifies which Java class Tori Server should use as the bot's entry point.

For example:

```yaml
main: com.example.ExampleBot
```

This corresponds to:

```java
package com.example;

public class ExampleBot {
    // Bot implementation
}
```

Make sure the package name and class name match your actual Java source code.

## 3. Create the Main Java Class

Create your main class and extend `JavaDiscordBot`.

Example: `ExampleBot.java`

```java
package com.example;

import com.dianxin.tori.api.bot.JavaDiscordBot;

public class ExampleBot extends JavaDiscordBot {

    // Required override
    @Override
    protected String getBotToken() {
        return this.getEnvOrThrow("EXAMPLE_BOT_TOKEN");
    }

    // Optional override
    @Override
    public void onEnable() {

    }

    // Optional override
    @Override
    public void onDisable() {

    }
}
```

### Required Method

#### `getBotToken()`

This method provides the Discord bot token used to authenticate your bot.

```java
@Override
protected String getBotToken() {
    return this.getEnvOrThrow("EXAMPLE_BOT_TOKEN");
}
```

`getEnvOrThrow()` retrieves an environment variable and throws an error if the specified variable is unavailable.

In this example, the bot expects an environment variable named `EXAMPLE_BOT_TOKEN`.

### Optional Lifecycle Methods

Tori Server provides lifecycle methods that you can override to execute code when your bot starts or stops.

**`onEnable()`**

Called when your bot is enabled.

You can use this method to initialize services, register listeners, load configurations, or perform other startup operations.

```java
@Override
public void onEnable() {
    // Initialization logic
}
```

**`onDisable()`**

Called when your bot is disabled.

You can use this method to clean up resources, save data, or shut down services.

```java
@Override
public void onDisable() {
    // Cleanup logic
}
```

## 4. Configure the Discord Bot Token

Create or edit the `.env` file in the Tori Server root directory.

Add the following environment variable:

```dotenv
EXAMPLE_BOT_TOKEN=YOUR_DISCORD_BOT_TOKEN
```

Replace `YOUR_DISCORD_BOT_TOKEN` with your actual Discord bot token.

**Security Notice:**
- Never share your bot token with anyone.
- Do not upload your `.env` file to public repositories.
- Do not hardcode your token directly into your Java source code.

If you use a different environment variable name in `getBotToken()`, make sure it matches the name defined in `.env`.

## 5. Final Checklist

Before running your bot, verify the following:

- [ ] `bot.yml` exists in `src/main/resources`.
- [ ] All required fields in `bot.yml` are configured.
- [ ] The `main` field matches your Java package and class name.
- [ ] Your main Java class extends `JavaDiscordBot`.
- [ ] `getBotToken()` returns the correct environment variable.
- [ ] The corresponding token is configured in the root `.env` file.
- [ ] Your bot project has been compiled successfully.

## 6. Summary

You have now created the basic structure of a Tori Server bot.

The essential components are:

1. **`bot.yml`** – Defines your bot's metadata and entry point.
2. **Main Java Class** – Extends `JavaDiscordBot` and implements the bot's required methods.
3. **`.env`** – Stores your Discord bot token securely.

You can now start building your bot's commands, event listeners, and other features using the Tori Server API.