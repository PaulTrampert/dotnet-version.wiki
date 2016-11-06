Welcome to the dotnet-version wiki!

## Commands
#### Set
Sets the version of the project.json in the current directory.
```
Usage:  set [options]

Options:
  --new-version  If specified, the new version to set in the project.json. Version must be in semver format (major.minor.patch).
  --env-var      If specified, the environment variable contianing the new version. Version must be in semver format (major.minor.patch).
  -? | -help     Show help information
```
#### Read
Prints the version in the project.json of the current directory.
```
Usage:  read [options]

Options:
  -? | -help  Show help information
```