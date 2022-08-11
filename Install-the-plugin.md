# Unreal Marketplace

The plugin `Outliner Shortcuts` is available on the **Unreal Marketplace** at this address:  
https://www.unrealengine.com/marketplace/en-US/product/outliner-shortcuts  
This should be the preferred method of installing the plugin.  
  
If you encounter any issue or if you would like to install the plugin from the source code, please follow the instructions below.

# Install the plugin from Github

By following these instructions, you will be compiling the plugin for one particular project.

1. Download the plugin from the [Github Page](https://github.com/Voulz/OutlinerShortcuts).  
Depending on what you want to do, you can either download the latest `Release` from the sidebar or from the [Releases page](https://github.com/Voulz/OutlinerShortcuts/releases), or you can download the whole source code of the branch of your choice:  
[[/images/Installation/DownloadFromGithub.png]]  

2. Open `Unreal Engine 5` and create a new `C++ Project`.  
For this demonstration, I will create a new project using the `First Person Template` under `Games`, name it `OutlinerTest` and locate it in the folder `C:\Unreal Projects\`:  
[[/images/Installation/NewCppProject.png]]  

3. Once it is compiled and ready, **close the project** and open the newly created `Project Folder` (in my case located at `C:\Unreal Projects\OutlinerTest`) and create a new folder called `Plugins`:  
[[/images/Installation/NewPluginsFolder.png]]  

4. Inside this folder, copy the content of the zip you have downloaded and ensure the folder is called `Outliner Shortcuts`:  
[[/images/Installation/PluginsFolderContent.png]]  
[[/images/Installation/PluginsOutlinerFolderContent.png]]  
*Please note that the exact content of the `Outliner Shortcuts` folder will depend on what version you downloaded.*  

5. You can now open the project with UE5.  
It will then ask you to rebuild the modules and click Yes:  
[[/images/Installation/MissingModules.png]]  

6. Once done, the project will open and ensure the plugin is activated under `Edit > Plugins`.
[[/images/Installation/UEPluginsPage.png]]  

7. You can now use the plugin as described on [this page](https://github.com/Voulz/OutlinerShortcuts/wiki).

If you followed these steps, the plugin would only be available for this particular project. If you want to use it on other projects, you can either install it to the Engine as described below, or you can copy the `Plugins` folder from the project you just compiled (in my case located at `C:\Unreal Projects\OutlinerTest\Plugins`) to another project folder and it will be available.

# Move the plugin to the Engine

> To install the plugin to the Engine, **it is recommended to get it from the Unreal Marketplace** and not by installing it as per the following instructions.  

After having followed the instructions to install the plugin from Github, close all instances of the `Unreal Editor`, and copy the `Outliner Shortcuts` plugin folder to the Engine plugin folder, which should be located at `C:\Program Files\Epic Games\UE_5.0\Engine\Plugins\Marketplace`. If the `Marketplace` folder is not present, you can create it yourself.  
[[/images/Installation/EnginePluginsFolder.png]]  