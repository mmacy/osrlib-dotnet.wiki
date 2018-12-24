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