Plug-ins are simple Python scripts that add another program that only needs starting parameters in order to work.

A Plugin is structured the following way:

    `PluginFolder
    -- __init__.py
    -- ...`


The `__init__.py` file needs to import the `pluginAPI` module and must to contain 3 functions:
1. `get_file_path() -> Path`
2. `register_settings() -> pluginAPI.PluginSettings`
3. `run(import_data: dict, export_data: dict, settings: dict, config_name: str) -> None`

### get_file_path
This is basically boilerplate code to get the path to the __init__.py file.
It needs to contain the following code snippet: `return Path(os.path.abspath(__file__))`

### register_settings
This function is responsible for generating the settings that can be adjusted at various locations in the tool and the Add-ons.
First, a `pluginAPI.PluginSettings` object needs to be created. here a path to a folder containing configuration files can be added by adding `config_dir=path_to_folder` to the constructor. Then the export data types need to be set. These are the suffixes of the file types that can be exported by the plugin, such as `tga` or `png`. Note: Do not put a period before the suffix.
Then different widgets can be added to different locations of settings. The different locations are the following:
1. pluginAPI.SettingsEnum.GLOBAL: These are the settings local to your machine and will be visible when navigating to the Settings Tab and opening clicking on the Settings Button of the corresponding Plug-in.
2. pluginAPI.SettingsEnum.PROJECT: Settings local to the currently open project. Visible in the Project Settings Tab in another Sidebar Tab named after the Plugin.
3. pluginAPI.SettingsEnum.PIPELINE: Per Pipeline Settings, that can not be changed after the Pipeline has been created. Visible when configuring a Pipeline below the Config drop-down selection.
4. pluginAPI.SettingsEnum.ASSET: Per Asset Settings, which can be changed each time the plugin is run and will be saved on a per Asset basis.

### run
The Run function contains the functionality of the plugin, e.g. starting xNormal with the current parameters. For this, the parameters provide options to let the Plug-in run correctly. 
`import_data` and `export_data` contain paths for the files that need to be imported and exported respectively. They also contain data to which output and output set they belong. the settings input provides the data set by the user in the different settings locations, which has been templated in the `register_settings` function. Lastly, the config name can be used to load the config file and match the outputs with the data there to match certain parameters tied to specific inputs.
