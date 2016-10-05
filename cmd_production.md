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

### Default Aliases

- `ex`

### See Also

[soar init](cmd_soar) [watch](cmd_watch) [sp](cmd_sp)
