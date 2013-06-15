Added by dholton dholton

Converts things such as for loops.

For example, this code:
```boo
for item as System.Int32 in myarray:
        System.Console.WriteLine(item)
```
is transformed into this:
```boo
___iterator1 = myarray.GetEnumerator()
while ___iterator1.MoveNext():
        item = ___iterator1.get_Current()
        System.Console.WriteLine(item)
```