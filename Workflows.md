# Workflows

DDGExplorer and RDataTracker now support workflows. A workflow is similar to the data derivation graph (DDG) produced by DDGExplorer, with a few key differences. Instead of displaying the connection between code and functions within a single R script, a workflow instead shows the connections between multiple R scripts by way of file reads and writes. For example, if one R script writes to a csv file and another reads from the same csv file, the two R scripts will be connected in the workflow via the common csv file that they access. Workflows can contain an arbitrary number of nodes and edges, and each node can have multiple edges attached to it.

## Implementation and Usage
The command necessary to display a workflow in DDGExplorer is “Display File Workflow.” It is an item in the file dropdown menu on the toolbar, and can be accessed regardless if any files are currently open in DDGExplorer. When the user mouses over it, the mouseEntered function in DDGExplorer's FindIdenticalObjects object is run. This function reads from hashtable.json in the user's .ddg directory and loads the nodes from the workflow into memory based on hashtable entries. A further dropdown menu appears that displays all the scripts it is possible to display a workflow for. When the user clicks on one, the workflow is loaded and displayed using a set of workflow classes, similar to the existing classes used for displaying a DDG. This workflow is made up of all files and scripts that share some sort of connection to the script that was clicked on, regardless of the number of intermediary nodes between them.
When the workflow is displayed, clicking on a script node will call the function used to display DDGs, and the corresponding DDG will be displayed. Other than this new feature, interacting with a workflow in DDGExplorer is almost exactly the same as interacting with a DDG. Certain commands which are irrelevant to workflows are disabled, such as displaying file line numbers, but most function identically.

## Related Variables
These variables are modified using .ddg.set() and .ddg.get().

* ddg.infilenodes.
This is the list of files read by the R script being run. This list is built up through calls in .ddg.create.file.read.nodes.and.edges.

* ddg.outfilenodes.
This is the list of files written by the R script being run. This list is built up through calls in .ddg.create.file.write.nodes.and.edges.

* ddg.hashtable.
This is the data frame containing file reads and writes of the R script being run.

* ddg.hasfilenodes.
This is a boolean which denotes whether there are any file accesses made by the R script being run.

## Related Classes

These classes allow DDGExplorer to display workflows visually.

* laser.ddg.workflow/ScriptNode.java.
This class implements Node.java. It is used for the script nodes in a file workflow.

* laser.ddg.workflow/Workflow.java.
This class is a data structure that contains the file and script nodes to be used in a workflow. Using this, a workflow can be organized and assembled so that it encompasses only a section of the nodes in the hashtable.

* laser.ddg.workflow/WorkflowEdge.java.
This class is employed by Workflow.java. It contains information about an edge in a workflow: Its source, target, and type.

* laser.ddg.commands/FindIdenticalObjectsCommand.java.
This class is the command used for creating the workflow drop down menu. It is used both for creating the initial menu, as well as creating and loading the workflow object and displaying it on a mouse click.

* laser.ddg.workflow.gui/WorkflowPanel.java.
This class is a slightly modified version of DDGPanel.java for use in workflows.

* laser.ddg.workflow.gui/WorkflowToolbar.java.
This class is a slightly modified version of DDGToolbar.java for use in workflows.

* laser.ddg.persist/HashtableEntry.java.
This class represents an entry in the hashtable.json file. It acts as a container for all the items in a hashtable.json file.

* laser.ddg.workflow.visualizer/ViewWorkflowFinderBorders.java.
This class is a slightly modified version of ViewFinderBorders.java for use in workflows.

* laser.ddg.workflow.visualizer/ViewWorkflowFinderListener.java.
This class is a slightly modified version of ViewFinderListener.java for use in workflows.

* laser.ddg.workflow.visualizer/WorkflowDisplay.java.
This class is a modified version of DDGDisplay.java for use in workflows.

* laser.ddg.workflow.visualizer/WorkflowGraphBuilder.java.
This class is a modified version of PrefuseGraphBuilder.java for use in workflows.

* laser.ddg.workflow.visualizer/WorkflowLayout.java.
This class is a slightly modified version of DDGLayout.java for use in workflows.

* laser.ddg.workflow.visualizer/ExpandCollapseWorkflowControl.java
This class is a slightly modified version of ExpandCollapseControl.java for use in workflows.

* laser.ddg.workflow.visualizer/DisplayWorkflowWithOverview.java
This class is a slightly modified version of DisplayWithOverview.java for use in workflows.