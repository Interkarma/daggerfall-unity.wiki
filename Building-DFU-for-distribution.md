Daggerfall Unity has some small details that need to be taken into account when making a build for distribution to users. While Unity itself has a simple "one click build" setup, lots of minor details handled by the Unity Cloud build over the years need to be replicated by hand when building locally on a normal machine.

# Building basics

The basic process for building DFU is as follows.

1. Go into File -> Build Settings

![image](https://github.com/Interkarma/daggerfall-unity/assets/5789925/e22d3391-3e21-4baa-83e8-57a8561f0b35)

2. From Target Platform, select the platform you want to build (architecture can be selected later)
3. After Unity has done the necessary platform configuration, go to Window -> Asset Management -> Addressables -> Groups

![image](https://github.com/Interkarma/daggerfall-unity/assets/5789925/0d047b76-e671-4b3d-9edc-3339a24fed8c)

4. From the Addressables Groups, run Build -> New Build -> Default Build Script

![image](https://github.com/Interkarma/daggerfall-unity/assets/5789925/4346e3f8-1fc6-4b38-bd68-5ba7bcef4269)

5. Once building Addressables is done, go back to the Build Settings window, select your Architecture, and then Build

These 5 steps need to be repeated for each platform, in this order. 

## Output destination 

The output destination changes depending on the platform. Unity handles all three platforms differently for some reason.

- Windows: An output folder needs to be specified. Usually something like Build/Win32 or Build/Win64
- Linux: An output executable name needs to be specified, and the other files will be in the containing folder. Usually Build/Linux/DaggerfallUnity.x86_64
- OSX: An output folder needs to be specified, and its name has to be DaggerfallUnity.app. Usually Build/DaggerfallUnity.app

# Packaging

Some steps need to be taken to ensure users get files in a format consistent with previous versions. The following scripts have been created to automate some of the modifications needed for each platform. These are assumed to run on Windows, though one of the two runs in Windows Subsystem for Linux (WSL).

zip_win_builds.bat
```
@echo off

rename ".\Build\Win32\Daggerfall Unity_Data" "DaggerfallUnity_Data"
rename ".\Build\Win32\Daggerfall Unity.exe" "DaggerfallUnity.exe"
del ".\Build\dfu_windows_32bit-%1.zip"
7z a -tzip ".\Build\dfu_windows_32bit-%1.zip" ".\Build\Win32\*"
rename ".\Build\Win32\DaggerfallUnity_Data" "Daggerfall Unity_Data"
rename ".\Build\Win32\DaggerfallUnity.exe" "Daggerfall Unity.exe"

rename ".\Build\Win64\Daggerfall Unity_Data" "DaggerfallUnity_Data"
rename ".\Build\Win64\Daggerfall Unity.exe" "DaggerfallUnity.exe"
del ".\Build\dfu_windows_64bit-%1.zip"
7z a -tzip ".\Build\dfu_windows_64bit-%1.zip" ".\Build\Win64\*"
rename ".\Build\Win64\DaggerfallUnity_Data" "Daggerfall Unity_Data"
rename ".\Build\Win64\DaggerfallUnity.exe" "Daggerfall Unity.exe"
```

Open any Windows console in the base DFU folder, and run as `.\zip_win_builds.bat v1.1`. The script expects Win32 and Win64 builds under Build/Win32 and Build/Win64, and will produce dfu_win_32bit-v1.1.zip and dfu_win_64bit-v1.1.zip under Build.

This requires 7z.exe being installed and set up under the Path environment variable.

Despite Unity producing a build with the executable `Daggerfall Unity.exe`, this script ensures that the file in the zip is `DaggerfallUnity.exe`, for consistency with previous installs (same with the "Daggerfall Unity_Data" folder). This is not an issue on OSX and Linux.

zip_unix_builds.sh
```
#!/usr/bin/bash

rm -r /tmp/dfu
mkdir /tmp/dfu
cp -r Build/Linux/* /tmp/dfu
pushd /tmp/dfu
zip -r dfu_linux_64bit-$1.zip *
popd
cp /tmp/dfu/dfu_linux_64bit-$1.zip Build

rm -r /tmp/dfu
mkdir /tmp/dfu
cp -r Build/DaggerfallUnity.app /tmp/dfu
pushd /tmp/dfu
zip -r dfu_mac_universal-$1.zip *
popd
cp /tmp/dfu/dfu_mac_universal-$1.zip Build
```

TODO: Consider adding `xattr -d com.apple.quarantine DaggerfallUnity.app` to `zip_unix_builds.sh`, probably before the mac `zip`

Open any WSL console in the base DFU folder, and run as `./zip_unix_builds.bat v1.1`. The script expects OSX and Linux builds under Build/DaggerfallUnity.app and Build/Linux, and will produce dfu_mac_universal-v1.1.zip and dfu_linux_64bit-v1.1.zip under Build.

This requires `zip` being installed in your WSL setup.

The zipping is done in a Linux space in order to preserve file permissions, such as executable rights on DaggerfallUnity.x86_64. An archive format like 7z would not preserve those file permissions, and zipping in a Windows environment would ignore all the Unix file permissions too.