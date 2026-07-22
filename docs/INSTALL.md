# Installation Guide — Misery Executor

> Step-by-step instructions to build and run Misery from source.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Clone the Repository](#clone-the-repository)
- [Build with Visual Studio 2022](#build-with-visual-studio-2022)
- [Build with .NET CLI](#build-with-net-cli)
- [Build with JetBrains Rider](#build-with-jetbrains-rider)
- [Post-Build Setup](#post-build-setup)
- [Troubleshooting](#troubleshooting)
- [Verifying the Installation](#verifying-the-installation)

---

## Prerequisites

### Required Software

| Software | Version | Download |
|----------|---------|----------|
| Windows OS | Windows 10 (v1809+) or Windows 11 | — |
| .NET SDK | 8.0.x | [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/8.0) |
| Visual Studio 2022 | 17.8+ (Community, Pro, Enterprise) | [visualstudio.microsoft.com](https://visualstudio.microsoft.com/vs/) |
| Git | 2.40+ | [git-scm.com](https://git-scm.com/download/win) |

### Required Visual Studio Workloads

When installing Visual Studio 2022, ensure the following workloads are selected:

- **.NET Desktop Development** (required)
  - Includes Windows Forms designer
  - Includes .NET 8.0 runtime and SDK
- **Desktop Development with C++** (optional, for building native payloads)

### Verify Prerequisites

Open a terminal and run:

```bash
# Check .NET SDK version
dotnet --version
# Expected output: 8.0.x

# Check Git version
git --version
# Expected output: git version 2.40.x or higher

# Check Visual Studio
# Open Visual Studio → Help → About Microsoft Visual Studio
# Expected version: 17.8 or higher
```

---

## Clone the Repository

```bash
# Clone with HTTPS
git clone https://github.com/your-username/Misery.git

# Or clone with SSH
git clone git@github.com:your-username/Misery.git

# Navigate into the project
cd Misery
```

---

## Build with Visual Studio 2022

### Step 1: Open the Solution

1. Launch **Visual Studio 2022**
2. Click **File → Open → Project/Solution**
3. Navigate to the cloned `Misery` directory
4. Select `Misery.sln` and click **Open**

### Step 2: Restore NuGet Packages

Visual Studio should auto-restore packages on open. If not:

1. Right-click the solution in **Solution Explorer**
2. Select **Restore NuGet Packages**
3. Wait for restoration to complete (check the Output window)

Alternatively, run from the Package Manager Console:

```
Update-Package -reinstall
```

### Step 3: Set Startup Project

1. Right-click `Misery.App` in **Solution Explorer**
2. Select **Set as Startup Project**

### Step 4: Build

- **Debug Build:** Press `F5` or click the green **Start** button
- **Release Build:** Switch to `Release` configuration and press `Ctrl+F5`

### Step 5: Run

After a successful build, Misery should launch automatically. If not:

1. Navigate to `Misery\src\Misery.App\bin\Debug\net8.0-windows\`
2. Double-click `Misery.exe`

---

## Build with .NET CLI

If you prefer the command line:

```bash
# Navigate to the solution directory
cd Misery

# Restore all NuGet packages
dotnet restore

# Build the entire solution (Debug configuration)
dotnet build --configuration Debug

# Or build Release
dotnet build --configuration Release

# Run the application
dotnet run --project src/Misery.App --configuration Debug
```

### Build Output Location

| Configuration | Output Path |
|---------------|-------------|
| Debug | `src/Misery.App/bin/Debug/net8.0-windows/` |
| Release | `src/Misery.App/bin/Release/net8.0-windows/` |

### Publish as Standalone

To create a self-contained executable that doesn't require .NET 8 runtime installed:

```bash
dotnet publish src/Misery.App --configuration Release --self-contained true --runtime win-x64 -p:PublishSingleFile=true
```

This produces a single `Misery.exe` file in:
`src/Misery.App/bin/Release/net8.0-windows/win-x64/publish/`

---

## Build with JetBrains Rider

1. Launch **Rider**
2. Click **Open Solution or Project**
3. Select `Misery.sln`
4. Rider will auto-restore NuGet packages
5. Set `Misery.App` as the startup project (right-click → Run/Debug)
6. Press `Shift+F10` to run, or `F5` to debug

---

## Post-Build Setup

### Required NuGet Packages

The following packages are automatically restored during build. No manual installation is needed.

| Package | Version | Purpose |
|---------|---------|---------|
| `EasyHook` | 2.7.7097 | Managed DLL injection |
| `ScintillaNET` | 5.6.3 | Lua syntax highlighting editor |
| `Newtonsoft.Json` | 13.0.3 | JSON serialization for settings |

### Optional: Payload DLL

For the injection to work with a real Lua environment, you need a native C/C++ DLL (`Misery.Payload.dll`) that:

1. Uses EasyHook's boostrap to run inside Roblox
2. Initializes a Lua state (LuaJIT or Lua 5.1)
3. Connects to the named pipe for communication

This payload DLL is **not included** in this repository (educational template). To implement it:

1. Create a new C++ DLL project
2. Reference the EasyHook headers and libraries
3. Implement the `Run` export that EasyHook calls
4. Build and place `Misery.Payload.dll` next to `Misery.exe`

For this educational template, the injection flow is documented but the payload DLL is left as an exercise.

### Optional: Application Icon

An `app.ico` placeholder should be in `src/Misery.App/`. You can replace it with a custom icon:

1. Create a `.ico` file (256x256 recommended)
2. Place it at `src/Misery.App/app.ico`
3. Rebuild the solution

---

## Troubleshooting

### "Solution fails to build with NuGet errors"

```bash
# Clean and rebuild
dotnet clean
dotnet restore --force
dotnet build
```

Or in Visual Studio:
- **Tools → NuGet Package Manager → Package Manager Settings**
- Click **Clear All NuGet Cache(s)**
- Rebuild the solution

### "EasyHook.dll not found" at runtime

EasyHook requires native DLLs (`EasyHook32.dll` and `EasyHook64.dll`) in the output directory. These should be copied automatically by the NuGet package. If missing:

1. Check `bin/Debug/net8.0-windows/` for `EasyHook*.dll`
2. Manually copy from the NuGet cache:
   ```
   %USERPROFILE%\.nuget\packages\easyhook\2.7.7097\content\netcoreapp3.1\
   ```
3. Ensure both 32-bit and 64-bit DLLs are present

### "ScintillaNET.dll not found"

ScintillaNET requires native SciLexer DLLs. The NuGet package should include them. If missing:

```bash
dotnet restore --force
```

Or check: `bin/Debug/net8.0-windows/` for `SciLexer*.dll`

### "System.DllNotFoundException: EasyHook32.dll"

This occurs when the EasyHook native DLLs are not correctly placed. Solutions:

1. Ensure the project targets `x64` or `AnyCPU` (not `x86` only)
2. Manually place `EasyHook32.dll` and `EasyHook64.dll` next to `Misery.exe`
3. Install the Visual C++ Redistributable (vc_redist.x64.exe)

### "Windows Forms designer not loading"

If the Forms designer shows errors:

1. Ensure you're using Visual Studio 2022 (not 2019)
2. Verify `.NET Desktop Development` workload is installed
3. Restart Visual Studio
4. Run `dotnet restore` before opening the designer

---

## Verifying the Installation

### Test 1: Application Starts

1. Launch `Misery.exe`
2. You should see the dark-themed main window with:
   - Menu bar (File, Edit, View, Executor, Plugins, Help)
   - Toolbar with process selector and buttons
   - Script editor with syntax highlighting
   - Output console at the bottom
   - Plugin hub on the right

### Test 2: Script Editing

1. Type some Lua code in the editor
2. Verify syntax highlighting works (keywords are blue, strings are orange, comments are green)
3. Create a new tab (Ctrl+N)
4. Open a `.lua` file (Ctrl+O)
5. Save a script (Ctrl+S)

### Test 3: Process Detection

1. Launch Roblox and join any game
2. Click the refresh button (🔄) next to the process dropdown
3. The dropdown should list all running RobloxPlayerBeta processes

### Test 4: Settings

1. Click **View → Settings**
2. Toggle options and click Save
3. Restart the application and verify settings persist

---

## Next Steps

- Read the [API Documentation](API.md) to start building plugins
- Review [CONTRIBUTING.md](CONTRIBUTING.md) to contribute to the project
- Check [CHANGELOG.md](CHANGELOG.md) for version history

---

**Having trouble?** Open an issue on GitHub with your build logs and environment details.