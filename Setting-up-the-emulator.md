## Step 0: Get a package manager
It is recommended to use Chocolatey to install the dependencies.

[Click here to see the installation guide.](https://community.chocolatey.org/courses/installation/installing?method=installing-chocolatey)

_Note: To open an administrative PowerShell, Click Start, type "PowerShell", right-click "Windows PowerShell", and then click "Run as administrator"._

## Step 1: Install dependencies
Invoke the following commands in an administrative PowerShell:

```
choco install cmake -y --installargs 'ADD_CMAKE_TO_PATH=System'
choco install arduino-cli openssl -y
choco install visualstudio2019buildtools -y --package-parameters "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --passive --locale en-US"
```

## Step 2: Install SMCE-Godot
Go on SMCE emulator’s releases page, and [download the SMCE_gd v1.2.3 .msi installer.](https://github.com/ItJustWorksTM/smce-gd/releases/tag/v1.2.3)

_Note: Developers who are interested in car modding should [install the latest release.](https://github.com/ItJustWorksTM/smce-gd/releases)_

Run it, disregarding SmartScreen security warning (see [this picture](https://openmindsoftware.org/wp-content/uploads/smartscreen-1024x484.png) if you do not know how to ignore SmartScreen once).

## Step 3: Contemplate success
You should now find the "SMCE-Godot" app in your start menu.

***
Source: [SMCE's Windows Setup Wiki](https://github.com/ItJustWorksTM/smce-gd/wiki/Windows-setup)
