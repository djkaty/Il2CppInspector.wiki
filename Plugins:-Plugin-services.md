## Plugin services ([PluginServices](https://github.com/djkaty/Il2CppInspector/blob/master/Il2CppInspector.Common/Plugins/API/PluginServices.cs))

Il2CppInspector provides some APIs for plugins that are not available when creating standalone applications. These can be obtained for your plugin as follows:

```cs
var services = PluginServices.For(this);
```

### Status updates

You can report the current status of long-running operations back to the calling application (including the Il2CppInspector CLI and GUI). These will be displayed in the interface.

Report status as follows:

```cs
services.StatusUpdate("Doing something that takes a while")
```
