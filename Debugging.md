This page describes useful debugging techniques when working on the core software.

If you are working with the API on external packages, you should use [package debugging techniques](https://nionswift.readthedocs.io/en/latest/api/plugins.html?debugging#debugging).

## Use Traceback

If you're running Nion Swift and you want to see how the user interface reaches a bit of code, insert the following thunk of Python into the source code, run the application, and exercise the user interface to reach the code. This code will print a stack trace of how execution reached that point in the code.

```
import traceback
traceback.print_stack()
```

You can also use this technique when running unit tests.
