Welcome to the Baidu.Android.PushService wiki!

## Additional setup steps

1. Download the native library from [here](https://github.com/xyfoo/Baidu.Android.PushService/tree/master/libbdpush) and add it into your project.
    * MyProject
      * SomeFolderName
        * armabi
          * libbdpush_v_2_9.so
        * armabi-v7a
          * libbdpush_v_2_9.so
        * arm64-v8a
          * libbdpush_v_2_9.so
        * x86
          * libbdpush_v_2_9.so
        * x86_64
          * libbdpush_v_2_9.so
1. Remove folder for the [CPU architecture](https://docs.microsoft.com/en-us/xamarin/android/app-fundamentals/cpu-architectures) that you do not need
1. Set the ```*.so``` file's build action to ```AndroidNativeLibrary```
