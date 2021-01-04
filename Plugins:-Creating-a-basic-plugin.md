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

More examples of basic plugins can be found in the [Examples folder](https://github.com/djkaty/Il2CppInspectorPlugins/tree/master/Examples).
