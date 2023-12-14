## Prepare

First, you need to open developer mode. It's a pre-condition to install msixbundle app by sideloading. Otherwise, your device only can install msixbudle app provided by Microsoft Store.

Please follow these steps to switch on `Developer Mode`.

1. Open `Setting`
2. For Win11, please turn to `Privacy and Security` page. For Win10, please turn to `Update and Safety` page. For Win11 23H2 or higher, please turn to `System` page.
3. Choose `Developer Mode` option, turn on developer mode and wait for system installing some neccessary components.
4. For Win10, you need to tick `Install application from any source(including loose file registration)` option in advance.
5. Roll down and find PowerShell section, tick `` and `apply` . 

---

## Download software package

1. Browse [Release](https://github.com/StandardL/FireYolov8.NET/releases) page.
2. Find the version with `Latest` label, which is normally the latest version and it's more stable. Then, find `Assets` section in this version and download the package named `FireDetectionForWindows_{Version}.zip`

---

## Use PowerShell to install[Recommended]

Advantage: Install by ps script, which is more convenience.

1. Unzip the package downloaded in previous step.
2. Find `install.ps1` script in unzipped folder.
3. Right click this script file and choose `Use PowerShell` to run.
4. Follow tips to install certification providedby developer, and wait for installation.
5. Find `FireDectection For Windows` in Start Menu, click it and launch.

>
> This installation guide is referred to [哔哩.uwp](https://github.com/Richasy/Bili.Uwp/wiki/%E4%B8%8B%E8%BD%BD%E5%B9%B6%E5%AE%89%E8%A3%85%E5%93%94%E5%93%A9%E7%9A%84%E8%AF%A6%E7%BB%86%E8%AF%B4%E6%98%8E)
>