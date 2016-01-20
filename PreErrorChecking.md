Added by Bot Buider

**In this compiler step, basic syntax errors are checked.**

It checks that:
* *Fields And Properties, Fields And Properties, [Methods](/Functions), [Functions](/Functions), [Events](/Events), [Interfaces](/Interfaces), [Callables](/Callable-Types), and [Classes](/Classes) don't begin with "__", ""get", "set_", "add_", "remove_", or "raise_". These are used internally and using them will throw a ReservedPrefix exception.
* *Fields And Properties, [Interfaces](/Interfaces), and [Callables](/Callable-Types) don't have abstract modifiers.
* *Fields And Properties, [Methods](/Functions), [Functions](/Functions), [Interfaces](/Interfaces), and [Callables](/Callable-Types) don't have transient modifiers.
* *[Destructors](/Functions) don't have modifiers or parameters.
* *[Constructors](/Functions) don't have modifiers or return types
* *[Destructors](/Functions) don't have return types

It also warns you when you attempt to use an assign "=" rather than a comparison "==" in a conditional.