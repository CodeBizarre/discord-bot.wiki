## Add user-assignable roles to servers

### role [add | remove | admin]:
    Aliases = roles
    Invoke without arguments to display list of assignable roles

    add <Name>:
        Aliases = a, get, give, +
        Give yourself the role Name from the assignable roles list

    remove <Name>:
        Aliases = r, lose, take, -
        Remove from yourself the role Name from the assignable roles list

    admin [add | remove | react | invokes]:
        Server administrator permission required
        Running the command without arguments will show all server roles, including command roles and react roles.

    admin add <Role> <Description>:
        Server administrator permission required
        Add or update <Role> on the command assignable roles list.

    admin remove <Role>:
        Server administrator permission required
        Remove <Role> from the comand assignable roles list.

    admin react [add | remove]:
        Aliases = reacts, reaction
        Server administrator permission required
        Running the command without arguments will display all current reaction roles.

    admin react add <Message> <Role> <Description>:
        Aliases = create
        Server administrator permission required
        Add a new reaction-based <Role> to <Message> with <Description>
        <Message> should be a Discord message link, it might not work otherwise
        This will start a very quick interaction where you react to a message from the bot to set the reaction

    admin react remove <Message> <Role>:
        Aliases = delete
        Server administrator permission required
        Remove a reaction-based <Role> from <Message>
        <Message> should be a Discord message link, it might not work otherwise

    admin invokes [Remove]:
        Server administrator permission required
        Set whether to remove invoke and response messages for adding/removing roles on your server