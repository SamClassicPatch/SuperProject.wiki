> These commands are available to all clients on a server (even the ones without the patch) and they are executed by sending chat messages with a command prefix set into `ser_strCommandPrefix` by the server.

> By default, the chat command prefix is `!`.

# Everyone
- `!map` - Displays name of the current level and its world file.
- `!login <password>` - Authorize as a server administrator using the password from `ser_strAdminPassword` or an operator using the password from `ser_strOperatorPassword`.

# Admins only
- `!log [index]` - Display log of all clients (or a specific one) that have ever joined the server by their client identity index. These indices are used in other commands.
- `!ban <index> [time]` - Ban all clients under some identity index for a specific amount of time. Time set to less than `0` sets an indefinite time.
  - Example: `!ban 1 3600` - Bans all clients under the second identity index for 1 hour.
- `!mute <index> [time]` - Mute all clients under some identity index for a specific amount of time. Time set to less than `0` sets an indefinite time.
  - Example: `!mute 2` - Mutes clients under the third identity index for 5 minutes.
- `!kick <index> [reason]` - Kick all clients under some identity index with an optional reason.
  - Example: `!kick 1 You are a headless freak!` - Kicks all clients under the second identity index with a reason.

# Operators only
- `!rcon <command>` - Execute any console commands on the server side, as if they're directly entered by the server client.
  - Example: `!rcon Quit()` - Remotely shuts down dedicated server.
- `!save [filename]` - Save the game on the dedicated server's computer under the `SaveGame/Network` directory. If filename is left empty, it defaults to `RemoteSave`.
