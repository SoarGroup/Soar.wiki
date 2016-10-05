## production

Commands to manipulate Soar rules and analyze their usage.

### Synopsis

```
==================================================================
-               Production Sub-Commands and Options              -
==================================================================
production                    [? | help]
------------------------------------------------------------------
production break              [--clear --print]
production break              --set <prod-name>
------------------------------------------------------------------
production excise             <production-name>
production excise             [--all --chunks --default ]
                              [--never-fired --rl       ]
                              [--task --templates --user]
------------------------------------------------------------------
production find               [--lhs --rhs         ] <pattern>
                              [--show-bindings     ]
                              [--chunks --nochunks ]
------------------------------------------------------------------
production firing-counts      [--all --chunks --default --rl]  [n]
                              [--task --templates --user    ]
production firing-counts      <prod-name>
------------------------------------------------------------------
production matches            [--names --count  ]  <prod-name>
                              [--timetags --wmes]
production matches            [--names --count  ] [--assertions ]
                              [--timetags --wmes] [--retractions]
------------------------------------------------------------------
production memory-usage       [options] [max]                        Prints memory usage for a type of rule
production memory-usage       <production_name>                      Prints memory usage for a specific rule
------------------------------------------------------------------
production multi-attributes   [symbol [n]]
------------------------------------------------------------------
production watch              [--disable --enable] <prod-name>
------------------------------------------------------------------
For a detailed explanation of sub-commands:        help production
```
### Production Sub-Commands

### break

Toggles the :interrupt flag on a rule at run-time, which stops the Soar decision cycle when the rule fires.

The `break` command can be used to toggle the :interrupt flag on production rules which did not have it set in the original source file, which stops the Soar decision cycle when the rule fires. This is intended to be used for debugging purposes.

#### Synopsis

```
production break -c|--clear <production-name>
production break -p|--print
production break -s|--set <production-name>
production break <production-name>
```
#### Break Options

| **Parameter** | **Argument** | **Description** |
|:--------------|:-------------|:----------------|
| `-c, --clear` | &lt;production-name&gt; | Clear :interrupt flag from a production. |
| `-p, --print` | (none)       | Print which production rules have had their :interrupt flags set. |
|  (none)       | (none)       | Print which production rules have had their :interrupt flags set. |
| `-s, --set`   | &lt;production-name&gt; | Set :interrupt flag on a production rule. |
| (none)        | &lt;production-name&gt; | Set flag :interrupt on a production rule. |

### excise

This command removes productions from Soar's memory. The command must be called
with either a specific production name or with a flag that indicates a
particular group of productions to be removed. 

Note:  As of Soar 9.6, using the flag `-a` or `--all` no longer causes an init-soar.

#### Synopsis

```
production excise production_name
production excise options
```
#### Excise Options

| **Option** | **Description** |
|:-----------|:----------------|
| `-a, --all` | Remove all productions from memory **and** perform an [init-soar](cmd_init_soar) command |
| `-c, --chunks` | Remove all chunks (learned productions) and justifications from memory                      |
| `-d, --default` | Remove all default productions (`:default`) from memory                                     |
| `-n, --never-fired`  | Excise rules that have a firing count of 0                                              |
| `-r, --rl`  | Excise Soar-RL rules                                                                        |
| `-t, --task` | Remove chunks, justifications, and user productions from memory                             |
| `-T, --templates` | Excise Soar-RL templates                                                                    |
| `-u, --user` | Remove all user productions (but not chunks or default rules) from memory                   |
| `production_name` | Remove the specific production with this name.                                              |

#### Excise Examples

This command removes the production `my*first*production` and all chunks:

```
production excise my*first*production --chunks
```

This removes all productions:

```
production excise --all
```

### production find

Find productions by condition or action patterns.

#### Synopsis

```
production find [-lrs[n|c]] pattern
```

#### Options

| **Option** | **Description** |
|:-----------|:----------------|
| `-c, --chunks` | Look _only_ for chunks that match the pattern. |
| `-l, --lhs`    | Match pattern only against the conditions (left-hand side) of productions (default). |
| `-n, --nochunks` | _Disregard_ chunks when looking for the pattern. |
| `-r, --rhs`    | Match pattern against the actions (right-hand side) of productions. |
| `-s, --show-bindings` | Show the bindings associated with a wildcard pattern. |
| `pattern`      | Any pattern that can appear in productions.    |

#### Description

The production find command is used to find productions in production memory
that include conditions or actions that match a given `pattern`. The pattern
given specifies one or more condition elements on the left hand side of
productions (or negated conditions), or one or more actions on the right-hand
side of productions. Any pattern that can appear in productions can be used in
this command. In addition, the asterisk symbol, `*`, can be used as a wildcard
for an attribute or value. It is important to note that the whole pattern,
including the parenthesis, must be enclosed in curly braces for it to be parsed
properly.

The variable names used in a call to production find do not have to match the
variable names used in the productions being retrieved.

The production find command can also be restricted to apply to only certain
types of productions, or to look only at the conditions or only at the actions
of productions by using the flags.

#### Production Find Examples

Find productions that test that some object `gumby` has an attribute `alive`
with value `t`. In addition, limit the rules to only those that test an
operator named `foo`:

```
production find (<state> ^gumby <gv> ^operator.name foo)(<gv> ^alive t)
```

Note that in the above command, `<state>` does not have to match the exact
variable name used in the production.

Find productions that propose the operator `foo`:

```
production find --rhs (<x> ^operator <op> +)(<op> ^name foo)
```

Find chunks that test the attribute ^pokey:

```
production find --chunks (<x> ^pokey *)
```

Examples using the water-jugs demo:

```
source demos/water-jug/water-jug.soar
production-find (<s> ^name *)(<j> ^volume *)
production-find (<s> ^name *)(<j> ^volume 3)
production-find --rhs (<j> ^* <volume>)
```
## firing-counts

Print the number of times productions have fired.

#### Synopsis

```
production firing-counts [type] [n]
production firing-counts production_name
```
#### Firing-counts Options

If given, an option can take one of two forms -- an integer or a production name:

| **Option** | **Description** |
|:-----------|:----------------|
| `n` | List the top `n` productions. If `n` is 0, only the productions which haven't fired are listed |
| `production_name ` | Print how many times the production has fired |
| `-c, --chunks` | Print how many times chunks (learned productions) and justifications fired |
| `-d, --default` | Print how many timesdefault productions (`:default`) fired |
| `-r, --rl`  | Print how many times Soar-RL rules fired |
| `-T, --templates` | Print how many times Soar-RL templates fired |
| `-u, --user` | Print how many times user productions (but not chunks or default rules) fired |

#### Firing-counts Description

The firing-counts command prints the number of times each production has fired;
production names are given from most requently fired to least frequently fired.
With no arguments, it lists all productions. If an integer argument, `n`, is
given, only the top `n` productions are listed.  If `n` is zero (0), only the
productions that haven't fired at all are listed. If a production name is given
as an argument, the firing count for that production is printed.

Note that firing counts are reset by a call to [\_init\_soar
init-soar].

#### Firing-counts Examples

This example prints the 10 productions which have fired the most times along
with their firing counts:

```
firing-counts 10
```

This example prints the firing counts of production `my*first*production`:

```
firing-counts my*first*production
```
### matches

The matches command prints a list of productions that have instantiations in
the match set, i.e., those productions that will retract or fire in the next
Propose or Apply phase. It also will print partial match information for a
single, named production.

#### Synopsis

```
production matches [options] production_name
production matches [options] -[a|r]
```

#### Matches Options

| **Option** | **Description** |
|:-----------|:----------------|
| `production_name` | Print partial match information for the named production. |
| `-n, --names, -c, --count` | For the match set, print only the names of the productions that are about to fire or retract (the default). If printing partial matches for a production, just list the partial match counts. |
| `-t, --timetags`  | Also print the timetags of the wmes at the first failing condition |
| `-w, --wmes`      | Also print the full wmes, not just the timetags, at the first failing condition. |
| `-a, --assertions` | List only productions about to fire.                      |
| `-r, --retractions` | List only productions about to retract.                   |

#### Printing the match set

When printing the match set (i.e., no production name is specified), the
default action prints only the names of the productions which are about to fire
or retract. If there are multiple instantiations of a production, the total
number of instantiations of that production is printed after the production
name, unless `--timetags` or `--wmes` are specified, in which case each
instantiation is printed on a separate line.

When printing the match set, the `--assertions` and `--retractions` arguments
may be specified to restrict the output to print only the assertions or
retractions.

#### Printing partial matches for productions

In addition to printing the current match set, the matches command can be used
to print information about partial matches for a named production. In this
case, the conditions of the production are listed, each preceded by the number
of currently active matches for that condition. If a condition is negated, it
is preceded by a minus sign `-`. The pointer `>>>>` before a condition
indicates that this is the first condition that failed to match.

When printing partial matches, the default action is to print only the counts
of the number of WME's that match, and is a handy tool for determining which
condition failed to match for a production that you thought should have fired.
At levels `--timetags` and `--wmes` the matches command displays the WME's
immediately after the first condition that failed to match--temporarily
interrupting the printing of the production conditions themselves.

#### Matches Notes

When printing partial match information, some of the matches displayed by this
command may have already fired, depending on when in the execution cycle this
command is called. To check for the matches that are about to fire, use the
matches command without a named production.

In Soar 8, the execution cycle (decision cycle) is input, propose, decide,
apply output; it no longer stops for user input after the decision phase when
[running](cmd_run) by decision cycles (`run -d 1`). If a user
wishes to print the match set immediately after the decision phase and before
the apply phase, then the user must run Soar by _phases_ (`run -p 1`).

#### Matches Examples

This example prints the productions which are about to fire and the wmes that
match the productions on their left-hand sides:

```
production matches --assertions --wmes
```

This example prints the wme timetags for a single production.

```
production matches -t my*first*production
```

### Default Aliases

- `ex`
- `fc`

### See Also

[soar init](cmd_soar) [watch](cmd_watch) [sp](cmd_sp)
