<!-- TOC -->
  * [`/#<channel> [message]`](#channel-message)
    * [Aliases](#aliases)
    * [Permission](#permission)
  * [`/message <player> [message]`](#message-player-message)
    * [Aliases](#aliases-1)
    * [Permission](#permission-1)
  * [`/continue <message>`](#continue-message)
    * [Aliases](#aliases-2)
    * [Permission](#permission-2)
  * [`/reply <message>`](#reply-message)
    * [Aliases](#aliases-3)
    * [Permission](#permission-3)
  * [`/ignore <player>/#<channel>`](#ignore-playerchannel)
    * [Aliases](#aliases-4)
    * [Permission](#permission-4)
  * [`/spy <player>/#<channel>`](#spy-playerchannel)
    * [Aliases](#aliases-5)
<!-- TOC -->

## `/#<channel> [message]`

Sends a message to a channel, or sets it as the default recipient for messages.

### Aliases

- `/message #<channel> [message]`
- `/msg #<channel> [message]`

### Permission

- `bunger.chat.channel.<channel>.send/receive`

## `/message <player> [message]`

Sends a message to a player, or sets them as the default recipient for messages.

### Aliases

- `/msg <player> [message]`
- `/m <player> [message]`
- `/tell <player> [message]`
- `/whisper <player> [message]`
- `/w <player> [message]`

### Permission

- `bunger.chat.message.players`

## `/continue <message>`

Sends a message to the last player or channel you sent a message to.

### Aliases

- `/c <message>`

### Permission

- `bunger.chat.continue`

## `/reply <message>`

Sends a message to the last player who sent you a message.

### Aliases

- `/r <message>`

### Permission

- `bunger.chat.reply`

## `/ignore <player>/#<channel>`

Ignores a player or channel.

### Aliases

- `/ignore #<channel>` - Ignores a channel.
- `/ignore <player>` - Ignores a player.

### Permission

- `bunger.chat.ignore.players` - Allows ignoring players.
- `bunger.chat.ignore.exempt` - Exempts a player from being ignored.
- `bunger.chat.ignore.channel.<channel>` - Allows ignoring channels.

## `/spy <player>/#<channel>`

Spy on a player or channel.

### Aliases

- `/spy #<channel>` - Spy on a channel.
- `/spy <player>` - Spy on a player.
- `/spy #*` - Spy on all channels.
- `/spy @a` - Spy on all players.