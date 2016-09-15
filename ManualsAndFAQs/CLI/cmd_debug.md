## debug


### Synopsis

```
debug <sub-command>
```

### Description

Contains commands that provide access to Soar's internals.  Most users will not
need to access these commands.

### Sub-Commands

| **Command** | **Options** |
|:-----------|:-----------------|
| `port` |  |
| `symbols` |  |

### port 

Returns the port the kernel instance is listening on.

### symbols

The internal-symbols command prints information about the Soar symbol table.
Such information is typically only useful for users attempting to debug Soar by
locating memory leaks or examining I/O structure.

Example:

```
 soar> internal-symbols
 --- Symbolic Constants: ---
 operator
 accept
 evaluate-object
 problem-space
 sqrt
 interrupt
 mod
 goal
 io
 (...additional symbols deleted for brevity...)
 --- Integer Constants: ---
 --- Floating-Point Constants: ---
 --- Identifiers: ---
 --- Variables: ---
 <o>
 <sso>
 <to>
 <ss>
 <ts>
 <so>
 <sss>
```

