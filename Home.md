Welcome to the chisel_problem wiki!



###`vim ~/.lldbinit`

###Add this content
```
#command script import sys
command script import /usr/local/opt/chisel/libexec/fblldb.py
#command script import /usr/local/opt/chisel/libexec/fbchisellldb.py
#command script import /path/to/fbchisellldb.py
```
