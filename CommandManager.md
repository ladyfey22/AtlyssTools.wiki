## Command Manager

The Command Manager is a tool that allows modders to easily register their own commands, allowing users to call them from chat. This is useful for creating commands that can be used to interact with the game in various ways.

Registering a new command is done by inheritting from the `Command` class and overriding the `Execute` method. This method is called when the command is called in chat.

```csharp
public abstract class Command
{
    public string Name { get; protected set; }
    public string Description { get; protected set; }
    public string[] Aliases { get; protected set; }

    public abstract bool Execute(ChatManager chatManager, string[] args);
    public abstract bool DisplayUsage(ChatManager chatManager);
}
```

All you need to do to register it is add the attribute `[CommandAttribute]` to the class.

Here's an example command that displays a message when called:
```csharp
[CommandAttribute]
public class AtlyssToolsCommand : Command
{
    public AtlyssToolsCommand()
    {
        Name = "atlysstools";
        Description = "Gets the AtlyssTools version";
        Aliases = new[] {"at"};
    }

    public override bool Execute(ChatManager chatManager, string[] args)
    {
        // do whatever you want here
        chatManager.SendMessage("AtlyssTools version: " + Plugin.Version);
        return true;
    }

    public override bool DisplayUsage(ChatManager chatManager)
    {
        // add some information about how to use the command
        chatManager.SendMessage("Usage: /atlysstools");
        return true;
    }
}
```

This command can be called in chat by typing `/atlysstools` or `/at`.
Usage is displayed when using the /help command.