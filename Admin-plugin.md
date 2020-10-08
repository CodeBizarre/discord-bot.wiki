## Various administration features such as warn, mute, kick, ban, and more
**Note**: For commands requiring length and span arguments, span will be the unit of time where length is the amount of those units.
Valid Span(s) are: `second, seconds, minute, minutes, hour, hours, day, days, week, weeks, month, months, year, years`

### admin [log | role]:
    MUST HAVE SERVER ADMINISTRATOR PERMISSION
    Invoke without arguments to display current server settings

    log <Enabled> [Channel]:
        MUST HAVE SERVER ADMINISTRATOR PERMISSION
        Set whether to-channel logging is Enabled and set the log channel. If no channel is set the current channel will be used

    role <Role>:
        MUST HAVE SERVER ADMINISTRATOR PERMISSION
        Set the mute role that the mute/unmute commands will use

### warn <Target> <Length> <Span> [Reason]:
        Kick member permission required
        Warn Target for Length Span(s) for Reason

### warns <list | remove>:
        Aliases = find, lookup, member
        Base command to manage warns

### warns list [Target]:
        Aliases = find, lookup, member
        Invoke without arguments to view your own warns
        Display [Target]'s warns (Kick member permission required)

### warns remove <Target> <Number>:
        Aliases = delete, del
        Kick member permission required
        Remove warn <Number> from <Target>

### mute <Target> <Length> <Span> [Reason]:
        Kick member permission required
        Mute Target for Length Span(s) for Reason

### unmute <Target>:
        Kick member permission required
        Unmute Target early

### kick <Target> [Reason]:
        Kick member permission required
        Kick Target from the server for Reason

### softban <Target> <Purge> [Reason]:
        Aliases = sban
        Ban member permission required
        Softban (Ban then unban) Target from the server and delete their messages for Purge days for Reason

### tempban <Target> <Length> <Span> [Reason]:
        Aliases = tban
        Ban member permission required
        Temporarily ban Target for Length Span(s) for Reason

### ban <Target> [Purge] [Reason]:
        Ban member permission required
        Ban Target from the server and delete their messages for Purge days for Reason

### banid <ID> [Purge] [Reason]
        Ban member permission required
        Ban a user from the server by their user ID.