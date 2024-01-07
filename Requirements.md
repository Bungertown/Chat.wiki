Only send to and receive from messages to audiences with the specified criteria.

## Builtin

### Send

- `permission;has=example.permission`: Accept targets that have the specified permission.
- `cooldown;time=X`: Accept targets that haven't sent a message in X time. Examples: `5m` for 5 minutes, `3s` for 3 seconds.

### Receive

- `close;radius=X`: Accept targets that are at most X blocks from the source.
- `permission;has=example.permission`: Accept targets that have the specified permission.