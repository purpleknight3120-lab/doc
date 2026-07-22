# Misery - Roblox Lua Executor

> ⚠ **DISCLAIMER:** This project is for **educational purposes only**. Using third-party tools to modify Roblox client behavior may violate Roblox's Terms of Service. The developers are not responsible for any misuse of this software. Use at your own risk and only in accordance with Roblox's policies.

![Misery Screenshot](images/screenshot.png)

## Overview

Misery is a feature-rich, open-source Roblox Lua script executor built with C# and .NET 8. It features a clean dark-themed Windows Forms UI, a robust plugin API, Lua syntax highlighting via ScintillaNET, and managed injection using EasyHook.

### Key Features

- **Dark-Themed UI** — Modern, flat design with customizable settings
- **Syntax Highlighting** — Lua language highlighting with ScintillaNET editor
- **Multi-Tab Editor** — Work on multiple scripts simultaneously
- **Process Selector** — Auto-detects RobloxPlayerBeta.exe processes
- **Managed Injection** — EasyHook-based DLL injection with named pipe communication
- **Output Console** — Real-time script output and error display
- **Plugin API** — Extensible public API for third-party plugins
- **Auto-Inject & Auto-Execute** — Optional automatic injection and script execution
- **Settings Persistence** — Remembers window position, last scripts, and preferences
- **Hotkey Support** — F5 to execute, Ctrl+S to save, and many more

## Architecture

```
Misery/
├── Misery.sln                 # Solution file
├── src/
│   ├── Misery.App/            # Windows Forms main application
│   ├── Misery.Core/           # Core injection and scripting logic
│   ├── Misery.API/            # Public API for plugins
│   └── ExamplePlugin/         # Sample plugin demo
├── docs/                      # Documentation (you are here)
└── libs/                      # Third-party licenses and dependencies
```

## Prerequisites

- **Windows 10 or later** (64-bit recommended)
- **.NET 8 SDK** ([download](https://dotnet.microsoft.com/download/dotnet/8.0))
- **Visual Studio 2022** (Community, Professional, or Enterprise)
  - Or **JetBrains Rider** 2023.3+
- **NuGet Package Manager** (included with Visual Studio)

## Quick Start

### Build from Source

```bash
# 1. Clone the repository
git clone https://github.com/your-username/Misery.git
cd Misery

# 2. Restore NuGet packages
dotnet restore

# 3. Build the solution
dotnet build --configuration Release

# 4. Run the application
dotnet run --project src/Misery.App --configuration Release
```

### Using Visual Studio 2022

1. Open `Misery.sln` in Visual Studio 2022
2. Right-click the solution → **Restore NuGet Packages**
3. Set `Misery.App` as the startup project
4. Press **F5** to build and run

## Usage

1. **Launch Roblox** and join any game
2. **Open Misery** — it should automatically detect running Roblox processes
3. **Select a process** from the dropdown and click **Inject** (or press `Ctrl+I`)
4. **Write or open** a Lua script in the editor
5. **Click Execute** (or press `F5`) to run the script
6. **View output** in the console panel at the bottom

### Example Script

```lua
-- Simple Hello World
print("Hello from Misery!")

-- Manipulate the game
local player = game:GetService("Players").LocalPlayer
print("Player: " .. player.Name)

-- Example: Give yourself walk speed boost
local char = player.Character
if char then
    local humanoid = char:FindFirstChild("Humanoid")
    if humanoid then
        humanoid.WalkSpeed = 50
        print("WalkSpeed set to 50!")
    end
end
```

## Plugin Development

Misery supports a robust plugin system. See [API.md](API.md) for full documentation.

```csharp
[MiseryPlugin("MyPlugin", "1.0.0", "YourName", "Description")]
public class MyPlugin : IMiseryPlugin
{
    public void OnLoad(IMiseryAPI api) { }
    public void OnUnload() { }
    public void OnExecute(string script) { }
    public IEnumerable<ToolStripItem> GetMenuItems() { return Array.Empty<ToolStripItem>(); }
}
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

## Acknowledgments

- [ScintillaNET](https://github.com/jacobslusser/ScintillaNET) — Syntax highlighting editor component
- [EasyHook](https://easyhook.github.io/) — Managed Windows API hooking library
- [Newtonsoft.Json](https://www.newtonsoft.com/json) — JSON framework for .NET

---

**Made with ❤️ for the educational community.**