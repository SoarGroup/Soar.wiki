## visualize

Creates visualizations of Soar's memory systems or processing.

### Synopsis

```
======= Visualization Commands and Settings =======
visualize ?                                           Print this help listing
visualize [wm | smem | epmem] [id] [depth]            Visualize from memory system
visualize [ last | instantiations | contributors]     Visualize explainer analysis
------------------ Presentation -------------------
rule-format                          [ name | FULL]   Print all conditions and actions or just the rule name
memory-format                      [ node | RECORD]   Print memories as records or just simple nodes
line-style                                 polyline   GraphViz line style that will be used
separate-states                        [ ON | off ]   Whether to create links between goal states
architectural-wmes                     [ on | OFF ]   Whether to include WMEs created by the Soar architecture
------------------ File Handling ------------------
file-name                                  soar_viz
use-same-file                          [ on | OFF ]   Whether to create new files each time
generate-image                         [ ON | off ]   Whether an image should be created
image-type                                      svg   Image type that will be generated
------------------ Post Actions -------------------
viewer-launch                          [ ON | off ]   Launch image in viewer
editor-launch                          [ on | OFF ]   Open data file in editor
print-debug                            [ on | OFF ]   Print data file to screen for debugging
```

### Description

The `visualize` command will generate graphical representations of either
Soar memory structure or the analysis that explanation-based chunking 
performed to learn a rule.  

This command can be instructed to automatically launch a viewer to see the
visual representation.  If you have an editor that can open graphviz files,
you can have Soar launch that automatically as well.  (Such editors allow
you to move things around and lay out the components of the visualization
exactly as you want them.)

### Visualizing Memory
```visualize [wm | smem | epmem] [id] [depth] ```

The first argument is the memory system that you want to visualize.  

The optional id argument allows you to specify either a root identifier 
from which to start working memory or semantic memory visualizations, or 
an episode ID for episodic memory visualization.

The depth argument specifies how many levels of augmentation that will
be printed.

### Visualizing How a Rule was Learned

```visualize [ last | instantiations | contributors]```

Visualizing 'last' will create a visualization of the last chunk or 
instantiation printed by the explainer.

Visualizing 'instantiation' will create a visualization of the instantiation
graph.  This shows all rules that fired in a substate that contributed to a 
rule being learned.  Conditions are connected to the actions that created
the working memory elements that they matched.

Visualizing 'contributors' will create a visualization of the instantiation
graph that also includes the chunk that was learned.  In addition to all of
the dependencies between rules, this visualization also shows which conditions
in the instantiations tested knowledge in the superstate and hence contributed 
to a conditions in the final learned rule.

### Settings



### See Also

[explain](cmd_explain) [epmem](cmd_epmem) [smem](cmd_smem) [chunk](cmd_chunk)
