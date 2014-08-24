This ASON represents a list of command objects.
```
object Command {
    @(Nameless(0, false)) // The first nameless parameter, and cannot be named 
    string name;
}

@(Case("Command.name == if"))
object IfStatement : Command {
    Expression condition;
    Command[] commands;
}
```

Example:
```
if 