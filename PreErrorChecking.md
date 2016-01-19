Added by Bot Buider

**In this compiler step, basic syntax errors are checked.**

It checks that:
* *Fields And Properties, Fields And Properties, [Methods](wiki/Functions), [Functions](wiki/Functions), [Events](wiki/Events), [Interfaces](wiki/Interfaces), [Callables](wiki/Callable-Types), and [Classes](wiki/Classes) don't begin with "__", ""get", "set_", "add_", "remove_", or "raise_". These are used internally and using them will throw a ReservedPrefix exception.
* *Fields And Properties, [Interfaces](wiki/Interfaces), and [Callables](wiki/Callable-Types) don't have abstract modifiers.
* *Fields And Properties, [Methods](wiki/Functions), [Functions](wiki/Functions), [Interfaces](wiki/Interfaces), and [Callables](wiki/Callable-Types) don't have transient modifiers.
* *[Destructors](wiki/Functions) don't have modifiers or parameters.
* *[Constructors](wiki/Functions) don't have modifiers or return types
* *[Destructors](wiki/Functions) don't have return types

It also warns you when you attempt to use an assign "=" rather than a comparison "==" in a conditional.