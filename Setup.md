# Prerequisites
This guide assumes you have the following already successfully set up and working:
- NodeJS
- MySQL
- Houdini (AS2 branch)

# Instructions

## Step 1 - Install the packages
Run `npm i` to install all the required packages.

## Step 2 - Copy the example config
Copy `config.example.json` to `config.json`

## Step 3 - Create a Discord application
Create a Discord application. Head over to the [Discord Developer Portal](https://discordapp.com/developers/applications/), hit "New Application" and give it a name.

## Step 4 - Fill in the required config values
Open up `config.json` in your favourite text editor. And fill in the appropriate values. **If you do not see a config option listed below, it means it is not required and you should leave it blank at this stage.**
- `port` This is the port that this program will run on. Make sure the port you choose is not in use by anything. The default value is `80`.
- `host` This is the hostname that the program will run on. If you're gonna have it run on a subdomain or something, this is the place to specify that. For example, `http://create.example.com`
- `playHost` This is the hostname that the Houdini play instance runs on. For example, `http://play.example.com`
- `discordClient.id` This is the Discord application ID. You can find this on the application page for the Discord app you created in Step 3. Copy "Client ID" and paste that here.
- `discordClient.secret` Similar to the Client ID, copy the "Client Secret" on the same page. **This is basically your applications password, so keep it safe!**
- `mysql.host` This is the hostname that Houdini's MySQL database is located on. The default value is `localhost`.
- `mysql.port` This is the port that Houdini's MySQL database is located on. The default value is `3306`.
- `mysql.user` This is the username that the program should use to access the Houdini database running on the MySQL instance. The default value is `root`.
- `mysql.password` This is the password for the MySQL user specified above. The default value is empty.
- `mysql.database` This is the database name that Houdini uses. The default value is `Houdini`.
- `account.allowedCharsRegex` This is the regex for the characters that the user is allowed to use in their Penguin Name. The default value is `[A-Za-z0-9 ]`

## Step 5 - Configure Discord Server auto-join (Optional)
This is an optional feature that can be configured. This feature will make the user automatically join a specific Discord server when they create a new Penguin. This requires some extra setup steps beforehand.

### Step 5.1 - Add a bot to your Discord application
On the same application that you created and used earlier for this program, head over to it's application page in the [Discord Developer Portal](https://discordapp.com/developers/applications/) and go to the "Bot" tab on the sidebar. Press the "Add Bot" button next to the Build-A-Bot title and confirm the popup.

### Step 5.2 - Add the bot to the Discord Server you want users to automatically join
For the bot to be able to add users to a Discord Server, it actually needs to be in said Discord Server. Grab the following link and replace `CLIENTID` with the applications Client ID (found on the applications General Information tab) `https://discordapp.com/oauth2/authorize?scope=bot&permissions=1&client_id=CLIENTID` Once you replaced `CLIENTID` with your bots Client ID, navigate to the link and add the bot to the server you want. Make sure you allow the bot to "Create Instant Invite". Make sure you own the server you want to add it to or have the Manage Server permission.

### Step 5.3 - Give the bot permissions
The link you used earlier should have automatically given the bot a role which allows it to create Instant Invites. If you did that then you're all good. If you did not, make sure it has permissions to do so. The bot can only add users to the server if it has permissions to actually do so (Create Instant Invite allows users to generate invite links to add other members).

### Step 5.4 - Fill in the rest of the config
- `extras.autoJoin` Set this to true to enable the feature.
- `discordClient.botToken` Set this to the bots token. This can be found on the applications page under the bot tab. **This is effectively your bots password. Keep this safe!**
- `discordClient.serverID` Set this to the ID of the server you want users to be automatically added to. If you don't know how to do this, check out [this guide](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-).

## Step 6 - Initialize the tables
Run `npm run init` if you're using the program for the first time. This will generate the required tables in the database for the program to run. Make sure you filled out the config file first!

## Step 7 - Run the program
And you're done! Use `npm run main` to run the program from now on! I recommend using a program like forever or pm2 to  automatically restart the program in case a drop in the connection to the MySQL server occurs or in case of an unhandled error. Penguin IDs and their associated Discord User IDs will be stored in the `discord_penguins` table in the database. Here are a list of accessible pages:
- `/create` - Create a new penguin.
- `/forgot` - Reset your password.

A bot to integrate Houdini into Discord (e.g. account lookups and more) is currently in the works. You can find that [here](https://github.com/PikaDude/Rookie).