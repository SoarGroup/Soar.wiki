## tcl

Enable TCL command line interface.

### Synopsis

```
tcl [on|off]
```

### Options

| **Option** | **Description** |
|:-----------|:----------------|
| `on` | Turn Tcl on |
| `off` | Turn Tcl off  |

### Description

The `tcl` command provides the ability to run Tcl code from any Soar command
line.  When the `on` parameter is given, all future Soar commands will be 
passed to the module for processing.  This allows the module to provide 
additional functionality.  Similarly, the off message will send the CLI 
library an `off` message that will cause it to unregister all relevant 
callback handlers and stop processing Soar commands.

If you'd like to have Tcl turned on automatically when Soar
launches, add the tcl on command to your settings.soar file in the main
Soar directory.  This activates the mode on initial launch, allowing you to
immediately source files that require that use tcl code.
