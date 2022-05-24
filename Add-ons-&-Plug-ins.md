Add-ons and Plug-ins are the programs that can be selected during Pipeline Configuration. Plug-ins differ from Add-ons in the sense that they only require user input at the start while Add-ons act as a wrapper around a program where the user provides continuous more in-depth input. 
A simple example of a Plug-in would be texture baking or automatic LOD creation. Here the user provides only the starting parameters, like texture size or triangle count, the rest is done by the computer. An Add-on on the other hand enables the user to import and export the inputs and outputs from within a program like Blender or Substance Painter, essentially needing more than the starting parameters to work and no automation is possible.

# Installing & Registering
Before registering Add-ons the Main Application needs to be started at least once to set up certain prerequisites. After this, Add-ons can usually be installed like any other Python extension of the Program.

### Blender Add-on
Before installing the Blender Add-on, the PyQt-Path has to be set in the `__init__.py` file in the `BlenderAddon` folder. Simply copy the path to the site-packages folder in the local python environment `...\GameAssetPipelineProgram\venv\Lib\site-packages` and replace the existing string in line 11 at the PyQt_path variable.
Then the `BlenderAddon` Folder needs to be renamed to `GAPA` and put into a zip Archive of the same name. This file can then be used to install the Add-on as any other Blender Add-on.

### Substance Painter Add-on
Open the plugins folder of Painter. This can be done by opening the Python Menu at the top Menu bar and selecting the `Plugins` Folder. There, open the plugins folder and create a folder called `GAPA`. Then copy the contents of the 'SubstancePainterAddon` folder into it. Lastly, in Substance Painter click the Reload Plugins Option in the Python Menu and enable the appearing GAPA Add-on.

### Registering Add-ons
After installing the Add-ons and enabling them, registering should happen automatically and they should now be accessible during Pipeline Configuration. Note that currently only one version of a Program is supported. This means, that having multiple installs of the same program being accessed in Pipeline Creation is not supported.

### Plug-ins
New Plug-ins are automatically added as soon as they are put into the `MainApplication\Plugins` folder.

# Using Add-ons
After configuring a Pipeline and assigning it to an Asset, you can use Add-ons to export for the steps that use the Program the Add-on is part of. This is done by selecting the `GAPA Export` or `GAPA Import` Option in the File Menu at the top, depending on whether you want to import the files needed for the current step or export for the outputs of the step. This then works simply by searching for the Asset in the Asset Browser and selecting the correct step. Then either the Import Button or the Publish Button can be clicked respectively. For some Add-ons an output that will be exported needs to be selected, as is the case with the Blender Add-on.
Note, that importing and publishing can only happen if all outputs connected to the inputs of the step have been published.

# Using Plug-ins
Plug-ins can be started by right-clicking a step that uses a plugin as a program and selecting the `Run Plugin...` option. This will open up a dialog where settings can be changed every time the Plugin is executed. These settings can then be saved or the plugin can be executed, also saving the current settings.