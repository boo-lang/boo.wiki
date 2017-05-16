Boo supports the `async/await` pattern as implemented in C# 5.0.

Unlike C#, Boo does not implement `async` and `await` as keywords; instead it uses Boo's metaprogramming facilities.  A method can be marked as asynchronous by adding the `[AsyncAttribute]` attribute to it, while marking a closure as `async` and `await`ing a method call are done with metamethod invocations.  (All three of these metaprogramming features are found in `Boo.Lang.Extensions`, which the compiler automatically references by default, so for all intents and purposes they can be considered built-in by Boo developers.)

Examples:

**Async hello world:**

```
import System.Threading
import System.Threading.Tasks

[async] public static def F(a as string) as Task:
	await(Task.Factory.StartNew({ System.Console.WriteLine(a) }))

F('Hello, World!').Wait()
```

**Async closure:**

```
import System.Threading
import System.Threading.Tasks
import System

public def Foo(f as Func[of Task[of int]]):
    return f()

Console.WriteLine(TestCase.Foo(async({ return 14 })))
```

(Please note that these are examples of the syntax only, and not realistic uses of the feature.)

**Credits:**
Both [the feature implementation](https://github.com/dotnet/roslyn/tree/1faa2bad4e6b4fdc07717ffaeccc3ce47c2e03ad/src/Compilers/CSharp/Portable/Lowering/AsyncRewriter) and [the test suite](https://github.com/dotnet/roslyn/blob/master/src/Compilers/CSharp/Test/Emit/CodeGen/CodeGenAsyncTests.cs) were ported from Microsoft's official implementation in the Roslyn C# compiler by [Mason Wheeler,](https://github.com/masonwheeler) with significant assistance from Microsoft's [Jonathan Marolf](https://github.com/jmarolf) and [Neal Gafter](https://github.com/gafter).