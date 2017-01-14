This repository is a proof of concept on how to dockerize a simple ASP.NET application.
Since I often work with PowerShell modules and I need an internal repository for testing, I chose to dockerize a **Mini NuGet Server** using the nuget package [NuGet.Server](https://www.nuget.org/packages/NuGet.Server/).

Within this repository each branch represents a certain stage in the proof of concept also matching a specific issue. 
**Compare the branch from each step with the previous one to see the code changes**.

1. [Automate the build a default container image](https://github.com/Sarafian/MiniNugetServer/issues/4). **[Done]**
  - Source code
  - Powershell automation to produce a container image **asarafian/mininugetserver**.
  - Scripts to help run the container image.
  - Branch [BuildAutomationReady](https://github.com/Sarafian/MiniNugetServer/tree/BuildAutomationReady).
1. [Run the container with dynamic apikey value](https://github.com/Sarafian/MiniNugetServer/issues/1). **[Done]**
  - The repository is enhanced with a couple of scripts to debug and run the container image.
  - The [microsoft/aspnet](https://hub.docker.com/r/microsoft/aspnet/) image depends on the [microsoft/iis](https://hub.docker.com/r/microsoft/iis/) that specifies an `ENTRYPOINT` referencing the `ServiceMonitor.exe`. The `ENTRYPOINT` is inherited to the **microsoft/aspnet** and then to **asarafian/mininugetserver**. Once the `ENTRYPOINT` is defined in a docker container file it is impossible to run something in between such as a configuration script. For this reason, I changed the referenced image to [microsoft/windowsservercore](https://hub.docker.com/r/microsoft/windowsservercore/), copied the code from the build files of [microsoft/iis](https://hub.docker.com/r/microsoft/iis/) and [microsoft/aspnet](https://hub.docker.com/r/microsoft/aspnet/) and added a `CMD` statement to a script that
    1. Stops the IIS websites.
    1. Modifies the config files.
    1. Starts the IIS websites.
    1. Executes the ServiceUser.exe.
  - Branch [DynamicApiKey](https://github.com/Sarafian/MiniNugetServer/tree/DynamicApiKey).
  - [Code changes](https://github.com/Sarafian/MiniNugetServer/compare/BuildAutomationReady...DynamicApiKey?expand=1)
  - **Please provide feedback to the solution**.
1. [Use a volume based directory for the Package folder](https://github.com/Sarafian/MiniNugetServer/issues/10). **[Done]**
  - Verified that the container could work with mounted volumes and updated the examples.
  - Branch [MountVolume](https://github.com/Sarafian/MiniNugetServer/tree/mountvolume).
  - [Code changes](https://github.com/Sarafian/MiniNugetServer/compare/DynamicApiKey...mountvolume?expand=1)
1. [Move the build/publish of the site in the docker build file](https://github.com/Sarafian/MiniNugetServer/issues/11). **[Done]**
  - Build process is moved into the container.
  - Target framework changed from **.net462** to **.net46**.
  - Docker file is structured in manner that makes easy to comment lines from the `RUN` statements.
  - Docker file and scripts are positioned with the same relative paths as when they executed from within the container.
  - The sequence is summarized like this
    1. Add the repository inside the container and copy the necessary scripts.
    1. Add the [ServiceMonitor.exe](https://github.com/Microsoft/iis-docker/blob/master/windowsservercore/ServiceMonitor.exe?raw=true)
    1. Install necessary windows features.
    1. Invoke the build and publish. This step includes installing the necessary Windows-SDK and MSBuiltTools2015
    1. Configure IIS
  - Branch [buildincontainer](https://github.com/Sarafian/MiniNugetServer/tree/buildincontainer).
  - [Code changes](https://github.com/Sarafian/MiniNugetServer/compare/mountvolume...buildincontainer?expand=1)
1. [Load balance multiple instances](https://github.com/Sarafian/MiniNugetServer/issues/9). **[Done]**
  - Branch [compose](https://github.com/Sarafian/MiniNugetServer/tree/compose).
  - [Code changes](https://github.com/Sarafian/MiniNugetServer/compare/buildincontainer...compose?expand=1)
1. [Test the image with powershell](https://github.com/Sarafian/MiniNugetServer/issues/8). **[Done]**
  - Pester scripts added.
  - Updated information on the README.
  - Branch [Pester](https://github.com/Sarafian/MiniNugetServer/tree/pester).
  - [Code changes](https://github.com/Sarafian/MiniNugetServer/compare/compose...pester?expand=1)
1. [Automate the publish process](https://github.com/Sarafian/MiniNugetServer/issues/7). **In progress**
1. [Publish the image to docker hub](https://github.com/Sarafian/MiniNugetServer/issues/8). **In progress**
