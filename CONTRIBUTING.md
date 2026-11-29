# Contributing to Hold the Line

## Report a Bug

Open a [GitHub issue](https://github.com/GKJ-Super-Fantasy-Kingdom/hold-the-line/issues) with the mod, game, and BepInEx versions, your kingdom and day, and the steps to reproduce the problem. Include the relevant log excerpt. For interface or input issues, include the UI scale and whether you used a controller or keyboard and mouse.

## Build and Test

Use the .NET SDK, Python 3, a reviewed Super Fantasy Kingdom build, and a BepInEx 5 profile. Set both paths in the PowerShell session that runs the build and packaging recipe.

~~~powershell
$env:GameDir = 'C:/path/to/Super Fantasy Kingdom'
$env:ProfileDir = 'C:/path/to/BepInEx profile'
dotnet build HoldTheLine.csproj -c Release
python package.py
~~~

Use the game directory containing `Super Fantasy Kingdom_Data/Managed` and the profile directory containing `BepInEx/core`. Individual builds accept `-p:GameDir=…` and `-p:ProfileDir=…`. Install any Python dependencies required by the package recipe. See the [test directory](tests) for this mod’s checks. Live playtests use a reviewed private player and copied saves.

## Submit a Change

Fork the repository, create a branch, and describe how to build and test your change. Use the assemblies from your own game installation and BepInEx profile as build references. Keep game binaries, save files, and local build output out of commits.

Describe the player-visible change in your pull request. List the checks you ran and, where relevant, which controller actions and UI scales you tested.

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for each commit. Start the subject with a type, an optional scope, and a short description. Use an exclamation mark before the colon for a breaking change.

Examples include `feat(ui): show controller prompts`, `fix(save): restore the current day`, and `chore: update build tooling`.

Accepted types are `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. Use the same format for pull request titles so GitHub can use the title as the merge or squash commit subject.
