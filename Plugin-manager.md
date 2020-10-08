## Load, unload, and manage plugins on a per-server basis

### plugins [load | unload | enable | disable]:
    Aliases = pl, cogs
    Invoke without arguments to display currently loaded plugins

    load <Name>:
        Botmaster required
        Load the plugin Name (Do not include the .py extension)

    unload <Name>:
        Botmaster required
        Unload the plugin Name (Do not include the .py extension)

    reload <Name>:
        Botmaster required
        Shorthand for running `plugins unload Name` followed by `plugins load Name`

    enable <Name>:
        Server administrator permission required
        Enable the plugin Name on your server (Name will be the same as it displays in the loaded plugins list)

    disable <Name>:
        Server administrator permission required
        Disable the plugin Name on your server (Name will be the same as it displays in the loaded plugins list)