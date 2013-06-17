Added by dholton dholton

This page notes some differences between C# and boo.
### C# to Boo Converter

The easiest way to see how code in boo differs from C# is to use the C# to boo converter included in the [Boo AddIn For SharpDevelop](http://boo.codehaus.org/Boo+AddIn+For+SharpDevelop).

The converter is also accessible online via a webform here: http://developer.sharpdevelop.net/codeconvert.net

While viewing a C# file in SharpDevelop, you can select from the menu: Tools -> Convert C# to boo. Or you can convert an entire C# project at once by right-clicking on the project icon and selecting: Convert -> C# to boo. Note, however, the converter is still new and in development.

The converter will convert C# to legal boo code, but it will not show you the simplest way to write that code. For example, instead of "System.Console.WriteLine ![error](http://docs.codehaus.org/s/en_GB/3278/15/_/images/icons/emoticons/error.png) ", in boo you can simply say "print x". And many times the type will be declared "x as int" when it is unnecessary since the type can be inferred by the boo compiler: "x = 3" or "m = MyClass()".
### C# vs. Boo Syntax Examples

Here is a table noting some diffences between C# and boo, based on this table from the [Nemerle ](http://www.nemerle.org/About) programming language site. See also the [C# language specification](http://docs.go-mono.com/index.aspx?tlink=root:/ecmaspec).

**Expressions**
<table>
<tr> <th> C# </th> <th> Boo </th> <th> Remarks </th> </tr>
<tr><td>
```
int x = 3;
string y = "foo";
FooBarQux fbq = make_fbq ();
```
</td>
<td>
```boo
x = 3
y = "foo"
fbq = make_fbq()
```
</td>
<td> Types are inferred, no semicolons needed </td> </tr>
<tr><td>
```
expr_1 = expr_2 = expr_3;
```
</td>
<td>
```boo
expr_1 = expr_2 = expr_3
```
</td></tr>
<tr><td>
```
Class c = new Class (params);
```
</td>
<td>
```boo
c = Class(params)
```
</td>
<td> No "new" keyword required </td> </tr>
<tr><td>
```
Class[] c = new Class [size]
```
</td>
<td>
```boo
c = array(Class, size)
```
</td>
<td> See 	
<a href="https://github.com/bamboo/boo/wiki/Language-Guide:-Lists-and-Arrays"> Lists and Arrays </td> </tr>
<tr>
<td>
```
GenericClass<int> c = new GenericClass<int>();
```
</td>
<td>
```boo
c = GenericClass[of int]()
```
</td>
<td> See <a href="http://boo.codehaus.org/Generics"> Generics </td> </tr>
<tr><td>
```
Type[] l = new Type[] { expr_1, expr_1,
                      ..., expr_n }
```
</td>
<td>
```boo
l = (expr_1, expr_1,
       ..., expr_n)
```
</td>
<td> Types are inferred when you use arrays </td></tr>
<tr><td>
```
if (cond) return foo;
do_something ();
return bar;
```
</td>
<td>
```boo
if cond:
    return foo
//You can also say:
return foo if cond
do_something()
return bar
```
</td></tr>
<tr><td>
```
if (cond) answer = 42;
```
</td>
<td>
```boo
if cond:
    answer = 42
//or
answer = 42 if cond
```
</td></tr>
<tr><td>
```
if (!cond) answer = 42;
```
</td>
<td>
```boo
answer = 42 if not cond
```
</td></tr>
<tr><td>
```
try ...
catch (FooException e) { ... }
catch (BarException e) { ... }
```
</td>
<td>
```boo
try:
    ...
except e as FooException:
    ...
except e as BarException:
    ...
```
</td></tr>
<tr><td>
```
try { foo (); bar (); }
catch (Exception e) { baz (); }
finally { qux (); }
```
</td>
<td>
```boo
try:
    foo()
    bar()
except e:
    baz()
ensure:
    qux()
```
</td></tr>
<tr><td>
```
throw new System.ArgumentException ("foo");
```
</td>
<td>
```boo
raise System.ArgumentException("foo")
```
</td>
<td> Use "raise" to generate an exception. </td> </tr>
<tr><td>
```
type t = ((type) expr)
```
</td>
<td>
```boo
t = expr cast type
//or
//null if cast fails:
t = expr as type
```
</td>
<td> See <a href="http://boo.codehaus.org/Casting+Types"> Casting Types </td> </tr>
<tr><td>
```
using System.Windows.Forms;
Button button = control as Button;
if (button != null) ...
else ...
```
</td>
<td>
```boo
import System.Windows.Forms
button = control as Button
if button != null:
    ...
else:
    ...
```
</td></tr>
<tr><td>
```
using System;
using SWF = System.Windows.Forms;
using System.Xml;
...
Console.WriteLine ("foo");
SWF.Form x = new SWF.Form ();
XmlDocument doc = new XmlDocument ();
```
</td>
<td>
```boo
import System
import System.Windows.Forms as SWF
import System.Xml

print "foo"
x = SWF.Form()
doc = XmlDocument()
```
</td>
<td> You can create aliases for namespaces.
<br><br> Also use print instead of console.writeline. </td> </tr>
<tr><td>
```
x++;
++x;
```
</td>
<td>
```boo
x++
++x
```
</td></tr>
<tr><td>
```
readonly int X = 2;
const int Y = 3;
```
</td>
<td>
```boo
final X = 2
static final Y = 3
```
</td>
<td> Read-only and constant fields. </td></tr>
</table>



**Type definitions**

<table>
<tr> <th> C# </th> <th> Boo </th> <th> Remarks </th> </tr>
<tr><td>
```
static int foo (int x, string y)
{ ... }
```
</td>
<td>
```boo
static def foo(x as int, y as string) as int:
    ...
```
</td>
<td> Use "def" for methods and functions.
<br><br>Types are declared with the "as" keyword like VB. </td> </tr>
<tr><td>
```
class Foo : Bar {
public Foo (int x) : base (x) { ... }
}
```
</td>
<td>
```boo
class Foo (Bar):
    def constructor(x as int):
        super(x)
        ...
```
</td>
<td> Illustrates a class with a superclass and a constructor </td> </tr>
<tr>
<td>
```
class Foo {
int x;
}
```
</td>
<td>
```boo
class Foo:
    x as int
```
</td>
<td> a class with a field </td> </tr>
<tr>
<td>
```
class Foo {
readonly int x;
}
```
</td>
<td>
```boo
class Foo:
    final x as int
```
</td>
<td> or else a "const" keyword may be added to boo </td> </tr>
<tr>
<td>
```
class C : I1, I2 {
void I1.m () { ... }
void I2.m () { ... }
}
```
</td>
<td>
```boo
class C (I1, I2):
    def I1.m():
        ...
    def I2.m():
        ...
```
</td>
<td> Implementing two interfaces that have

the same named method. </td> </tr>
<tr>
<td>
```
using System.Runtime.CompilerServices;
 class C {
public object this [int i] { ... }
[CSharp.IndexerName("MyItem")]
public int this [string name] { ... }
}
```
</td>
<td>
```boo
import System.Reflection

[DefaultMember("MyItem")]
class A:
	private _val = (1,2,3,4)

	MyItem(index as long) as int:
		get:
			return _val[index]
		set:
			_val[index] = value

a = A()
print a[2]
a[2] = 10
print a[2]
```
</td>
<td> Use the DefaultMember attribute. </td> </tr>
<tr>
<td>
```
char c = 'a';
```
</td>
<td>
```boo
c = char('a')
```
</td>
<td> char() builtin </td> </tr>
<tr>
<td>
```
float v = 1.0f;
```
</td>
<td>
```boo
f = 1.0f
//or
f as single = 1.0
```
</td>
<td> Uses "single" instead of "float" </td> </tr>
</table>


**Miscellaneous Differences and Similarities**

<table>
<tr> <th> C# </th> <th> Boo </th> <th> Remarks </th> </tr>
<tr>
<td>
```
// A comment.
/* A possibly multiline
comment. */
```
</td>
<td>
```boo
// A comment.
/* A possibly multiline
comment. */
# Another comment
```
</td>
<td> C++ style commenting plus Python # comments</td> </tr>
<tr>
<td>
```
@"foo\bar"
```
</td>
<td>
```boo
"""foo\bar"""
```
</td>
<td> Quoted string literals.
<br><br> Triple-quoted strings can span multiple lines, too.</td> </tr>
</table>
	
### Other Notes on Differences Between C# and Boo
These are some early notes from looking at the [C# language specification](http://docs.go-mono.com/index.aspx?tlink=root:/ecmaspec).  

**Assigning multiple variables at once**

In C#, you can assign a value to two variables at once like so:
```
int a, b = 1
```
In boo, however, "a, b" refers to a sequence. So you would instead use:
```boo
a = b = 1
```
Note also declaring the type is unnecessary because of boo's [Type Inference](http://boo.codehaus.org/Type+Inference).

Use "a, b" when unpacking multiple values. For example:
```boo
name = "First Last"
firstname, lastname = @/ /.Split(name)
print firstname, lastname
```
Also note in boo you can use the "print" statement instead of System.Console.WriteLine.

**Buffer overflow checking**

You can turn off overflow checking in boo like so:
```boo
try:
    checked:
        i = 100000
        i += 1000000000
        i += 1000000000
        i += 1000000000
except:
    print "did overflow i"

unchecked:
    j = 100000
    j += 1000000000
    j += 1000000000
    j += 1000000000
    print "didn't overflow j: $j"
```
**Variable number of parameters.**
```boo
static void F(params int[] args) {
      Console.WriteLine("# of arguments: {0}", args.Length);
      for (int i = 0; i < args.Length; i++)
      Console.WriteLine("\targs[{0}] = {1}", i, args[i]);
   }
```
Boo uses syntax similar to python:
```boo
def F(*args as (int)):
    print "# of arguments: $(len(args))"
    for arg in args:
        print arg
```
**By reference and output parameters.**

In C# you can pass types to functions by reference using "ref" or "out" keywords.
```
static void Swap(ref int a, ref int b) {
      int t = a;
      a = b;
      b = t;
   }
   ....
     Swap(ref x, ref y);
```
Boo supports the "ref" keyword, too, but not "out", which is unnecessary in boo.
```boo
def Swap(ref a as int, ref b as int):
      t = a
      a = b
      b = t
x = 1
y = 2
Swap(x,y)
```
Note though that in this particular sample, you can swap two values more easily like so:
```boo
x = 1
y = 2

x, y = y, x
print x, y //-> 2 1
```
As a more general alternative to by reference parameters, in boo you can also return multiple values from a function instead:
```boo
def Swap(a as int, b as int):
    return b, a

a, b = Swap(a, b)
```
### Things in C# but not Boo
**do..while loop**

Boo doesn't have do..while or do..until loops like C# or VB.NET.

You can emulate them with "while true" loops.

**unsafe code**
```boo
static void WriteLocations(byte[] arr) {
      unsafe {
         fixed (byte* pArray = arr) {
            byte* pElem = pArray;
            for (int i = 0; i < arr.Length; i++) {
               byte value = *pElem;
               Console.WriteLine("arr[{0}] at 0x{1:X} is {2}",
               i, (uint)pElem, value);
               pElem++;
            }
         }
      }
   }
```
