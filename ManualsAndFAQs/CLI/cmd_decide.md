## decide

Commands and settings related to the selection of operators during the Soar decision process

### Synopsis
```
=============================================================================
-                      Decide Sub-Commands and Options                      -
=============================================================================
decide                           [? | help]
-----------------------------------------------------------------------------
decide numeric-indifferent-mode  [--avg --sum]
-----------------------------------------------------------------------------
decide indifferent-selection
decide indifferent-selection     [--stats]
decide indifferent-selection     [--boltzmann | --epsilon-greedy |
decide indifferent-selection      --first | --last | -- softmax   ]
decide indifferent-selection     [--epsilon --temperature] [value]
decide indifferent-selection     [--reduction-policy] <param> [<policy>]
decide indifferent-selection     [--reduction-rate] <param> <policy> [<rate>]
decide indifferent-selection     [--auto-reduce] [setting]
-----------------------------------------------------------------------------
decide predict
decide select                    <operator ID>
-----------------------------------------------------------------------------
decide set-random-seed           [<seed>]
-----------------------------------------------------------------------------
```

### numeric-indifferent-mode

Select method for combining numeric preferences.

#### Options

| **Option** | **Description** |
|:-----------|:----------------|
| `-a, --avg, --average` | Use average mode |
| `-s, --sum`            | Use sum mode (default) |

#### Description

The numeric-indifferent-mode command sets how multiple numeric
indifferent preference values given to an operator are combined into a
single value for use in random selection.

The default procedure is `--sum` which sums all numeric indifferent
preference values given to the operator, defaulting to 0 if none
exist.  The alternative `--avg` mode will average the values, also
defaulting to 0 if none exist.

### indifferent-selection

Controls indifferent preference arbitration.

### indifferent-selection Options
|**Option**|**Description**|
|:---------|:--------------|
| `-s, --stats` | Summary of settings |
| `policy` | Set exploration policy |
| `parameter [exploration policy parameters]`| Get/Set exploration policy parameters (if value not given, returns the current value) |
| `parameter [reduction_policy](value]`| Get/Set exploration policy parameter reduction policy (if policy not given, returns the current) |
| `parameter reduction_policy [exploration policy parameter]`| Get/Set exploration policy parameter reduction rate for a policy (if rate not give, returns the current)|
| `-a, --auto-reduce [on,off](reduction-rate]`| Get/Set auto-reduction setting (if setting not provided, returns the current) |

### Description

The indifferent-selection command allows the user to set options relating to
selection between operator proposals that are mutually indifferent in
preference memory.

The primary option is the exploration policy (each is covered below). When Soar
starts, _softmax_ is the default policy.

**Note**:  As of version 9.3.2, the architecture no longer automatically changes the policy to _epsilon-greedy_ the first time Soar-RL is enabled.

Some policies have parameters to temper behavior. The indifferent-selection
command provides basic facilities to automatically reduce these parameters
exponentially and linearly each decision cycle by a fixed rate. In addition to
setting these policies/rates, the _auto-reduce_ option enables the automatic
reduction system (disabled by default), for which the Soar decision cycle
incurs a small performance cost.

### indifferent-selection Exploration Policies

|**Option**|**Description**|
|:---------|:--------------|
| `-b, --boltzmann` | Tempered softmax (uses temperature) |
| `-g, --epsilon-greedy` | Tempered greedy (uses epsilon) |
| `-x, --softmax` | Random, biased by numeric indifferent values (if a non-positive value is encountered, resorts to a uniform random selection) |
| `-f, --first` | Deterministic, first indifferent preference is selected |
| `-l, --last` | Deterministic, last indifferent preference is selected |

### indifferent-selection Exploration Policy Parameters

| **Parameter Name** | **Acceptable Values** | **Default Value** |
|:-------------------|:----------------------|:------------------|
| `-e, --epsilon`    | `[0, 1]`              | `0.1`             |
| `-t, --temperature` | `(0, inf)`            | `25`              |

### indifferent-selection Exploration Policy Parameter Auto-Reduction Policies

|**Parameter Name**|**Acceptable Values**|**Default Value**|
|:-----------------|:--------------------|:----------------|
| `exponential default` | `[0, 1]`            | `1`             |
| `linear`         | `[0, inf]`          | `0`             |

### predict

Predict the next selected operator

#### Description

The predict command determines, based upon current operator proposals, which
operator will be chosen during the next decision phase. If predict determines
an operator tie will be encountered, "tie" is returned. If predict determines
no operator will be selected (state no-change), "none" is returned. If predict
determines a conflict will arise during the decision phase, "conflict" is
returned. If predict determines a constraint failure will occur, "constraint"
is returned. Otherwise, predict will return the id of the operator to be
chosen.  If operator selection will require probabilistic selection, and no
alterations to the probabilities are made between the call to predict and
decision phase, predict will manipulate the random number generator to enforce
its prediction.

### select

Force the next selected operator

### Options

If no "id" is supplied, currently "select"ed operator (if applicable) is
displayed

| **Option** | **Description** |
|:-----------|:----------------|
| `id` | case-insensitive operator id of the operator to be selected in the next decision phase |

#### Description

The select command will force the selection of an operator, whose id is
supplied as an argument, during the next decision phase. If the argument is not
a proposed operator in the next decision phase, an error is raised and operator
selection proceeds as if the select command had not been called. Otherwise, the
supplied operator will be selected as the next operator, regardless of
preferences. If select is called with no id argument, the command returns the
operator id currently forced for selection (by a previous call to select), if
one exists.

#### select Example

Assuming operator "O2" is a valid operator, this would select it as the next
operator to be selected:

```
select O2
```

### srand

Seed the random number generator.

### Options

| **Option** | **Description** |
|:-----------|:----------------|
| `seed` | Random number generator seed. |

### Description

Seeds the random number generator with the passed seed. Calling srand without
providing a seed will seed the generator based on the contents of /dev/urandom
(if available) or else based on time() and clock() values.#### Default Aliases

`indifferent-selection` - `inds`

### See Also

[rl](cmd_rl)
