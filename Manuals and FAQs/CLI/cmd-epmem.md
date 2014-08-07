# epmem

Control the behavior of episodic memory.

## Synopsis

        epmem
        epmem -e|--enable|--on
        epmem -d|--disable|--off
        epmem -i|--init
        epmem -c|--close
        epmem -g|--get <parameter>
        epmem -s|--set <parameter> <value>
        epmem -S|--stats [<statistic>]
        epmem -t|--timers [<timer>]
        epmem -v|--viz <episode id>
        epmem -p|--print <episode id>
        epmem -b|--backup <file name>

## Options

<table>
  <tr><td>`-e, --enable, --on`</td><td>Enable episodic memory.</td></tr>
  <tr><td>`-d, --disable, --off`</td><td>Disable episodic memory.</td></tr>
  <tr><td>`-i, --init`</td><td>Re-initialize episodic memory</td></tr>
  <tr><td>`-c, --close`</td><td>Disconnect from episodic memory</td></tr>
  <tr><td>`-g, --get`</td><td>Print current parameter setting</td></tr>
  <tr><td>`-s, --set`</td><td>Set parameter value</td></tr>
  <tr><td>`-S, --stats`</td><td>Print statistic summary or specific statistic</td></tr>
  <tr><td>`-t, --timers`</td><td>Print timer summary or specific statistic</td></tr>
  <tr><td>`-v, --viz`</td><td>Print episode in graphviz format</td></tr>
  <tr><td>`-p, --print`</td><td>Print episode in user-readable format</td></tr>
  <tr><td>`-b, --backup`</td><td>Creates a backup of the episodic database on disk</td></tr>
</table>

## Description

The `epmem` command is used to change all behaviors of the episodic
memory module, except for watch output, which is controlled by the
`watch --epmem` command.  

### Parameters

Due to the large number of parameters, the `epmem` command uses the
`--get|--set <parameter> <value>` convention rather than individual
switches for each parameter.  Running `epmem` without any switches
displays a summary of the parameter settings.

### Main Parameters

<table>
  <tr><td>**Parameter**</td><td>**Description**</td><td>**Possible values**</td><td>**Default**</td></tr>
  <tr><td>`append`</td><td>Controls whether database is overwritten or appended when opening or re-initializing</td><td>`on`, `off`</td><td>`off`</td></tr>
  <tr><td>`balance`</td><td>Linear weight of match cardinality (1) vs. working memory activation (0) used in calculating match score</td><td>`[1`](`0,)`</td><td>1</td></tr>
  <tr><td>`database`</td><td>Database storage method</td><td>`file`, `memory`</td><td>`memory`</td></tr>
  <tr><td>`exclusions`</td><td>Toggle the exclusion of an attribute string constant</td><td>*any string*</td><td>`epmem, smem`</td></tr>
  <tr><td>`force`</td><td>Forces episode encoding/ignoring in the next storage phase</td><td>`ignore`, `remember`, `off`</td><td>`off`</td></tr>
  <tr><td>`learning`</td><td>Episodic memory enabled</td><td>`on`, `off`</td><td>`off`</td></tr>
  <tr><td>`merge`</td><td>Controls how retrievals interact with long-term identifiers in working memory</td><td>`none`, `add`</td><td>`none`</td></tr>
  <tr><td>`path`</td><td>Location of database file</td><td>*empty*, *some path*</td><td>*empty*</td></tr>
  <tr><td>`phase`</td><td>Decision cycle phase to encode new episodes and process epmem link commands</td><td>`output`, `selection`</td><td>`output`</td></tr>
  <tr><td>`trigger`</td><td>How episode encoding is triggered</td><td>`dc`, `output`, `none`</td><td>`output`</td></tr>
</table>

### Performance Parameters

<table>
  <tr><td>**Parameter**</td><td>**Description**</td><td>**Possible values**</td><td>**Default**</td></tr>
  <tr><td>`cache-size`</td><td>Number of memory pages used in the SQLite cache</td><td>1, 2, ...</td><td>10000</td></tr>
  <tr><td>`graph-match`</td><td>Graph matching enabled</td><td>`on`, `off`</td><td>`on`</td></tr>
  <tr><td>`graph-match-ordering`</td><td>Ordering of identifiers during graph match</td><td>`undefined`, `dfs`, `mcv`</td><td>`undefined`</td></tr>
  <tr><td>`lazy-commit`</td><td>Delay writing semantic store changes to file until agent exits</td><td>`on`, `off`</td><td>`on`</td></tr>
  <tr><td>`optimization`</td><td>Policy for committing data to disk</td><td>`safety`, `performance`</td><td>`performance`</td></tr>
  <tr><td>`page-size`</td><td>Size of each memory page used in the SQLite cache</td><td>1k, 2k, 4k, 8k, 16k, 32k, 64k</td><td>8k</td></tr>
  <tr><td>`timers`</td><td>Timer granularity</td><td>`off`, `one`, `two`, `three`</td><td>`off`</td></tr>
</table>

The `learning` parameter turns the episodic memory module on or off.
When `learning` is set to `off`, no new episodes are encoded and no
commands put on the epmem link are processed.  This is the same as
using the enable and disable commands. 

The `phase` parameter determines which decision cycle phase episode encoding and retrieval
will be performed.  

The `trigger` parameter controls when new episodes
will be encoded.  When it is set to `output`, new episodes will be
encoded only if the agent made modifications to the output-link during
that decision cycle.  When set to 'dc', new episodes will be encoded
every decision cycle.

The `exclusions` parameter can be used to prevent episodic memory from
encoding parts of working memory into new episodes.  The value of
`exclusions` is a list of string constants.  During encoding, episodic
memory will walk working memory starting from the top state
identifier.  If it encounters a WME whose attribute is a member of the
`exclusions` list, episodic memory will ignore that WME and abort
walking the children of that WME, and they will not be included in the
encoded episode.  Note that if the children of the excluded WME can be
reached from top state via an alternative non-excluded path, they
will still be included in the encoded episode.  The `exclusions`
parameter behaves differently from other parameters in that issuing
`epmem --set exclusions <val>` does not set its value to `<val>`.
Instead, it will toggle the membership of `<val>` in the `exclusions`
list.

The `path` parameter specifies the file system path the database is stored
in.  When `path` is set to a valid file system path and database mode is set to 
file, then the SQLite database is written to that path.  

The append parameter will determine
whether all existing episodes recorded in a database on disk will be erased
when epmem loads it. Note that this affects episodic memory re-initialization
also, i.e. if the append setting is off, all episodic memories
stored to disk will be lost when an init-soar is performed. Note that
episodic memory cannot currently append to an in-memory database.  If you perform
an init-soar while using an in-memory database, all current episodes stored will
be cleared.

Note that changes to database, path and append will not have
an effect until the database is used after an initialization.  This
happens either shortly after launch (on first use) or after a database initialization
command is issued.  To switch databases or database storage types after 
running, set your new parameters and then perform an `epmem --init`.

The `epmem --backup` command can be used to make 
a copy of the current state of the database, whether in memory or on
disk. This command will commit all outstanding changes before
initiating the copy.  

When the database is stored to disk, the 
`lazy-commit` and `optimization` parameters control how
often cached database changes are written to disk.  These parameters
trade off safety in the case of a program crash with database
performance.  When `optimization` is set to `performance`, the agent
will have an exclusive lock on the database, meaning it cannot be
opened concurrently by another SQLite process such as SQLiteMan.  The
lock can be relinquished by setting the database to memory or another
database and issuing init-soar/`epmem --init` or by shutting down
the Soar kernel.

The `balance` parameter sets the linear weight of match cardinality vs. cue activation. As a performance optimization, when the value is 1 (default), activation is not computed. If this value is not 1 (even close, such as 0.99), and working memory activation is enabled, this value will be computed for each leaf WME, which may incur a noticeable cost, depending upon the overall complexity of the retrieval.

The `graph-match-ordering` parameter sets the heuristic by which identifiers are ordered during graph match (assuming `graph-match` is `on`). The default, `undefined`, does not enforce any order and may be sufficient for small cues. For more complex cues, there will be a one-time sorting cost, during each retrieval, if the parameter value is changed. The currently available heuristics are depth-first search (`dfs`) and most-constrained variable (`mcv`). It is advised that you attempt these heuristics to improve performance if the `query_graph_match` timer reveals that graph matching is dominating retrieval time.

The `merge` parameter controls how the augmentations of retrieved long-term identifiers (LTIs) interact with an existing LTI in working memory. If the LTI is not in working memory or has no augmentations in working memory, this parameter has no effect. If the augmentation is in working memory and has augmentations, by default (`none`), episodic memory will not augment the LTI. If the parameter is set to `add` then any augmentations that augmented the LTI in a retrieved episode are added to working memory.

### Statistics

Episodic memory tracks statistics over the lifetime of the agent.
These can be accessed using `epmem --stats <statistic>`.  Running
`epmem --stats` without a statistic will list the values of all
statistics.  Unlike timers, statistics will always be updated.
Available statistics are:

<table>
  <tr><td>**Name**</td><td>**Label**</td><td>**Description**</td></tr>
  <tr><td>`time`</td><td>Time</td><td>Current episode ID</td></tr>
  <tr><td>`db-lib-version`</td><td>SQLite Version</td><td>SQLite library version</td></tr>
  <tr><td>`mem-usage`</td><td>Memory Usage</td><td>Current SQLite memory usage in bytes</td></tr>
  <tr><td>`mem-high`</td><td>Memory Highwater</td><td>High SQLite memory usage watermark in bytes</td></tr>
  <tr><td>`queries`</td><td>Queries</td><td>Number of times the **query** command has been processed</td></tr>
  <tr><td>`nexts`</td><td>Nexts</td><td>Number of times the **next** command has been processed</td></tr>
  <tr><td>`prevs`</td><td>Prevs</td><td>Number of times the **previous** command has been processed</td></tr>
  <tr><td>`ncb-wmes`</td><td>Last Retrieval WMEs</td><td>Number of WMEs added to working memory in last reconstruction</td></tr>
  <tr><td>`qry-pos`</td><td>Last Query Positive</td><td>Number of leaf WMEs in the **query** cue of last cue-based retrieval</td></tr>
  <tr><td>`qry-neg`</td><td>Last Query Negative</td><td>Number of leaf WMEs in the **neg-query** cue of the last cue-based retrieval</td></tr>
  <tr><td>`qry-ret`</td><td>Last Query Retrieved</td><td>Episode ID of last retrieval</td></tr>
  <tr><td>`qry-card`</td><td>Last Query Cardinality</td><td>Match cardinality of last cue-based retrieval</td></tr>
  <tr><td>`qry-lits`</td><td>Last Query Literals</td><td>Number of literals in the DNF graph of last cue-based retrieval</td></tr>
</table>

### Timers

Episodic memory also has a set of internal timers that record the
durations of certain operations.  Because fine-grained timing can
incur runtime costs, episodic memory timers are off by default.
Timers of different levels of detail can be turned on by issuing
`epmem --set timers <level>`, where the levels can be `off`, `one`,
`two`, or `three`, `three` being most detailed and resulting in all
timers being turned on.  Note that none of the episodic memory
statistics nor timing information is reported by the `stats` command.

All timer values are reported in seconds.

Level one

<table>
  <tr><td>`_total`</td><td>Total epmem operations</td></tr>
</table>

Level two

<table>
  <tr><td>`epmem_api`</td><td>Agent command validation</td></tr>
  <tr><td>`epmem_hash`</td><td>Hashing symbols</td></tr>
  <tr><td>`epmem_init`</td><td>Episodic store initialization</td></tr>
  <tr><td>`epmem_ncb_retrieval`</td><td>Episode reconstruction</td></tr>
  <tr><td>`epmem_next`</td><td>Determining next episode</td></tr>
  <tr><td>`epmem_prev`</td><td>Determining previous episode</td></tr>
  <tr><td>`epmem_query`</td><td>Cue-based query</td></tr>
  <tr><td>`epmem_storage`</td><td>Encoding new episodes</td></tr>
  <tr><td>`epmem_trigger`</td><td>Deciding whether new episodes should be encoded</td></tr>
  <tr><td>`epmem_wm_phase`</td><td>Converting preference assertions to working memory changes</td></tr>
</table>

Level three

<table>
  <tr><td>`ncb_edge`</td><td>Collecting edges during reconstruction</td></tr>
  <tr><td>`ncb_edge_rit`</td><td>Collecting edges from relational interval tree</td></tr>
  <tr><td>`ncb_node`</td><td>Collecting nodes during reconstruction</td></tr>
  <tr><td>`ncb_node_rit`</td><td>Collecting nodes from relational interval tree</td></tr>
  <tr><td>`query_cleanup`</td><td>Deleting dynamic data structures</td></tr>
  <tr><td>`query_dnf`</td><td>Building the first level of the DNF</td></tr>
  <tr><td>`query_graph_match`</td><td>Graph match</td></tr>
  <tr><td>`query_result`</td><td>Putting the episode in working memory</td></tr>
  <tr><td>`query_sql_edge`</td><td>SQL query for an edge</td></tr>
  <tr><td>`query_sql_end_ep`</td><td>SQL query for the end of the range of an edge</td></tr>
  <tr><td>`query_sql_end_now`</td><td>SQL query for the end of the now of an edge</td></tr>
  <tr><td>`query_sql_end_point`</td><td>SQL query for the end of the point of an edge</td></tr>
  <tr><td>`query_sql_start_ep`</td><td>SQL query for the start of the range of an edge</td></tr>
  <tr><td>`query_sql_start_now`</td><td>SQL query for the start of the now of an edge</td></tr>
  <tr><td>`query_sql_start_point`</td><td>SQL query for the start of the point of an edge</td></tr>
  <tr><td>`query_walk`</td><td>Walking the intervals</td></tr>
  <tr><td>`query_walk_edge`</td><td>Expanding edges while walking the intervals</td></tr>
  <tr><td>`query_walk_interval`</td><td>Updating satisfaction while walking the intervals</td></tr>
</table>

### Visualization

When debugging agents using episodic memory it is often useful to
inspect the contents of individual episodes.  Running 
`epmem --viz <episode id>` 
will output the contents of an episode in graphviz
format.  For more information on this format and visualization tools,
see http://www.graphviz.org. The `epmem --print` option has the same syntax, 
but outputs text that is similar to using the `print` command to get the substructure 
of an identifier in working memory, which is possibly more useful for interactive debugging.  

## See Also

[watch](cmd-watch) [wma](cmd-wma)