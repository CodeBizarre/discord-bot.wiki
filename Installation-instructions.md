# WARNING!
This bot **REQUIRES** the Members privileged intent, if you are not sure how to ensure this is enabled, please check [here](https://discordpy.readthedocs.io/en/latest/intents.html#privileged-intents).

# Executable installs
### This process should be approximately the same on each major platform.
***
1. Download the latest package for your platform from [the releases page](https://github.com/CodeBizarre/discord-bot/releases)
2. Unzip the folder to a directory of your choosing
3. Edit the config.json file located in the config folder to your desire
    - Ensure that a proper token is included in the config file
4. Remove any unwanted plugins from the plugins folder
5. Run the provided executable, either directly or from a shell

# Manual install
1. Ensure you have at least Python 3.8 installed (3.9 is not currently supported)
2. Obtain your desired version of the bot:
    * The latest stable or beta source [release](https://github.com/CodeBizarre/discord-bot/releases)
    * The latest source via git clone or direct download from the repository
3. Extract into a desired folder
    * It is **highly** recommended to create a virtual environment for the bot
4. Install the dependencies using `pip install -r requirements.txt`
5. Install the package as editable with `pip install -e .`
6. Make any desired changes to the config.json located in the config folder
    * Ensure that a proper token is included in the config file
7. Remove any unwanted plugins from the plugins folder
8. Run main.py
