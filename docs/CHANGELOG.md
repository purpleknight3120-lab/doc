# Changelog

All notable changes to the Misery executor project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] — 2026-01-15

### Added

- **Core Application**
  - Dark-themed Windows Forms UI with clean, modern design
  - Multi-tab script editor with ScintillaNET Lua syntax highlighting
  - Process selector with auto-detection of RobloxPlayerBeta.exe
  - Named pipe communication system for bidirectional IPC
  - Injection status indicator with real-time updates

- **Injection & Execution**
  - EasyHook-based managed DLL injection into Roblox processes
  - Asynchronous script execution with cancellation support
  - 30-second execution timeout with automatic cancellation
  - Stop button to abort running scripts
  - Kill Roblox functionality for emergency process termination

- **Plugin System**
  - `IMiseryPlugin` interface with lifecycle methods
  - `IMiseryAPI` interface exposing core executor functionality
  - Plugin manager with load/unload/enable/disable capabilities
  - Plugin hub panel in the UI with checkbox toggles
  - `MiseryPluginAttribute` for plugin metadata
  - Example plugin (ClearOutputPlugin) demonstrating API usage

- **Settings & Persistence**
  - JSON-based settings storage (Newtonsoft.Json)
  - Auto-inject option
  - Auto-execute on inject option
  - Topmost window toggle
  - Remember last scripts option
  - Window position and size persistence
  - Settings dialog with Save/Cancel

- **UI Features**
  - Menu strip: File, Edit, View, Executor, Plugins, Help
  - Toolbar with process dropdown, inject, execute, stop, clear buttons
  - Output console with timestamp and error coloring
  - Dark theme applied to all controls (menus, tabs, status bar, etc.)
  - Dark title bar on Windows 10+ via DwmSetWindowAttribute
  - Custom tab rendering with dark theme colors
  - Middle-click to close tabs
  - Keyboard shortcuts (F5 execute, Ctrl+N new, Ctrl+S save, etc.)

- **Documentation**
  - README.md with project overview and quick start
  - API.md with complete plugin API reference and code examples
  - INSTALL.md with step-by-step build instructions
  - CONTRIBUTING.md with contribution guidelines and coding standards
  - LICENSE file (MIT)
  - CHANGELOG.md (this file)

- **Architecture**
  - `Misery.App` — Windows Forms application (WinExe)
  - `Misery.Core` — Core library with injection, scripting, IPC
  - `Misery.API` — Public API library for plugin development
  - `ExamplePlugin` — Sample plugin project

### Dependencies

- .NET 8.0 SDK
- EasyHook 2.7.7097 (managed injection)
- ScintillaNET 5.6.3 (syntax highlighting editor)
- Newtonsoft.Json 13.0.3 (settings serialization)

---

## [Unreleased]

### Planned for v1.1.0

- [ ] Auto-inject: detect Roblox launch automatically
- [ ] Script Hub: built-in script library with categories
- [ ] Syntax error detection before execution
- [ ] Code folding in the script editor
- [ ] Find and Replace dialog
- [ ] Plugin marketplace / downloader
- [ ] Dark/Light theme toggle
- [ ] UI translation / localization support
- [ ] Performance monitoring dashboard
- [ ] Unit test project for core libraries

### Known Issues (v1.0.0)

- [ ] Payload DLL (`Misery.Payload.dll`) must be built separately
- [ ] No unit tests included
- [ ] Plugin scanning directory not auto-created on first run
- [ ] Error output from Lua VM not parsed for line numbers

---

*Last updated: 2026-01-15*