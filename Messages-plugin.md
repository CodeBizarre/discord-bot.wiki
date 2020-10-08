## Move, crosspost and purge messages

### crosspost <Message> <Target>:
    Aliases = xpost, x-post
    Must be message OP or have manage messages permission
    Cross-post a Message to Target channel

### move <Message> <Target>:
    Aliases = mv, ->
    Must be message OP or have manage messages permission
    Move a Message to Target channel

### purge [self | bot | all | member | role]:
    Aliases = clear
    Purge messages

    self <Count>:
        Aliases = me
        purge messages from yourself within the last Count messages

    bot <Count>:
        Manage messages permission required
        purge messages from the bot within the last Count messages

    all <Count>:
        Aliases = everyone
        Manage messages permission required
        purge all of the last <Count> messages

    member <Target> <Count>:
        Aliases = user, target
        Manage messages permission required
        purge messages from Target within the last Count messages

    role <Role> <Count>:
        Aliases = group
        Manage messages permission required
        purge messages from Role within the last Count messages