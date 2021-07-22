# Overview

`dbgOut` is pretty handy, but if you need to check on the value of a property, dbgOut cannot directly evaluate it.  Instead you need to use a stack operation:
```
exprPush {{ agent.prop.statusText.value }}
dbgStack
```



# `dbgOut`

# `dbgStack`
