# Misery Public API Reference

> Complete reference for the Misery plugin API. Use this guide to create custom plugins that extend the executor's functionality.

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [IMiseryPlugin Interface](#imiseryplugin-interface)
- [IMiseryAPI Interface](#imiseryapi-interface)
- [MiseryPluginAttribute](#miserypluginattribute)
- [Events](#events)
- [Code Examples](#code-examples)
  - [Creating a Simple Plugin](#creating-a-simple-plugin)
  - [Executing a Script Programmatically](#executing-a-script-programmatically)
  - [Responding to Events](#responding-to-events)
  - [Adding Custom Menu Items](#adding-custom-menu-items)
- [Injection & Execution Lifecycle](#injection--execution-lifecycle)
- [Error Handling](#error-handling)
- [Best Practices](#best-practices)

---

## Overview

The Misery API provides a clean, documented interface for extending the executor with custom plugins. Plugins are .NET assemblies that implement the `IMiseryPlugin` interface and are decorated with the `MiseryPluginAttribute`. At runtime, Misery discovers and loads plugins, calling lifecycle methods and providing access to the core API.

### Core Assemblies

| Assembly | Purpose |
|----------|---------|
| `Misery.API.dll` | Public interfaces and classes for plugin development |
| `Misery.Core.dll` | Internal injection, scripting, and communication logic |
| `Misery.exe` | The main Windows Forms application |

Plugins only need to reference `Misery.API.dll`.

---

## Getting Started

### Prerequisites

- .NET 8 SDK
- Reference to `Misery.API.dll` in your project

### Project File

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="Misery.API">
      <HintPath>..\Misery\bin\Release\net8.0-windows\Misery.API.dll</HintPath>
    </Reference>
  </ItemGroup>
</Project>
```

### Plugin Discovery

Place your compiled plugin DLL (e.g., `MyPlugin.dll`) in the `Plugins/` folder next to `Misery.exe`. Misery will automatically load all compatible assemblies on startup.

---

## IMiseryPlugin Interface

Every plugin must implement this interface.

```csharp
namespace Misery.API.Interfaces
{
    public interface IMiseryPlugin
    {
        void OnLoad(IMiseryAPI api);
        void OnUnload();
        void OnExecute(string script);
        IEnumerable<ToolStripItem> GetMenuItems();
    }
}
```

### Method Reference

#### `void OnLoad(IMiseryAPI api)`

Called once when the plugin is loaded and registered. Use this to:
- Store the API reference for later use
- Subscribe to events
- Initialize plugin resources
- Log startup messages

**Parameters:**
- `api` — The core API instance. **Store this reference** to interact with Misery throughout your plugin's lifetime.

```csharp
private IMiseryAPI? _api;

public void OnLoad(IMiseryAPI api)
{
    _api = api;
    _api.Log("MyPlugin loaded!");
    _api.InjectionStatusChanged += OnInjectionChanged;
}
```

---

#### `void OnUnload()`

Called when the plugin is being unloaded or the application is shutting down. Use this to:
- Unsubscribe from events
- Release unmanaged resources
- Save plugin-specific state
- Log shutdown messages

```csharp
public void OnUnload()
{
    if (_api != null)
        _api.InjectionStatusChanged -= OnInjectionChanged;
    _api?.Log("MyPlugin unloaded.");
    _api = null;
}
```

---

#### `void OnExecute(string script)`

Called **synchronously** before every script execution. Plugins can:
- Inspect the script content
- Log execution events
- Modify or reject the script (advanced)
- Track execution statistics

**Parameters:**
- `script` — The complete Lua script about to be executed.

> ⚠ **Warning:** This method runs synchronously on the execution thread. Avoid long-running operations.

```csharp
public void OnExecute(string script)
{
    _api?.Log($"[MyPlugin] Executing {script.Length}-char script.");
    if (script.Contains("forbidden_keyword"))
    {
        _api?.Log("[MyPlugin] Warning: Script contains forbidden keyword!", isError: true);
    }
}
```

---

#### `IEnumerable<ToolStripItem> GetMenuItems()`

Returns custom menu items to be added to the "Plugins" menu. Called once when the plugin is loaded.

```csharp
public IEnumerable<ToolStripItem> GetMenuItems()
{
    var item = new ToolStripMenuItem("My Action");
    item.Click += (s, e) => _api?.Log("Action triggered!");
    return new[] { item };
}
```

---

## IMiseryAPI Interface

The core API surface injected into every plugin.

```csharp
namespace Misery.API.Interfaces
{
    public interface IMiseryAPI
    {
        // Core Operations
        Task ExecuteScriptAsync(string script);
        Task InjectAsync(int processId);
        Task StopExecutionAsync();
        void Detach();

        // State
        bool IsInjected { get; }
        InjectionStatus InjectionStatus { get; }
        IEnumerable<Process> GetRobloxProcesses();

        // Plugin Management
        void RegisterPlugin(IMiseryPlugin plugin);
        void UnregisterPlugin(IMiseryPlugin plugin);

        // Output
        void Log(string message, bool isError = false);
        void ClearOutput();

        // Events
        event EventHandler<ScriptExecutedEventArgs>? ScriptExecuted;
        event EventHandler<InjectionStatusChangedEventArgs>? InjectionStatusChanged;
        event EventHandler<OutputReceivedEventArgs>? OutputReceived;
        event EventHandler? ProcessExited;
    }
}
```

### Method Reference

#### `Task ExecuteScriptAsync(string script)`

Executes a Lua script in the injected Roblox process asynchronously.

```csharp
await _api.ExecuteScriptAsync("print('Hello from plugin!')");
```

**Throws:** `InvalidOperationException` if not injected.

---

#### `Task InjectAsync(int processId)`

Programmatically injects into a Roblox process.

```csharp
var processes = _api.GetRobloxProcesses();
if (processes.Any())
{
    await _api.InjectAsync(processes.First().Id);
}
```

---

#### `Task StopExecutionAsync()`

Stops any currently running scripts in the injected process.

```csharp
await _api.StopExecutionAsync();
```

---

#### `void Detach()`

Detaches from the currently injected process.

```csharp
_api.Detach();
```

---

#### `void Log(string message, bool isError = false)`

Writes a message to the output console.

```csharp
_api.Log("Information message");
_api.Log("Error occurred!", isError: true);
```

---

#### `void ClearOutput()`

Clears the output console.

```csharp
_api.ClearOutput();
```

---

#### `IEnumerable<Process> GetRobloxProcesses()`

Returns all currently running RobloxPlayerBeta processes.

```csharp
foreach (var proc in _api.GetRobloxProcesses())
{
    _api.Log($"Found Roblox: PID={proc.Id}, Title={proc.MainWindowTitle}");
}
```

---

#### `bool IsInjected`

Gets whether the executor is currently injected and connected.

```csharp
if (_api.IsInjected)
{
    await _api.ExecuteScriptAsync("print('ready')");
}
```

---

#### `InjectionStatus InjectionStatus`

Gets the current injection state as an enum.

| Value | Description |
|-------|-------------|
| `NotInjected` | No injection attempted |
| `Injecting` | Injection in progress |
| `Injected` | Successfully connected |
| `Failed` | Injection failed |
| `Detached` | Process exited or detached |

---

## MiseryPluginAttribute

Applied to the plugin class to provide metadata.

```csharp
[AttributeUsage(AttributeTargets.Class)]
public class MiseryPluginAttribute : Attribute
{
    public string Name { get; }
    public string Version { get; }
    public string Author { get; }
    public string Description { get; }

    public MiseryPluginAttribute(string name, string version, string author, string description);
}
```

### Example

```csharp
[MiseryPlugin("My Awesome Plugin", "1.2.0", "JaneDoe", "Adds cool features to Misery.")]
public class MyPlugin : IMiseryPlugin { ... }
```

---

## Events

### ScriptExecuted

Fires after a script completes execution (success or failure).

```csharp
_api.ScriptExecuted += (s, e) =>
{
    _api.Log($"Script '{e.SourceName}' finished. Success={e.Success}, Duration={e.Duration.TotalMilliseconds}ms");
    if (e.Error != null)
        _api.Log($"Error: {e.Error}", isError: true);
};
```

**EventArgs Properties:**
- `SourceName` — Name of the script source
- `Script` — The script that was executed
- `Success` — Whether execution was successful
- `Duration` — How long execution took
- `Error` — Error message if execution failed
- `Timestamp` — When execution completed

---

### InjectionStatusChanged

Fires when the injection state changes.

```csharp
_api.InjectionStatusChanged += (s, e) =>
{
    _api.Log($"Injection: {e.OldStatus} → {e.NewStatus}");
    if (e.NewStatus == InjectionStatus.Injected)
        _api.Log("Successfully injected!", isError: false);
};
```

**EventArgs Properties:**
- `OldStatus` — Previous injection status
- `NewStatus` — New injection status
- `Message` — Description of the change

---

### OutputReceived

Fires for every line of output received from the injected process.

```csharp
_api.OutputReceived += (s, e) =>
{
    // e.Output contains the text
    // e.IsError indicates if it's an error message
    // e.Timestamp is when it was received
};
```

---

### ProcessExited

Fires when the target Roblox process exits.

```csharp
_api.ProcessExited += (s, e) =>
{
    _api.Log("Roblox has exited!", isError: true);
};
```

---

## Code Examples

### Creating a Simple Plugin

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using Misery.API.Interfaces;

[MiseryPlugin("Hello World Plugin", "1.0.0", "YourName", "A simple demo plugin.")]
public class HelloWorldPlugin : IMiseryPlugin
{
    private IMiseryAPI? _api;
    private int _count;

    public void OnLoad(IMiseryAPI api)
    {
        _api = api;
        _api.Log("HelloWorld plugin loaded!");
    }

    public void OnUnload()
    {
        _api?.Log($"Goodbye! Executed {_count} scripts.");
        _api = null;
    }

    public void OnExecute(string script)
    {
        _count++;
    }

    public IEnumerable<ToolStripItem> GetMenuItems()
    {
        var item = new ToolStripMenuItem("Say Hello");
        item.Click += (s, e) => _api?.Log("Hello from the plugin!");
        return new[] { item };
    }
}
```

---

### Executing a Script Programmatically

```csharp
// Check if injected first
if (!_api.IsInjected)
{
    _api.Log("Not injected! Finding a Roblox process...");

    var processes = _api.GetRobloxProcesses();
    if (!processes.Any())
    {
        _api.Log("No Roblox processes found.", isError: true);
        return;
    }

    await _api.InjectAsync(processes.First().Id);
    _api.Log("Injected successfully!");
}

// Execute a Lua script
string script = @"
    local players = game:GetService('Players')
    for _, player in ipairs(players:GetPlayers()) do
        print('Player: ' .. player.Name)
    end
";

try
{
    await _api.ExecuteScriptAsync(script);
    _api.Log("Script executed successfully!");
}
catch (Exception ex)
{
    _api.Log($"Execution failed: {ex.Message}", isError: true);
}
```

---

### Responding to Events

```csharp
public class MonitorPlugin : IMiseryPlugin
{
    private IMiseryAPI? _api;
    private DateTime _injectionTime;

    public void OnLoad(IMiseryAPI api)
    {
        _api = api;

        // Track injection status changes
        _api.InjectionStatusChanged += (s, e) =>
        {
            if (e.NewStatus == InjectionStatus.Injected)
            {
                _injectionTime = DateTime.Now;
                _api.Log("Session started.");
            }
            else if (e.NewStatus == InjectionStatus.Detached)
            {
                var duration = DateTime.Now - _injectionTime;
                _api.Log($"Session ended. Duration: {duration.TotalMinutes:F1} minutes.");
            }
        };

        // Track script execution
        _api.ScriptExecuted += (s, e) =>
        {
            var status = e.Success ? "OK" : "FAILED";
            _api.Log($"[Monitor] Script: {status} ({e.Duration.TotalMilliseconds:F0}ms)");
        };

        // Monitor process exit
        _api.ProcessExited += (s, e) =>
        {
            _api.Log("[Monitor] Roblox process closed unexpectedly.", isError: true);
        };
    }

    public void OnUnload() { _api = null; }
    public void OnExecute(string script) { }
    public IEnumerable<ToolStripItem> GetMenuItems() { yield break; }
}
```

---

### Adding Custom Menu Items

```csharp
public IEnumerable<ToolStripItem> GetMenuItems()
{
    // Simple menu item
    var clearItem = new ToolStripMenuItem("Clear Console")
    {
        ShortcutKeys = Keys.Control | Keys.Shift | Keys.K
    };
    clearItem.Click += (s, e) => _api?.ClearOutput();

    // Sub-menu with multiple items
    var toolsMenu = new ToolStripMenuItem("Tools");
    toolsMenu.DropDownItems.AddRange(new ToolStripItem[]
    {
        CreateMenu("Force Reconnect", (s, e) => ForceReconnect()),
        CreateMenu("Save Log", (s, e) => SaveLog()),
        new ToolStripSeparator(),
        CreateMenu("Show Stats", (s, e) => ShowStats()),
    });

    return new ToolStripItem[] { clearItem, toolsMenu };
}

private ToolStripMenuItem CreateMenu(string text, EventHandler handler)
{
    var item = new ToolStripMenuItem(text);
    item.Click += handler;
    return item;
}
```

---

## Injection & Execution Lifecycle

```
Startup
  │
  ▼
Plugins Loaded → OnLoad(api) called
  │
  ▼
User clicks "Inject" → InjectAsync(pid)
  │
  ▼
InjectionStatusChanged → Injecting → Injected
  │
  ▼
User clicks "Execute" or F5
  │
  ▼
OnExecute(script) → all enabled plugins notified
  │
  ▼
Script sent via named pipe → Lua VM executes
  │
  ▼
OutputReceived events fire for each output line
  │
  ▼
ScriptExecuted event fires with result
  │
  ▼
User clicks "Detach" / Roblox closes
  │
  ▼
InjectionStatusChanged → Detached
  │
  ▼
Shutdown → OnUnload() called for each plugin
```

---

## Error Handling

### Handling Injection Failures

```csharp
try
{
    await _api.InjectAsync(processId);
}
catch (InjectionException ex)
{
    _api.Log($"Injection failed: {ex.Message}", isError: true);
    if (ex.TargetProcessId.HasValue)
        _api.Log($"Target PID: {ex.TargetProcessId}");
}
```

### Handling Execution Failures

```csharp
try
{
    await _api.ExecuteScriptAsync(myScript);
}
catch (ScriptExecutionException ex)
{
    _api.Log($"Script error: {ex.Message}", isError: true);
}
catch (InvalidOperationException)
{
    _api.Log("Not injected! Inject first.", isError: true);
}
```

---

## Best Practices

1. **Always store the API reference** from `OnLoad()` — it's your only gateway to the executor.

2. **Unsubscribe from events** in `OnUnload()` to prevent memory leaks.

3. **Don't block the UI thread** — use `async/await` for all injection and execution calls.

4. **Keep `OnExecute()` fast** — it runs synchronously before every script. Avoid network calls or heavy computation.

5. **Handle exceptions gracefully** — wrap API calls in try/catch blocks.

6. **Use meaningful attribute metadata** — plugin name, version, author, and description help users understand your work.

7. **Respect the disclaimer** — this is an educational tool. Do not create plugins that encourage ToS violations.

8. **Log responsibly** — avoid flooding the console with thousands of messages per second.

9. **Test your plugin** — ensure it handles edge cases like missing Roblox processes, injection failures, and rapid execution.

10. **Document your plugin** — provide a README with usage instructions if you distribute it publicly.

---

## Full Plugin Template

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using Misery.API.Interfaces;

[MiseryPlugin("PluginName", "1.0.0", "AuthorName", "A brief description.")]
public class MyPlugin : IMiseryPlugin
{
    private IMiseryAPI? _api;

    // ── Lifecycle ──────────────────────────────────────────

    public void OnLoad(IMiseryAPI api)
    {
        _api = api ?? throw new ArgumentNullException(nameof(api));
        _api.Log("Plugin loaded!");

        // Subscribe to events
        _api.InjectionStatusChanged += OnInjectionStatusChanged;
        _api.ScriptExecuted += OnScriptExecuted;
    }

    public void OnUnload()
    {
        // Unsubscribe from events
        if (_api != null)
        {
            _api.InjectionStatusChanged -= OnInjectionStatusChanged;
            _api.ScriptExecuted -= OnScriptExecuted;
        }

        _api?.Log("Plugin unloaded.");
        _api = null;
    }

    // ── Hooks ──────────────────────────────────────────────

    public void OnExecute(string script)
    {
        // Called before every script execution
    }

    public IEnumerable<ToolStripItem> GetMenuItems()
    {
        // Return custom menu items
        yield break;
    }

    // ── Event Handlers ─────────────────────────────────────

    private void OnInjectionStatusChanged(object? sender, InjectionStatusChangedEventArgs e)
    {
        _api?.Log($"Inject status: {e.NewStatus}");
    }

    private void OnScriptExecuted(object? sender, ScriptExecutedEventArgs e)
    {
        var status = e.Success ? "✓" : "✗";
        _api?.Log($"[{status}] {e.SourceName} ({e.Duration.TotalMilliseconds:F0}ms)");
    }
}
```

---

**Next Steps:** Read the [Installation Guide](INSTALL.md) for build instructions, or check the [ExamplePlugin](../src/ExamplePlugin/) for a working sample.