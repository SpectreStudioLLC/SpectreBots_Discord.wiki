### This Repository will be used for hosting Discord bots written in python for Discord.py 1.51.

Guide to making your Discord Developer account to use these scripts.

**## How to Make a Discord Bot in the Developer Portal**

You can get started by heading to Discord’s Developer Portal. http://discordapp.com/developers/applications

* Create or login to a discord account.
* To create a new application, select _New Application_ in the top right.
* Next, you’ll be prompted to name your application. Select a name and click _Create_.
* Create a bot by selecting bot on the left hand side, then clicking _Add Bot_.

**Be sure to enable SERVER MEMBERS INTENT and PRESENCE INTENT.**

**## Adding a Bot to a server**

* Head back to the Developer Portal and select the OAuth2 page from the left-hand navigation.
* From this window, you’ll see the OAuth2 URL Generator.
* This tool generates an authorization URL that hits Discord’s OAuth2 API and authorizes API access using your application’s credentials.
* In this case, you’ll want to grant your application’s bot user access to Discord APIs using your application’s OAuth2 credentials.
* To do this, scroll down and select bot from the SCOPES options and Administrator from BOT PERMISSIONS
* Select Copy beside the URL that was generated for you, paste it into your browser, and select your guild from the dropdown options.


