## Download

- Download the latest release from [GitHub releases](https://github.com/Az-21/simplify-cli/releases/latest).
- Extract the 7zip (`.7z`) archive. I recommend creating a new folder called `Terminal` in `C:\`.
- Do not place these files under `C:\Program Files` or a folder which requires admin privileges.

## Add as System Variable

- Search 'Edit the system environment variables' from the start menu.
- Click on 'Environment Variables'.
- Under the 'User variables' (top panel), select 'Path' and click 'Edit'.
- Click on 'New' and provide the address of the folder containing `Simplify.exe`.
- If you extracted archive in `C:\Terminal`, then the folder containing `Simplify.exe` is `C:\Terminal\Simplify`.

## .NET 7 Runtime

Before running the console app, install the latest .NET 7 Runtime based on your OS and system architecture from https://dotnet.microsoft.com/en-us/download/dotnet/7.0

You can also install runtime using `winget`

```ps
winget install Microsoft.DotNet.Runtime.7
```
