Added by dholton dholton

### Here is a way to check what version of boo your script is running in.

Boo now has a BooVersion builtin:
```boo
print BooVersion //-> 0.5.6.1767
```
The old way to do that is to check the version of the Boo.Lang.dll assembly. We find the assembly by getting the Assembly property of the builtin List type contained in Boo.Lang.dll.
```boo
booversion = typeof(List).Assembly.GetName().Version
print booversion  //-> 0.5.4.1576
```
**Checking if BooVersion is higher than certain version**

To see if you are running in a specific version or higher, use code like this:
```boo
print BooVersion > System.Version(0,5,3)  //greater than boo 0.5.3
```
You can also see what version of .NET or Mono the runtime is using:
```boo
print typeof(List).Assembly.ImageRuntimeVersion //-> v1.1.4322
```