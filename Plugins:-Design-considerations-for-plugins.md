## Design considerations for plugins

### One plugin is one instance

Your plugin is loaded once when Il2CppInspector initializes, but standalone applications can create multiple instances of Il2CppInspector with multiple sets of plugins. Therefore you cannot assume there will only ever be one instance of your plugin at any one time. For this reason, do not use static constructors or members in your plugin except for `const` literals. Also avoid using the [singleton pattern](https://refactoring.guru/design-patterns/singleton/csharp/example#:~:text=Singleton%20is%20a%20creational%20design,and%20cons%20as%20global%20variables.). 

### Throw exceptions on failure

The expected behaviour is that plugins should throw exceptions if an unexpected circumstance arises. Il2CppInspector will deal with these exceptions gracefully, reporting an error to the user and/or disabling the plugin as appropriate. The exact exception type does not matter as long as it derives from `System.Exception`. This behaviour holds for all properties and methods implemented by the plugin.

### Assume that your plugin is enabled even if not in use

The GUI saves the state of plugins between sessions. In addition, plugins are designed to be chained with multiple plugins performing their own operations on the same interface hook. Hooks are executed on enabled plugins in the order they are displayed in the GUI (which can be rearranged by the user) or the order their arguments are supplied via the CLI.

This has two main consequences:

#### 1. Never prevent execution of later plugins unless absolutely necessary

The `IPluginEventInfo` member passed to each hook has a `FullyProcessed` member flag which can be set to `true` to prevent any further plugins from executing on the current hook. **Never** set this - even if your workload completes successfully - unless allowing additional plugins to perform processing would cause a crash due to the way you have modified the data.

#### 2. Only take workloads that your plugin is designed to process

If your plugin is only designed to work with certain kinds of IL2CPP application, you should check at the earliest possible hook whether the user-supplied application is one that the plugin can process. If not, all subsequent hook calls should be ignored. This can be implemented using a private boolean field as follows:

```cs
public class MyPlugin : IPlugin, ILoadPipeline
{
  // ...

  // This flag denotes whether we are processing the current IL2CPP application
  private bool isOurs;

  // This executes every time the user requests to load a new IL2CPP application
  public void LoadPipelineStarting(PluginLoadPipelineStartingEventInfo info) {
    isOurs = true;
  }

  // In this example, we use this as the earliest hook to determine whether we will process the IL2CPP application
  public void PostProcessPackage(Il2CppInspector package, PluginPostProcessPackageEventInfo info) {
    if (! /* some checks */ ) {
      isOurs = false;
      return;
    }
  }

  // In hooks we use afterwards, we check the flag before doing anything
  public void PostProcessTypeModel(TypeModel model, PluginPostProcessTypeModelEventInfo info) {
    if (!isOurs)
      return;
  }
}
```
