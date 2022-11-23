# FAQ
## Activate Slash Commands
1. Add the bot to your guild by selecting the following scopes and permissions:

![image](https://user-images.githubusercontent.com/58393346/202989949-03aee057-c6a2-4ea3-82c5-3ce3f73796e8.png)

2. Add `discordAppID`, `discordAppCmdGuilds` to your config file.
```jsonc
{
  "discordToken": "Your Discord Bot Token",
  "discordAppID": 1234567890,  //Your Discord App ID
  "discordAppCmdGuilds": [123456789123456789],
  ...
}
```
> **Note**  
> * `discordAppID`: You can find your application ID [here](https://discord.com/developers/applications).
> * `discordAppCmdGuilds`: Add the guild ID to use slash commands.


3. Restart Mulgyeol MK Bot.