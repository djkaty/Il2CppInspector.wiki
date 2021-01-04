The load pipeline is the process that occurs when Il2CppInspector is fed an IL2CPP application, loads it and analyzes it.

Manipulating the load pipeline is the primary way to add customized decryption and de-obfuscation to Il2CppInspector.

Figure 1 below shows the loading process for a specified IL2CPP application, with plugin call sites in red.

![Figure 1. Il2CppInspector Load Pipeline](https://user-images.githubusercontent.com/4500319/103391229-98376e80-4b18-11eb-8fc3-f68bca1ef4bd.png)

Plugins which intercept the load pipeline must implement the [ILoadPipeline](https://github.com/djkaty/Il2CppInspector/blob/master/Il2CppInspector.Common/Plugins/API/V100/ILoadPipeline.cs) interface. All methods are optional and the default is to do nothing.

The [LoadPipeline example plugin](https://github.com/djkaty/Il2CppInspectorPlugins/blob/master/Examples/LoadPipeline/LoadPipelinePlugin.cs) documents the purpose of each call site and shows some of the ways you can query and manipulate the pipeline.
