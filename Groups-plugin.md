## Create temporary private groups with a voice and text channel

### groups [create | invite | leave | kick]:
    Aliases = group, gr
    Invoke without arguments to view the groups you are currently a member of

    Note: All instances of <Group> name are CaSe SeNsItIvE!

    create <Name> <Description>:
        Aliases = c, cr, new
        Create a new group. <Name> must have no spaces or special characters, and <Description> may include any utf-8 symbols.

    invite <Target> <Group>:
        Aliases = inv, i, add, a
        Add <Target> member to your <Group>.

    leave <Group>:
        Aliases = l, exit
        Leave <Group>

    kick <Target>:
        Kick <Target> from the current group. This command MUST be ran in the text channel of the group you are intending to kick from, and ONLY the group leader can kick members.
