```console
# Create new assembly
dotnet new classlib -n tbrpg.CoreRules -o tbrpg.CoreRules -f netstandard2.0

# Add project reference
cd tbrpg.CoreRules
dotnet add reference ../tbrpg.Dice/tbrpg.Dice.csproj

# Add NuGet project reference
dotnet add package Newtonsoft.Json

# Build assembly
dotnet build
```

Create solution and build:

```Console
$ dotnet new sln
The template "Solution File" was created successfully.
$ mv src.sln tbrpg.sln
$ dotnet sln tbrpg.sln add **/*.csproj
Project `tbrpg.Controllers/tbrpg.Controllers.csproj` added to the solution.
Project `tbrpg.CoreRules/tbrpg.CoreRules.csproj` added to the solution.
Project `tbrpg.Dice/tbrpg.Dice.csproj` added to the solution.
Project `tbrpg.SaveLoad/tbrpg.SaveLoad.csproj` added to the solution.
Project `tbrpg.Utility/tbrpg.Utility.csproj` added to the solution.
$ dotnet build tbrpg.sln
...builds...
```