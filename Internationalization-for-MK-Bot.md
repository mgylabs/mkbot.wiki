# Preparing a command for translation
* Python files: [discord controllers](https://github.com/mgylabs/mkbot/tree/main/src/bot/core/controllers/discord)

## Python files
If there is a method or variable that works with a raw string, for instance:
```python
def hello():
    return "Hello World!"
```
Or:
```python
hello = "Hello World!"
```

You can mark that content for translation with:
```python
from mgylabs.i18n import __

def hello():
    return __("Hello World!")
```
Or:
```python
from mgylabs.i18n import __

hello = __("Hello World!")
```

Be careful when translating strings at the class static variable or module level because **these are only evaluated once at class or module load time.** For example:
```python
from mgylabs.i18n import __

class Clock(commands.Cog):
    clock_group = app_commands.Group(name="clock", description=__("Shows live world clock"))
    clock_updater_running = False

    def __init__(self, bot):
        self.bot: commands.Bot = bot
```

This is translated when the class loads and results in the content always being in the default locale. In this case, you can use lazy translation. Consider this instead:
```python
from mgylabs.i18n import _L

class Clock(commands.Cog):
    clock_group = app_commands.Group(name="clock", description=_L("Shows live world clock"))
    clock_updater_running = False

    def __init__(self, bot):
        self.bot: commands.Bot = bot
```

# Working with special content
## String Interpolation
* In Python:
```python
__("Hello %s") % "Mike"
__("Hello %(name)s") % {"name": "Mike"}

__("Hello {0}").format("Mike")
__("Hello {name}").format(name="Mike")
```

# Updating the PO files with the new content
Now that the new content is marked for translation, run this command to update the `locales/mkbot.pot` files:
##### Windows
```bash
.\scripts\gettext.bat
```
##### Linux
```bash
./scripts/gettext.sh
```
This command updates the `locales/mkbot.pot` file with the newly externalized strings and removes any unused strings. Once the changes are on the default branch, [Crowdin](https://crowdin.com/project/mkbot) picks them up and presents them for translation.

You don’t need to check in any changes to the `locales/[language]/mkbot.po` files. They are updated automatically when translations from Crowdin are merged.

If there are merge conflicts in the `mkbot.pot` file, you can delete the file and regenerate it using the same command.

Also, After pulling the latest changes from main branch, if you want to apply the translation changes when debugging, run below command.
##### Windows
```bash
.\scripts\gettext.bat compile
```
##### Linux
```bash
./scripts/gettext.sh compile
```