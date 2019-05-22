Considering a different format for the module.  Instead of an overarching class within one module, perhaps break each OS into a different module, then import module as oswrap (or something) within the main script, so that each class/module contains all the functions/methods needed to implement on that OS.

EX: 
netset_linux.py # module for linux
netset_win10.py # module for win10

in main script:
OS = < os detection - output in expected format (i.e. linux, win10) >
import "netset_{}".format(OS)

may need to use __import__ to get the variable import name.
i.e.
```
var = "datetime"
module = __import__(var)
```