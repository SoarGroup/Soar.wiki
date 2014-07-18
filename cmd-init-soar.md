#summary init-soar command documentation
# init-soar

Empties working memory and resets run-time statistics.

## Synopsis

        init-soar

### Default Aliases

<table>
  <tr><td>`init`</td><td>`init-soar`</td></tr>
  <tr><td>`is`</td><td>`init-soar`</td></tr>
</table>

## Description

The init-soar command initializes Soar. It removes all elements from working
memory, wiping out the goal stack, and resets all runtime statistics. The
firing counts for all productions are reset to zero. The init-soar command
allows a Soar program that has been halted to be reset and start its execution
from the beginning.

init-soar does not remove any productions from production memory; to do this,
use the [excise](cmd_excise) command. Note however, that all
justifications will be removed because they will no longer be supported.

## See Also

[excise](cmd_excise)
