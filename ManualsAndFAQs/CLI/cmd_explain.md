## explain

Allows you to explore how rules were learned.

### Synopsis

```
======= Explainer Commands and Settings =======
explain ?                                             Print this help listing
---------------- What to Record ---------------
all                                    [ on | OFF ]   Whether to record all rules that are learned
justifications                         [ on | OFF ]   Whether to record justifications
record <chunk-name>                                   Record any chunks formed from a specific rule
list                                                  List all rules learned
----------- Starting an Explanation -----------
chunk [<chunk name> | <chunk id> ]                    Start discussing chunk
formation                                             Describe initial formation of chunk
----------- Browsing an Explanation -----------
instantiation <inst id>                               Explain instantiation
explanation-trace                                     Switch to explanation trace inspection
wm-trace                                              Switch to working memory trace inspection
-------------- Supporting Analysis ----------------
constraints                                           Display extra transitive constraints required by problem-solving
identity                                              Display identity to identity set mappings
stats                                                 Display statistics about currently discussed chunk
```

### Default Aliases
```
c    explain chunk
i    explain instantiation
et   explain explanation-trace
wt   explain wm-trace
```

### See Also

[chunk](cmd_chunk) [visualize](cmd_visualize)
