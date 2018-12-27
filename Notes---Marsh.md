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

# Build all
dotnet build src/tbrpg.Utility/tbrpg.Utility.csproj
dotnet build src/tbrpg.Dice/tbrpg.Dice.csproj
dotnet build src/tbrpg.CoreRules/tbrpg.CoreRules.csproj
dotnet build src/tbrpg.SaveLoad/tbrpg.SaveLoad.csproj
dotnet build src/tbrpg.Controllers/tbrpg.Controllers.csproj
```