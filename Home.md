# Aurora MVPVM Framework

## Getting Started

To create an MVPVM application with Aurora:

1. Create a new WPF Application Project and Solution called Aurora.DemoApp
2. Install the Aurora.AppHost Nuget Package: `Install-Package Aurora.AppHost Aurora.DemoApp`
   (Note: When prompted select 'Yes' to overwrite existing files)

To add a new module:

1. Create a new WPF User Control Library called Aurora.DemoApp.Module
2. Install the Aurora.Module Nuget Package: `Install-Package Aurora.Module Aurora.DemoApp.Module`
3. Add a project reference in Aurora.DemoApp to Aurora.DemoApp.Module
4. Load the module in the Bootstrapper - add the line: 
   `yield return typeof(Aurora.DemoApp.Module.ModuleBootstrapper);` to the `GetModules()` method of Bootstrapper.cs.

[Project Structure](Project-Structure)
