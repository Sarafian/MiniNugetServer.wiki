This repository is a proof of concept on how to dockerize a simple ASP.NET application.
Since I often work with PowerShell modules and I need an internal repository for testing, I chose to dockerize a **Mini NuGet Server** using the nuget package [NuGet.Server](https://www.nuget.org/packages/NuGet.Server/).

Within this repository each branch represents a certain stage in the proof of concept also matching a specific issue. 
Use the branch compare to see the code changes.

1. [BuildAutomationReady](https://github.com/Sarafian/MiniNugetServer/tree/BuildAutomationReady) is the starting point. **[Done]**
  - Source code
  - Powershell automation to produce a container image **asarafian/mininugetserver**.
  - Scripts to help run the container image.
  - Issue [Automate the build a default container image](https://github.com/Sarafian/MiniNugetServer/issues/4).
1. [DynamicApiKey](https://github.com/Sarafian/MiniNugetServer/tree/DynamicApiKey) is the branch that allows running the image with your own configuration options. **[Done]**
  - The repository is enhanced with a couple of scripts to debug and run the container image.
  - The [microsoft/aspnet](https://hub.docker.com/r/microsoft/aspnet/) image depends on the [microsoft/iis](https://hub.docker.com/r/microsoft/iis/) that specifies an `ENTRYPOINT` referencing the `ServiceMonitor.exe`. The `ENTRYPOINT` is inherited to the **microsoft/aspnet** and then to **asarafian/mininugetserver**. Once the `ENTRYPOINT` is defined in a docker container file it is impossible to run something in between such as a configuration script. For this reason, I changed the referenced image to [microsoft/windowsservercore](https://hub.docker.com/r/microsoft/windowsservercore/), copied the code from the build files of [microsoft/iis](https://hub.docker.com/r/microsoft/iis/) and [microsoft/aspnet](https://hub.docker.com/r/microsoft/aspnet/) and added a `CMD` statement to a script that
    1. Stops the IIS websites.
    1. Modifies the config files.
    1. Starts the IIS websites.
    1. Executes the ServiceUser.exe.
  - Issue [Run the container with dynamic apikey value](https://github.com/Sarafian/MiniNugetServer/issues/1).
  - **Please provide feedback to the solution**.
1. [MountVolume](https://github.com/Sarafian/MiniNugetServer/tree/mountvolume) is the branch that showcases how to use a folder on the host as the package folder for the nuget server. **[Done]**
  - Verified that the container could work with mounted volumes and updated the examples.
  - Issue [Use a volume based directory for the Package folder](https://github.com/Sarafian/MiniNugetServer/issues/10).

