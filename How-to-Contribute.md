# Contributing to Mulgyeol MK Bot
There are many ways to contribute to the MK Bot project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

After cloning and building the repo, check out the issues list. Issues labeled `help wanted` are good issues to submit a PR for. Issues labeled `good first issue` are great candidates to pick up if you are in the code for the first time. If you are contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue.

## Prerequisites
In order to download necessary tools, clone the repository, and install dependencies

You'll need the following tools:
* [Git](https://git-scm.com/)
* Python, at least version 3.12
* [Poetry](https://python-poetry.org/docs/#installing-with-pipx)

> [!TIP]
> It is recommended to install `poetry` as follows.
> ```bash
> python -m pip install --user pipx
> python -m pipx ensurepath
>
> pipx install poetry
>```

* msbuild, at least version 16.5 (Optional)
* Visual Studio Code (Optional)
* [FFmpeg](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-FFmpeg) (Optional)

> [!Note]
> You need to install `FFmpeg` to use voice.

* Inno Setup, at least version 6.2 (Optional)

## Getting the sources
First, fork the MK Bot repository so that you can make a pull request. Then, clone your fork locally:

```
git clone https://github.com/<<<your-github-account>>>/mkbot.git
```
Occasionally you will want to merge changes in the upstream repository (the official mkbot repo) with your fork.

```
cd mkbot
git checkout main
git pull https://github.com/mgylabs/mkbot.git main
```
Manage any merge conflicts, commit them, and then push them to your fork.

## Build and Run
### Prerequisites
1. Enter the following commands in terminal.
##### Windows
```
.\scripts\dep.bat
.\scripts\prepare.bat
```
##### Linux
```
./scripts/dep.sh
./scripts/prepare.sh
```
2. Edit `config.json`, `mgcert.json` at `src\data` directory.
- config.json

```jsonc
{
  "discordToken": "Your Bot TOKEN",
}
```

- mgcert.json

```jsonc
{
  "adminUsers": ["admin_username#0000"],
  "trustedUsers": ["trusted_username#0000"]
}
```


### Discord Host
Enter the following a command in a terminal:
```bash
poetry run python mkbot.py
```

> [!TIP]
> To use `discord_host` that automatically reloads changes to Python files _**with using a debugger**_, see the [Debugging](How-to-Contribute#debugging) topic.

### Console + Discord Host

> [!IMPORTANT]  
> Console + Discord Host builds are only supported on `win32-x64`.

#### Build
1. Enter the following commands in terminal.
##### Windows
```
cd mkbot
.\scripts\dep.bat
```
2. Go into `vscode`, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> and select `build` to start the build task.

#### Run
##### Windows
```
.\scripts\mkbot.bat
```
![preview](https://user-images.githubusercontent.com/58393346/107910752-58c8c280-6f9e-11eb-969f-0b3c96f45221.png)

## Debugging

### Using VS Code Debugger

1. Open the vscode repository folder.
2. Choose the `Python: mkbot.py` launch configuration from the launch dropdown in the Debug viewlet and press <kbd>F5</kbd>.

<img width="40%" alt="image" src="https://github.com/user-attachments/assets/9e1bf0c7-a0c3-4f46-b9da-d66649a1d58f" />

> [!NOTE]
> Run `discord_host` with the above command, and when the python files in the `src` folder are changed, the `discord_host` is automatically restarted.

> [!TIP]
> To use `discord_host` that automatically reloads changes to Python files _**without using a debugger**_, enter the following command in the terminal:
> ```bash
> poetry run python mkbot.py
>```

## Unit Testing
Run the tests directly from a terminal by running `poetry run pytest` from the `mkbot` folder.

## Validate hook files

### Testing in Packaged Application
If your changes contain dependency changes, you should perform manual testing in packaged application as follows:

1. Go into `vscode`, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> and select `Test in Packaged Application` to manually test packaged application.
2. If there are errors caused by the dependency changes, you may need to add [hook files](https://github.com/mgylabs/mulgyeol-mkbot/tree/main/src/hooks). See, [Add hook files](#add-hook-files) for more details.

![image](https://user-images.githubusercontent.com/58393346/113543036-83d7a600-9620-11eb-8a0b-09832d2a6834.png)

### Add hook files
A hook file is a Python script, and can use all Python features. It can also import helper methods from `PyInstaller.utils.hooks` and useful variables from `PyInstaller.compat`.

The name of a hook file is `hook-full.import.name.py`, where _full.import.name_ is the fully-qualified name of an imported script or module. You can browse through the existing hooks in the `hooks` folder of the PyInstaller distribution folder and see the names of the packages for which hooks have been written. For example `hook-PyQt5.QtCore.py` is a hook file telling about hidden imports needed by the module `PyQt5.QtCore`. When your script contains `import PyQt5.QtCore` (or `from PyQt5 import QtCore`), Analysis notes that `hook-PyQt5.QtCore.py` exists, and will call it.

The hook files of the MK Bot project is located in [`src/hooks`](https://github.com/mgylabs/mulgyeol-mkbot/tree/main/src/hooks).

See, [Understanding PyInstaller Hooks](https://pyinstaller.readthedocs.io/en/stable/hooks.html) for more details.

### binaries
```python
from PyInstaller.utils.hooks import collect_dynamic_libs

binaries = collect_dynamic_libs('module_name')
```

### datas
```python
from PyInstaller.utils.hooks import collect_data_files

datas = collect_data_files('module_name')
```

### hiddenimports
```
hiddenimports = ['hidden_module_name']
```

## Packaging
MK Bot can be packaged for the following platform: `win32-x64`
1. When [`build`](https://github.com/mgylabs/mulgyeol-mkbot/wiki/How-to-Contribute#build) task is complete, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> and select `package`.
2. Run `MKBotSetup-Pre.exe` to install MK Bot.

> [!Note]
> If you install MK Bot manually, MK Bot will not auto-update when new builds are released so you will need to regularly build and install from source to receive all the latest fixes and improvements.

## Reference
### MK Bot Wiki
* [Internationalization for MK Bot](Internationalization-for-MK-Bot)
### Discord
* [Discord API Docs](https://discordapp.com/developers/docs/intro)
* [Discord Bot Examples](https://github.com/Rapptz/discord.py/tree/main/examples)
* [discordpy Docs](https://discordpy.readthedocs.io/en/latest/index.html)
* [discordapp.com](https://discordapp.com/developers/applications)
* [discord.py 2.0+ slash command info and examples](https://gist.github.com/AbstractUmbra/a9c188797ae194e592efe05fa129c57f)
### Kakao
* [KakaoTalk API Docs](https://developers.kakao.com/docs/latest/ko/voice/rest-api)
### Python
* [cURL to Python](https://gosmcom.tistory.com/130)
### Pyinstaller
* [Understanding PyInstaller Hooks](https://pyinstaller.readthedocs.io/en/stable/hooks.html)