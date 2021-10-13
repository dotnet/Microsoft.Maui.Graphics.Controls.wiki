## Prerequisites

* The latest preview of Visual Studio 2022, with the required workloads.
* For **Android**, you will need the Android SDK installed as well as Android SDK Platform 30. Simplest way to get this is to install the workload and go to Tools > Android > Android SDK Manager from within Visual Studio.
* For **iOS**, require Xcode 12.3. Earlier versions won't work.

NOTE: Visual Studio for Mac support will arrive in a future release.

## Build the project

Open the GraphicsControls.sln, set GraphicsControls.Sample as started project and press F5.

You can also use the command line:

`dotnet build GraphicsControls.Sample -t:Run -f net6.0-android`

`dotnet build GraphicsControls.Sample -t:Run -f net6.0-ios`