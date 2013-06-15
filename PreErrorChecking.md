Added by Bot Buider

**In this compiler step, basic syntax errors are checked.**

It checks that:
* *Fields And Properties, Fields And Properties, [Methods](https://github.com/bamboo/boo/wiki/Functions), [Functions](https://github.com/bamboo/boo/wiki/Functions), [Events](https://github.com/bamboo/boo/wiki/Events), [Interfaces](https://github.com/bamboo/boo/wiki/Interfaces), [Callables](https://github.com/bamboo/boo/wiki/Callable-Types), and [Classes](https://github.com/bamboo/boo/wiki/Classes) don't begin with "__", ""get", "set_", "add_", "remove_", or "raise_". These are used internally and using them will throw a ReservedPrefix exception.
* *Fields And Properties, [Interfaces](https://github.com/bamboo/boo/wiki/Interfaces), and [Callables](https://github.com/bamboo/boo/wiki/Callable-Types) don't have abstract modifiers.
* *Fields And Properties, [Methods](https://github.com/bamboo/boo/wiki/Functions), [Functions](https://github.com/bamboo/boo/wiki/Functions), [Interfaces](https://github.com/bamboo/boo/wiki/Interfaces), and [Callables](https://github.com/bamboo/boo/wiki/Callable-Types) don't have transient modifiers.
* *[Destructors](https://github.com/bamboo/boo/wiki/Functions) don't have modifiers or parameters.
* *[Constructors](https://github.com/bamboo/boo/wiki/Functions) don't have modifiers or return types
* *[Destructors](https://github.com/bamboo/boo/wiki/Functions) don't have return types

It also warns you when you attempt to use an assign "=" rather than a comparison "==" in a conditional.