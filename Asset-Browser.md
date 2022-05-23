The Asset Browser contains a Tree View of the Asset Database And lets the user inspect individual Assets.

## Adding Levels
Levels can be added by right-clicking and selecting the "Add Level..." option. These act as containers for the individual Assets and coarsely mirror the folder structure the Tool uses.

## Adding Assets
Adding Assets can be done by using the "Add Asset" Button or by right-clicking and selecting the "Add Asset..." option. This opens up a dialog where the user needs to enter a name, choose a level and select a Pipeline. Choosing the Pipeline is important as it **can not be changed** later on.
Furthermore, a comment can be added as well as tags, which have no use right now.

## Removing Levels & Assets
Removing Levels or Assets can be done using the "Remove from Project" option when right-clicking. If a level is selected, **all assets contained within** will be removed. Removing them however will not delete the generated data, the tool rather ignores the generated data.

## Asset Inspection
When left-clicking on an Asset, the details of the Asset such as the name, level, and the Pipeline used are displayed.
This will also show a detailed view of the Pipeline used by the Asset, displaying the progress, program, and name of a step. Here the user can right-click a step to open a Context menu. Depending on whether the program is a plugin, the user can choose to Run the Plugin.