Added by dholton dholton

Calls an AbstractAstMacro's Expand method.

For example the print macro transforms this code:
```boo
print item
```
into this:
```boo
System.Console.WriteLine(item)
```