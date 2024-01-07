Only send to and receive from messages to audiences with the specified criteria.

## Builtin

#### Send

- `cooldown;time=X`: Accept targets that haven't sent a message in X time. Examples: `5m` for 5 minutes, `3s` for 3 seconds.
- `permission;has=example.permission`: Accept targets that have the specified permission.

#### Receive

- `close;radius=X`: Accept targets that are at most X blocks from the source.
- `permission;has=example.permission`: Accept targets that have the specified permission.

## 3rd-party Integrations

### [LuckPerms](https://luckperms.net/) (WIP)

#### Send

- `context;field=value`: Accept targets that have a `field` with `value` in their context.

#### Receive

- `context;field=value`: Accept targets that have a `field` with `value` in their context.