This repository is a proof of concept on how to dockerize a simple ASP.NET application.
Since I often work with PowerShell modules and I need an internal repository for testing, I chose to dockerize a **Mini NuGet Server** using the nuget package [NuGet.Server](https://www.nuget.org/packages/NuGet.Server/).

Within this repository each branch represents a certain stage in the proof of concept. 
Use the branch compare to see the code changes.

1. [BuildAutomationReady](https://github.com/Sarafian/MiniNugetServer/tree/BuildAutomationReady) is the starting point. **[Done]**
  - Source code
  - Powershell automation to produce a container image **asarafian/mininugetserver**.
  - Scripts to help run the container image.
  - Issue [Automate the build a default container image](https://github.com/Sarafian/MiniNugetServer/issues/4).
2. [DynamicApiKey](https://github.com/Sarafian/MiniNugetServer/tree/DynamicApiKey) is the branch that allows running the image with your own configuration options. **[In progress]**
  - Issue [Run the container with dynamic apikey value](https://github.com/Sarafian/MiniNugetServer/issues/1).

