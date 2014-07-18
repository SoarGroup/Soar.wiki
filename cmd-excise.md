#summary excise command documentation
# excise

Delete Soar productions from production memory.

## Synopsis

        excise production_name
        excise options

### Default Aliases

<table>
  <tr><td>`ex`</td><td>`excise`</td></tr>
</table>

## Options

<table>
  <tr><td>`-a, --all`</td><td>Remove all productions from memory **and** perform an [init-soar](cmd_init_soar) command</td></tr>
  <tr><td>`-c, --chunks`</td><td>Remove all chunks (learned productions) and justifications from memory</td></tr>
  <tr><td>`-d, --default`</td><td>Remove all default productions (`:default`) from memory</td></tr>
  <tr><td>`-r, --rl`</td><td>Excise Soar-RL rules</td></tr>
  <tr><td>`-t, --task`</td><td>Remove chunks, justifications, and user productions from memory</td></tr>
  <tr><td>`-T, --templates`</td><td>Excise Soar-RL templates</td></tr>
  <tr><td>`-u, --user`</td><td>Remove all user productions (but not chunks or default rules) from memory</td></tr>
  <tr><td>`production_name`</td><td>Remove the specific production with this name.</td></tr>
</table>

## Description

This command removes productions from Soar's memory. The command must be called
with either a specific production name or with a flag that indicates a
particular group of productions to be removed. Using the flag `-a` or `--all`
also causes an init-soar.

## Examples

This command removes the production `my*first*production` and all chunks:

        excise my*first*production --chunks

This removes all productions and does an [init-soar](cmd_init_soar):

        excise --all

## See Also

[init-soar](cmd_init_soar)
