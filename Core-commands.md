### shutdown: Turn the bot off
    Botmaster required

### ping:
    Ping/pong test

### info:
    Bot info

### status <Message>:
    Botmaster required
    Set the bot's "Playing" status to Message

### blocklist <User> [blocklist=True]:
    Aliases = bl, block
    Botmaster required
    Add or remove User to/from the bot's blocklist
    Invoking with blocklist equal to false will remove User from blocklist, all true values will add User to the blocklist

### logs [edits | deletes | channel]:
    MUST HAVE DISCORD ADMINISTRATOR PERMISSION
    Invoke without arguments to display current server's settings

    channel <Channel>:
        MUST HAVE DISCORD ADMINISTRATOR PERMISSION
        Set the message logging channel to Channel (TextChannel)

    edits <Enabled>:
        MUST HAVE DISCORD ADMINISTRATOR PERMISSION
        Set logging message edits to the logs channel to Enabled

    deletes <Enabled>:
        MUST HAVE DISCORD ADMINISTRATOR PERMISSION
        Set logging message deletes to the logs channel to Enabled

### ghosts [enabled=True]:
    MUST HAVE DISCORD ADMINISTRATOR PERMISSION
    Set reporting of ghost pings (A message containing the mention of a user was deleted) on your server.

### whois [Member]:
    Displays basic information about a member, including their join date, roles, and avatar.
    Invoke without arguments to display information about yourself.