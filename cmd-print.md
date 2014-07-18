#summary print command documentation
# print

Print items in working memory or production memory.

## Synopsis

        print [options] [production_name]
        print [options] identifier|timetag|pattern

### Default Aliases

<table>
  <tr><td>`p`</td><td>`print`</td></tr>
  <tr><td>`pc`</td><td>`print --chunks`</td></tr>
  <tr><td>`wmes`</td><td>`print --internal`</td></tr>
</table>

## Options

### Printing items in production memory

### = What productions to print: =

<table>
  <tr><td>`-a, --all`</td><td>print the names of all productions currently loaded</td></tr>
  <tr><td>`-c, --chunks`</td><td>print the names of all chunks currently loaded</td></tr>
  <tr><td>`-D, --defaults`</td><td>print the names of all default productions currently loaded</td></tr>
  <tr><td>`-j, --justifications`</td><td>print the names of all justifications currently loaded.</td></tr>
  <tr><td>`-r, --rl`</td><td>Print Soar-RL rules</td></tr>
  <tr><td>`-T, --template`</td><td>Print Soar-RL templates</td></tr>
  <tr><td>`-u, --user`</td><td>print the names of all user productions currently loaded</td></tr>
  <tr><td>`production_name`</td><td>print the production named `production-name`</td></tr>
</table>

### = How to print the productions: =

<table>
  <tr><td>`-f, --full`</td><td>When printing productions, print the whole production. This is the default when printing a named production.</td></tr>
  <tr><td>`-F, --filename`</td><td>also prints the name of the file that contains the production.</td></tr>
  <tr><td>`-i, --internal`</td><td>items should be printed in their internal form. For productions, this means leaving conditions in their reordered (rete net) form.</td></tr>
  <tr><td>`-n, --name`</td><td>When printing productions, print only the name and not the whole production. This is the default when printing any category of productions, as opposed to a named production.</td></tr>
</table>

### Printing items in working memory

<table>
  <tr><td>`-d, --depth n`</td><td>This option overrides the default printing depth (see the [default-wme-depth](cmd_default_wme_depth) command for more detail).</td></tr>
  <tr><td>`-e, --exact`</td><td>Print only the wmes that match the pattern</td></tr>
  <tr><td>`-i, --internal`</td><td>items should be printed in their internal form. For working memory, this means printing the individual elements with their timetags and activation, rather than the objects.</td></tr>
  <tr><td>`-t, --tree`</td><td>wmes should be printed in in a tree form (one wme per line).</td></tr>
  <tr><td>`-v, --varprint`</td><td>Print identifiers enclosed in angle brackets.</td></tr>
  <tr><td>`identifier`</td><td>print the object `identifier`. `identifier` must be a valid Soar symbol such as *S1*</td></tr>
  <tr><td>`pattern`</td><td>print the object whose working memory elements matching the given `pattern`. See Description for more information on printing objects matching a specific `pattern`.</td></tr>
  <tr><td>`timetag`</td><td>print the object in working memory with the given `timetag`</td></tr>
</table>

### Printing the current subgoal stack

<table>
  <tr><td>`-s, --stack`</td><td>Specifies that the Soar goal stack should be printed. By default this includes both states and operators.</td></tr>
  <tr><td>`-o, --operators`</td><td>When printing the stack, print only *operators*.</td></tr>
  <tr><td>`-S, --states`</td><td>When printing the stack, print only *states*.</td></tr>
</table>

## Description

The print command is used to print items from production memory or working
memory. It can take several kinds of arguments. When printing items from
working memory, the Soar objects are printed unless the `--internal` flag is
used, in which case the wmes themselves are printed.

        (identifier ^attribute value [activation] [+])

The activation value is only printed if activation is turned on. See [wma](cmd_wma).

The pattern is surrounded by parentheses. The `identifier`, `attribute`, and
`value` must be valid Soar symbols or the wildcard symbol `*` which matches all
occurrences. The optional `+` symbol restricts pattern matches to acceptable
preferences. If wildcards are included, an object will be printed for each
pattern match, even if this results in the same object being printed multiple
times.

## Examples

Print the objects in working memory (and their timetags) which have wmes with
identifier `s1` and value `v2` (note: this will print the entire `s1` object
for each match found):

        print --internal (s1 ^* v2)

Print the Soar stack which includes states and operators:

        print --stack

Print the named production in its RETE form:

        print -if named*production

Print the names of all user productions currently loaded:

        print -u

Default print vs tree print:

        print s1 --depth 2
        (S1 ^io I1 ^reward-link R1 ^superstate nil ^type state)
          (I1 ^input-link I2 ^output-link I3)
        
        print s1 --depth 2 --tree
        (S1 ^io I1)
          (I1 ^input-link I2)
          (I1 ^output-link I3)
        (S1 ^reward-link R1)
        (S1 ^superstate nil)
        (S1 ^type state)

## See Also

[default-wme-depth](cmd_default_wme_depth) [wma](cmd_wma)