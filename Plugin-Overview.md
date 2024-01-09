BungerChat aims to be the last chat plugin you'll ever need. How so? With absolutely unparalleled flexibility. To ensure it remains easy to understand, lets introduce some fundamental concepts.

## Messages (The "what")

Players provide the messages to send.

### Examples

- `hello!`: The player says hello.
- `go away`: The player doesn't like you.

## Audiences (The "who")

The **Audience** describes who receives a message.

### Examples

- `server`: All players on the server.
- `world`: All players in the same world as the sender.
- `factionsuuid:same_faction`: All players in the same faction as the sender.
- `mcmmo:same_party`: All players in the same mcMMO party as the sender.

## Requirements (Filtering the "who")

**Requirements** can be applied to the message sender OR the message receivers.

### Examples
- `cooldown;t=3m` - Senders must wait 3 minutes between sending messages.
- `close;blocks=100` - Receivers must be within 100 blocks of the sender.
- `permission` - The sender and/or receivers must have permission to send or receive.

## Mediums (The "how")

**Mediums** determine *how* a message is formatted, and *how* it's delivered.

### Examples

```hocon
# How messages are formatted and delivered to the channel
medium {
  # Enable sending as chat messages by specifying the default format
  chat {
    # The default format for chat messages
    % {
      message = "<player>: <message>"
    }
  }
  # Enable sending as actionbar messages by specifying the default format
  actionbar {
    # The default format for actionbar messages
    % {
      message = "<player>: <message>"
    }
  }
  # Enable sending as titles by specifying the default format
  title {
    # The default format for title messages
    % {
      title = "<message>"
      subtitle = "From <player>"
      fade-in = 20
      stay = 60
      fade-out = 20
    }
  }
}
```

## Channels (The "where" + all the above)

**Channels** are made up of a few different parts:

- The name of the channel, such as `Global`.
- The command aliases used to access the channel, such as `/#g` or `/#global`
- The target [Audience](#audiences-the-who), such as `server`.
- The [Requirements](#requirements-filtering-the-who) to send or receive in a channel, such as `close;blocks=100`.
- The default [Medium](#mediums-the-how) to format and deliver messages through.
- The configured [Mediums](#mediums-the-how) that are available to format and deliver messages through.

### Example

```hocon
# The name of the channel, for displaying purposes.
name = "Global"
# Command aliases
aliases = ["g", "global"]
# Who receives messages through the channel
audience = "(server ~ factionsuuid:same_faction)"
# Who we should filter out of the audience
requirements {
  # Requirements to send messages in the channel
  send = [
    "permission"
  ]
  # Requirements to receive messages in the channel
  recv = [
    "permission"
  ]
}
# The default medium to send messages in the channel
default-medium = "chat"
# How messages are formatted and delivered to the channel
medium {
  # Enable sending as chat messages by specifying the default format
  chat {
    # The default format for chat messages
    % {
      message = "<player>: <message>"
    }
  }
  # Enable sending as actionbar messages by specifying the default format
  actionbar {
    # The default format for actionbar messages
    % {
      message = "<player>: <message>"
    }
  }
  # Enable sending as titles by specifying the default format
  title {
    # The default format for title messages
    % {
      title = "<message>"
      subtitle = "From <player>"
      fade-in = 20
      stay = 60
      fade-out = 20
    }
  }
}
```

## What about "when" and "why"?

**When** might be explored at a later date, but for the time being cron jobs can cover this functionality.

**Why** is decided by you. Why do you want to use this plugin?