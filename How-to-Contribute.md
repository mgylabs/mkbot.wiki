# Contributing to Mulgyeol MK Bot
There are many ways to contribute to the MK Bot project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

After cloning and building the repo, check out the issues list. Issues labeled `help wanted` are good issues to submit a PR for. Issues labeled `good first issue` are great candidates to pick up if you are in the code for the first time. If you are contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue.

## Prerequisites
In order to download necessary tools, clone the repository, and install dependencies

You'll need the following tools:
* [Git](https://git-scm.com/)
* Python, at least version 3.7
* NSIS, at least version 3.06
* msbuild, at least version 16.5
* Visual Studio Code
* [FFmpeg](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-FFmpeg)
> Note! You need to install FFmpeg to use TTS voices.

## Build and Run
If you want to understand how MK Bot works or want to debug an issue, you'll want to get the source, build it, and run the tool locally.

### Getting the sources
First, fork the MK Bot repository so that you can make a pull request. Then, clone your fork locally:

```
git clone https://github.com/<<<your-github-account>>>/mulgyeol-mkbot.git
```
Occasionally you will want to merge changes in the upstream repository (the official code repo) with your fork.

```
cd mulgyeol-mkbot
git checkout master
git pull https://github.com/mgylabs/mulgyeol-mkbot.git master
```
Manage any merge conflicts, commit them, and then push them to your fork.

### Build
1. Enter the following a command in terminal.
```
cd mulgyeol-mkbot
.\scripts\venv.bat
```
2. Go into `vscode`, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> and select `build` to start the build task.

### Run
```
.\scripts\mkbot.bat
```
![docs/preview.png](https://github.com/mgylabs/mulgyeol-mkbot/blob/master/docs/preview.png)

### Debugging
#### Using VS Code
1. Enter the following commands in terminal.
```
.\scripts\venv.bat
.\scripts\prepare.bat
```
2. Edit `config.json`, `mgcert.json` at `src\data` directory.
- config.json

```json
{
  "discordToken": "Your Bot TOKEN",
  "kakaoToken": "Your KakaoTalk REST API Token",
  "__DEBUG_MODE__": true
}
```

- mgcert.json

```json
{
  "adminUsers": ["admin_username#0000"],
  "trustedUsers": ["trusted_username#0000"]
}
```
3. Open the vscode repository folder.
4. Choose the `Python: app.py` launch configuration from the launch dropdown in the Debug viewlet and press <kbd>F5</kbd>.

### Testing in Packaged Application
If your changes contain dependency changes, you should perform manual testing in packaged application as follows:

1. Go into `vscode`, type <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> and select `Test in Packaged Application` to manually test `app.exe`.
2. If there are errors caused by the dependency changes, you may need to add [hook files](https://github.com/mgylabs/mulgyeol-mkbot/tree/master/src/hooks). See, [Understanding PyInstaller Hooks](https://pyinstaller.readthedocs.io/en/stable/hooks.html) for details.

![image](https://gitlab.com/mgylabs/mulgyeol-mkbot/-/wikis/uploads/bcf46ab466dee50d8827cc10d468aaa1/image.png)

## Packaging
MK Bot can be packaged for the following platform: `win32-x64`
1. When [`build`](https://github.com/mgylabs/mulgyeol-mkbot/wiki/How-to-Contribute#build) task is complete, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> again and select `package`.
2. Run `package\MKBotSetup.exe` to install MK Bot.

## Reference
### Discord
*  [Discord API Docs](https://discordapp.com/developers/docs/intro)
*  [Discord Bot Examples](https://github.com/Rapptz/discord.py/tree/master/examples)
*  [discordpy Docs](https://discordpy.readthedocs.io/en/latest/index.html)
*  [discordapp.com](https://discordapp.com/developers/applications)
### Kakao
* [KakaoTalk API Docs](https://developers.kakao.com/docs/latest/ko/voice/rest-api)
### Python
* [cURL to Python](https://gosmcom.tistory.com/130)
### Pyinstaller
* [Understanding PyInstaller Hooks](https://pyinstaller.readthedocs.io/en/stable/hooks.html)