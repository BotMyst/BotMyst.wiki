# BotMyst Configuration File

The file should be in the root of the project and named BotMystConfig.json.
This is how the configuration file should look like:
```json
{
    "token": "<your bot token here>",
    "dictionaryAppID": "<your dictionary app id here>",
    "dictionaryAppKey": "<your dictionary app key here>",
    "randomYouTubeToken": "<your random youtube token here>"
}
```

Make sure this file is in your gitignore as that information is sensitive.

To obtain the token you should create a new Discord bot on their page and get the token from there.

To obtain the dictionary keys you should go here: https://developer.oxforddictionaries.com and create a new application and get the app id and app key from there.

To obtain the random youtube token go here: https://randomyoutube.net/api