# Creating commands

Adding commands to the bot is very simple.

Create a new class, preferably inside the Commands folder. This class has to derive from Discord.Commands.ModuleBase.

```cs
using Discord.Commands;

namespace BotMyst.Commands
{
    public class Commands : ModuleBase
    {

    }
}
```

Inside this class you will place the code for your commands. Each class can support an unlimited amount of commands. Each command will is represented as a method. Not every method has to be a command.

You register commands using a few simple attributes.

```cs
using Discord.Commands;

namespace BotMyst.Commands
{
    public class Commands : ModuleBase
    {
        [Command ("my-command"), Summary ("Description of my command.")]
        [Alias ("mycommand", "my_command")]
        public async Task MyCommand (string parameter)
        {

        }
    }
}
```

**Command** - Marks the method as a command. The string parameter indicates the command name.

**Summary** - The summary of the command. It will be shown in the help command to better describe what the command does.

**Alias** - Alias names for the command. This example command can be executed by calling my-command, mycommand or my_command.