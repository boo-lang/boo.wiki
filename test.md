```boo
class MyInvalidArgumentException(System.Exception):
    def constructor(argument, message):
        super("Error: " + argument + " is not valid. " + message)
 
class SomeClass:
    def DangerousAction(i as int):
        if i < 10:
            raise MyInvalidArgumentException(i, "It must not be less than 10")
 
        // Continue with the method
 
try:
    c = SomeClass()
    c.DangerousAction(2)
except e as MyInvalidArgumentException:
    print("Error: " + e)
except e as AnotherTypeOfException:
    // handle it
```

```boo
class MyInvalidArgumentException(System.Exception):
    def constructor(argument, message):
        super("Error: " + argument + " is not valid. " + message)
 
class SomeClass:
    def DangerousAction(i as int):
        if i < 10:
            raise MyInvalidArgumentException(i, "It must not be less than 10")
 
        // Continue with the method
 
try:
    c = SomeClass()
    c.DangerousAction(2)
except e as MyInvalidArgumentException:
    print("Error: " + e)
except e as AnotherTypeOfException:
    // handle it
```