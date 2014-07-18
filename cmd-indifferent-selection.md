#summary indifferent-selection command documentation
# indifferent-selection

Controls indifferent preference arbitration.

## Synopsis

        indifferent-selection
        indifferent-selection [-s]
        indifferent-selection [-bgfxl]
        indifferent-selection [-et] [value]
        indifferent-selection [-p] parameter [reduction_policy]
        indifferent-selection [-r] parameter reduction_policy [reduction_rate]
        indifferent-selection [-a] [setting]

### Default Aliases

<table>
  <tr><td>`inds`</td><td>`indifferent-selection`</td></tr>
</table>

## Options

<table>
  <tr><td>`-s, --stats`</td><td>Summary of settings</td></tr>
  <tr><td>`policy`</td><td>Set exploration policy</td></tr>
  <tr><td>`parameter [exploration policy parameters (if value not given, returns the current value)</td></tr>
  <tr><td>`parameter [reduction_policy](value]`</td><td>Get/Set)`</td><td>Get/Set exploration policy parameter reduction policy (if policy not given, returns the current)</td></tr>
  <tr><td>`parameter reduction_policy [exploration policy parameter reduction rate for a policy (if rate not give, returns the current)</td></tr>
  <tr><td>`-a, --auto-reduce [on,off](reduction_rate]`</td><td>Get/Set)`</td><td>Get/Set auto-reduction setting (if setting not provided, returns the current)</td></tr>
</table>

## Description

The indifferent-selection command allows the user to set options relating to
selection between operator proposals that are mutually indifferent in
preference memory.

The primary option is the exploration policy (each is covered below). When Soar
starts, *softmax* is the default policy. 

**Note**:  As of version 9.3.2, the architecture no longer automatically changes the policy to *epsilon-greedy* the first time Soar-RL is enabled.

Some policies have parameters to temper behavior. The indifferent-selection
command provides basic facilities to automatically reduce these parameters
exponentially and linearly each decision cycle by a fixed rate. In addition to
setting these policies/rates, the *auto-reduce* option enables the automatic
reduction system (disabled by default), for which the Soar decision cycle
incurs a small performance cost.

## Exploration Policies

<table>
  <tr><td>`-b, --boltzmann`</td><td>Tempered softmax (uses temperature)</td></tr>
  <tr><td>`-g, --epsilon-greedy`</td><td>Tempered greedy (uses epsilon)</td></tr>
  <tr><td>`-x, --softmax`</td><td>Random, biased by numeric indifferent values (if a non-positive value is encountered, resorts to a uniform random selection)</td></tr>
  <tr><td>`-f, --first`</td><td>Deterministic, first indifferent preference is selected</td></tr>
  <tr><td>`-l, --last`</td><td>Deterministic, last indifferent preference is selected</td></tr>
</table>

## Exploration Policy Parameters

<table>
  <tr><td>**Parameter Name**</td><td>**Acceptable Values**</td><td>**Default Value**</td></tr>
  <tr><td>`-e, --epsilon`</td><td>`[1](0,)`</td><td>`0.1`</td></tr>
  <tr><td>`-t, --temperature`</td><td>`(0, inf)`</td><td>`25`</td></tr>
</table>

## Exploration Policy Parameter Auto-Reduction Policies

<table>
  <tr><td>**Policy Name**</td><td>**Valid Rates**</td><td>**Default Rate**</td></tr>
  <tr><td>`exponential default`</td><td>`[1](0,)`</td><td>`1`</td></tr>
  <tr><td>`linear`</td><td>`[inf](0,)`</td><td>`0`</td></tr>
</table>


## See Also

[numeric-indifferent-mode](cmd_numeric_indifferent_mode)
[rl](cmd_rl)
