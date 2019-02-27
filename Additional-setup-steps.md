1. Download the native library from [here](https://github.com/xyfoo/Baidu.Android.PushService/tree/master/libbdpush) and add it into your project.
    * MyProject
      * SomeFolderName
        * armabi
          * libbdpush_v_2_9.so
        * armabi-v7a
        * arm64-v8a
        * x86
        * x86_64
1. Remove folder for the [CPU architecture](https://docs.microsoft.com/en-us/xamarin/android/app-fundamentals/cpu-architectures) that you do not need
1. Set the ```*.so``` file's build action to ```AndroidNativeLibrary```
        


