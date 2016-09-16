## visualize

Creates visualizations of Soar's memory systems or processing.

### Synopsis

```
visualize
```

### Options

| **Option** | **Description** |
|:-----------|:----------------|
| `-e, --enable, --on` | Enable semantic memory. |
| `-d, --disable, --off` | Disable semantic memory. |
| `-g, --get` | Print current parameter setting |
| `-s, --set` | Set parameter value |
| `-i, --init` | Reinitialize ALL memories |
| `-S, --stats` | Print statistic summary or specific statistic |
| `-t, --timers` | Print timer summary or specific statistic |
| `-a, --add` | Add concepts to semantic memory |
| `-r, --remove`| Remove concepts from semantic memory|
| `-q, --query`| Print concepts in semantic store matching some cue|
| `-h, --history`| Print activation history for some LTI|
| `-v, --viz` | Print semantic store in graphviz format |
| `-b, --backup` | Creates a backup of the semantic database on disk |

### Description

The `smem` command changes the behavior of and displays information
about semantic memory.  The command `watch --smem` displays additional
trace information for semantic memory not controlled by this command.

#### Printing

To print from semantic memory, the standard print command can be used, 
for example, to print a specific LTI:
`p @23`
To print the entire semantic store:
`p @`
Note that such print commands will honor the --depth parameter passed in.

### See Also

[explain](cmd_explain)
