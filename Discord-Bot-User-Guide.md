# Frequently Asked Questions (FAQ)
## Activate Slash Commands
1. Add the bot to your guild by selecting the following scopes and permissions:

![image](https://user-images.githubusercontent.com/58393346/202989949-03aee057-c6a2-4ea3-82c5-3ce3f73796e8.png)

2. Add `discordAppCmdGuilds` to your config file.
```jsonc
{
  "discordToken": "Your Discord Bot Token",
  "discordAppCmdGuilds": [123456789123456789],
  ...
}
```
> **Note**  
> `discordAppCmdGuilds`: Add the guild ID to use slash commands.

3. Restart Mulgyeol MK Bot.


## Get Beta Updates
* Add `betaUpdate` to `true` in your config file.
```jsonc
{
  "betaUpdate": true,
  ...
}
```