The Pipeline Configurator tab lets the user create a Pipeline, that can be saved and then later assigned to an Asset.

## Adding & Removing Steps
Adding Steps can be done by clicking the Add Step button.
Removing is done by right-clicking anywhere inside a step and selecting the delete option in the context menu.

## Editing Steps
Steps should be named according to the function they will fulfill. Next, the program that will be used for this step should be selected. According to the program, different settings will appear which are needed for the step to work properly.

Inputs and Outputs can then be added via the Plus button at the top of the corresponding column. Removing specific outputs can be done by clicking the minus button of the output/input

Certain Programs require a specific set of Inputs in order to work. Here the user can not add steps and also **SHOULD NOT** remove them. Rather they should select a Configuration below the program selection. This will then change the inputs and outputs accordingly. The user is also able to create their own Configuration files.

Connecting steps to each other can be done by selecting an output in the lower drop-down menu of an input. This part is important to get right, in order for the tool to import the correct files later on when executing on the Pipeline.

<img width="946" alt="PipelineConfigurator" src="https://user-images.githubusercontent.com/13368962/169893725-fdddb467-4bc7-4f8a-88b6-e026459a06e7.png">