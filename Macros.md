Added by Bill Wood

**print**

print
```BOO
System.Console.WriteLine()
```
print <expr>
```BOO
System.Console.WriteLine(<expr>)
```
print <expr>, [... ,] <exprN>
```BOO
System.Console.Write(<expr>)
System.Console.Write(' ')
 ...
System.Console.WriteLine(<exprN>)
```
**assert**

assert <expr>
```BOO
unless (<expr>):
	raise Boo.AssertionFailedException('(<expr>)')
```
assert <expr>, <string>
```BOO
unless (<expr>):
	raise Boo.AssertionFailedException(<string>)
```
**using**

using:
<block>
```BOO
try:
	<block>
ensure:
	pass
```
using <object> [, ...]:
<block>
```BOO
try:
	<block>
ensure:
	if (__disposable__ = (<object> as System.IDisposable)):
		__disposable__.Dispose()
		__disposable__ = null
	 ...
```
using <object> = <expr> [, ...]:
<block>
```BOO
try:
	<object> = <expr>
	 ...
	<block>
ensure:
	if (__disposable__ = (<object> as System.IDisposable)):
		__disposable__.Dispose()
		__disposable__ = null
	 ...
```
using <expr> [, ...]:
<block>
```BOO
try:
	__using1__ = <expr>
	 ...
	<block>
ensure:
	if (__disposable__ = (__using1__ as System.IDisposable)):
		__disposable__.Dispose()
		__disposable__ = null
	 ...
```
**lock**

lock <expr> [, ...]:
<block>
```BOO
__monitor1__ = <expr>
System.Threading.Monitor.Enter(__monitor1__)
try:
	<block>
ensure:
	System.Threading.Monitor.Exit(__monitor1__)
```
**debug**

debug
```BOO
System.Diagnostics.Debug.WriteLine('<debug>')
```
debug <expr>
```BOO
System.Diagnostics.Debug.WriteLine(<expr>)
```
debug <expr>, [... ,] <exprN>
```BOO
System.Diagnostics.Debug.Write(<expr>)
System.Diagnostics.Debug.Write(' ')
 ...
System.Diagnostics.Debug.WriteLine(<exprN>)
```