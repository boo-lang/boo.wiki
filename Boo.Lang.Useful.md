Added by dholton dholton,

**A todo/wish list for stuff to include in Boo.Lang.Useful.dll - a library of helper classes and functions for boo users**.

All the code in Boo.Lang.Useful would be in boo, not C#.

[Useful things about Boo](https://github.com/bamboo/boo/wiki/Useful-things-about-Boo) contains documentation on members present in the assembly.
### Boo.Lang.Useful.Attributes
* [AsyncMethodAttribute](https://github.com/bamboo/boo/wiki/AsyncMethodAttribute)
* [DisposableAttribute](https://github.com/bamboo/boo/wiki/DisposableAttribute)
* [SingletonAttribute](https://github.com/bamboo/boo/wiki/SingletonAttribute)
* Implements? - delegates implementation of an interface to a class field instance.

### Boo.Lang.Useful.Macros
* [fireAndForget](https://github.com/bamboo/boo/wiki/fireAndForget) - used to asynchronously invoke a method without having to worry to call EndMethod to clean up the asynchronous call.
* [performTransaction](https://github.com/bamboo/boo/blob/4c974c7c07f8c855e54a11c992a71e1a69b33d14/examples/macros/PerformTransaction) - in the examples folder
* [timeIt](https://github.com/bamboo/boo/wiki/timeIt) - used to time how long a section of code takes.
* [with](https://github.com/bamboo/boo/tree/4c974c7c07f8c855e54a11c992a71e1a69b33d14/examples/macros/With) - in the examples folder included with boo

### Compiler Steps & Pipelines
* [Doc step](http://jira.codehaus.org/browse/BOO-72) - generates XML documentation from the docstrings in your boo code, which can be used by NDoc to generate HTML documentation.
* Macro helper scripts - Anything that could help developers creating boo macros/attributes would be nice. See for example the script at the bottom of [Compiler Steps](https://github.com/bamboo/boo/wiki/Compiler-Steps), it shows how the AST is transformed after each step, in XML or boo form.
* [Style checker](https://github.com/bamboo/boo/tree/master/examples/pipeline/StyleChecker) - there's a sample pipeline in the examples folder that checks the style of your boo code (like prefixing private fields with an underscore, for example)
* [AutoImport](https://github.com/bamboo/boo/tree/master/examples/pipeline/AutoImport) - in the examples folder

### Helper Classes
* [Set Class](http://jira.codehaus.org/browse/BOO-296) - needs to be recoded in boo instead of C#
* Boo.Dynamic? - See the bottom of the [Duck Typing](https://github.com/bamboo/boo/wiki/Duck-Typing) page for examples of python-like and other dynamic IQuackFu-based classes we could create.