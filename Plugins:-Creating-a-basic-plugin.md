## Plugin definition ([IPlugin](https://github.com/djkaty/Il2CppInspector/blob/master/Il2CppInspector.Common/Plugins/API/V100/IPlugin.cs))

A plugin is a single class which implements `IPlugin`. This interface provides basic details about the plugin and looks like this:

```cs
using Il2CppInspector.PluginAPI.V100;

namespace MyPlugin
{
    public class ExamplePlugin : IPlugin
    {
        // The ID that will be used to load the plugin from the command-line, ie. --plugins "myplugin"
        public string Id => "myplugin";

        // The full name of the plugin
        public string Name => "Baby's first plugin";

        // The nickname of the plugin author
        public string Author => "l33t-h4x0r-42069blazeitxxx"; 

        // The version of the plugin. Always use version numbers in increasing lexical order when you create a new version.
        public string Version => "1.0";

        // A description of what the plugin does
        public string Description => "Performs some kind of action on an IL2CPP application";

        // No options
        public List<IPluginOption> Options => null;
    }
}
```

[See complete example](https://github.com/djkaty/Il2CppInspectorPlugins/blob/master/Examples/StringLiterals-ROT/Example.cs)

## Initialization

A single plugin object is instantiated for the entire lifetime of Il2CppInspector. Plugins are only reloaded if the user clicks _Refresh_ in the GUI.

One-time initialization of plugins should be performed in the plugin's (optional) public parameterless instance constructor:

```cs
public class ExamplePlugin : IPlugin
{
    public ExamplePlugin() {
        // put your one-time initialization code here
    }
}
```

**NOTE:** This initialization is performed when the plugin is loaded at application startup, **not** when the user imports an IL2CPP application. If you need to perform per-import initialization (ie. setup that should be done each time a new IL2CPP application is loaded), use [`ILoadPipeline.LoadPipelineStarting`](https://github.com/djkaty/Il2CppInspector/blob/382495d0c796a66e6486d358da948bb3b7567a58/Il2CppInspector.Common/Plugins/API/V100/ILoadPipeline.cs#L25) instead.

## Options ([IPluginOption](https://github.com/djkaty/Il2CppInspector/blob/master/Il2CppInspector.Common/Plugins/API/V100/IPluginOption.cs))

Plugins can have user-supplied options that are exposed via the CLI and GUI. All options implement `IPluginOption`. Il2CppInspector includes built-in support for freeform text, numbers (with optional hex format), booleans, file/folder paths, multiple choice and enums:

```cs
PluginOptionText
PluginOptionNumber<T>
PluginOptionBoolean
PluginOptionFilePath
PluginOptionChoice<T>
```

Create a basic option as follows:

```cs
private PluginOptionNumber<int> numberOption = new PluginOptionNumber<int> {
  Name = "number",
  Description = "A numeric option"
}
```

Each option should be a private member field of your plugin class. Use the `Options` member to register all options with Il2CppInspector:

```cs
public List<IPluginOption> Options => new List<IPluginOption> { firstOption, secondOption, ... };
```

Access current option values by reading the `Value` property of each option, eg. `numberOption.Value`.

### Default values

If an option has a default value, set `Value = X` where `X` is the default value of the option.

### Required options

If an option must be specified, set `Required = true`.

### Display and built-in validation

Some option types have a `Style` property.

For numbers, set `Style = PluginOptionNumberStyle.Hex` to force a number to be entered and validated as a hex string.

For choices, set `Style = PluginOptionChoiceStyle.List` to change the GUI display from a drop-down box to a list of radio buttons.

For file paths, the `MustExist`, `MustNotExist`, `IsFolder` and `AllowedExtensions` properties can be used to enforce the corresponding validation.

### Validation

Il2CppInspector will validate numbers, file paths and choices automatically. Use the `Validate` lambda property to add custom validation. Throw an exception if the value is invalid, eg:

```cs
private PluginOptionNumber<int> numberOption = new PluginOptionNumber<int> {
  Name = "number",
  Description = "A numeric option",
  Validate = n => n >= 1 && n <= 10? true : throw new ArgumentException("Number must be between 1 and 10")
}
```

### Dependent options

For the GUI, you can cause options to be enabled or disabled based on the state of other options or parameters. This should be done in the plugin's constructor:

```cs
private PluginOptionNumber<int> number1 = new PluginOptionNumber<int> {
  Name = "number1",
  Description = "A numeric option",
}

private PluginOptionNumber<int> number2 = new PluginOptionNumber<int> {
  Name = "number2",
  Description = "Another numeric option",
}

public ExamplePlugin() {
  number2.If = () => number1 > 100;
}
```

The option for `number2` will only be enabled in the GUI if the value of `number1` is greater than 100.

### Option change notification ([IPlugin.OptionsChanged](https://github.com/djkaty/Il2CppInspector/blob/382495d0c796a66e6486d358da948bb3b7567a58/Il2CppInspector.Common/Plugins/API/V100/IPlugin.cs#L53))

Il2CppInspector updates options by calling the option's `Value` property setter, overwriting the default options with user-specified values. If you would like to receive a notification when options are updated, [implement `IPlugin.OptionsChanged`](https://github.com/djkaty/Il2CppInspectorPlugins/blob/72b4daa463fde14a58d3f3d03718270665388035/Examples/Options-And-Validation/Example.cs#L196)

See a [complete example of using options](https://github.com/djkaty/Il2CppInspectorPlugins/blob/master/Examples/Options-And-Validation/Example.cs).

## Examples and source code documentation

All of the available interface members have XML documentation available. [See all interface definitions](https://github.com/djkaty/Il2CppInspector/tree/master/Il2CppInspector.Common/Plugins/API/V100).

More examples of basic plugins can be found in the [Examples folder](https://github.com/djkaty/Il2CppInspectorPlugins/tree/master/Examples).
