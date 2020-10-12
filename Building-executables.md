## Building executables

### Prerequisites
* System python least Python 3.7, 3.8 is recommended and 3.9 is not well tested.
* GNU Make is recommended but not required

### Instructions
* If using make:
    1. Obtain your desired version of the bot:
        * The latest stable or beta source [release](https://github.com/CodeBizarre/discord-bot/releases) OR
        * The latest [source](https://github.com/CodeBizarre/discord-bot/) via git clone or direct download from the repository
    2. Python must be accessible by `python` on Windows or `python3` on other systems
    3. From the src directory run `make package`
* If not using make:
    1. Follow the manual install [instructions](https://github.com/CodeBizarre/discord-bot/wiki/Installation-instructions) steps 1-5
    2. Install pyinstaller with `pip install pyinstaller`
    3. Move into the `discordbot` directory and run `pyinstaller --onefile discord-bot.spec`

Assuming no errors the binary will be placed in `src/discordbot/dist`, it is recommended to include a copy of the config folder with your distribution, also be sure to include a plugins folder with any desired plugins.
