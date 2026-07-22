# Contributing to Misery

Thank you for your interest in contributing to Misery! This document outlines the process for contributing code, documentation, and bug reports.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Pull Request Process](#pull-request-process)
- [Bug Reports](#bug-reports)
- [Feature Requests](#feature-requests)
- [Documentation Contributions](#documentation-contributions)
- [Legal Disclaimer](#legal-disclaimer)

---

## Code of Conduct

By participating in this project, you agree to:

1. **Be respectful** — Treat all contributors with respect and professionalism.
2. **Be constructive** — Provide constructive feedback focused on the code, not the person.
3. **Be collaborative** — Work together to make the project better for everyone.
4. **Follow the license** — All contributions are subject to the MIT License.

---

## How Can I Contribute?

### Types of Contributions

- **Bug fixes** — Fix issues reported in the issue tracker
- **Feature enhancements** — Implement new features or improve existing ones
- **Documentation** — Improve or expand documentation
- **Code review** — Review pull requests and provide feedback
- **Testing** — Write tests and report bugs
- **Plugin development** — Create and share plugins using the Misery API
- **UI/UX improvements** — Enhance the user interface and experience

---

## Development Workflow

### 1. Fork and Clone

```bash
# Fork the repository on GitHub, then clone your fork:
git clone https://github.com/YOUR_USERNAME/Misery.git
cd Misery

# Add the upstream remote
git remote add upstream https://github.com/original-owner/Misery.git
```

### 2. Create a Branch

```bash
# Sync with upstream
git fetch upstream
git checkout main
git merge upstream/main

# Create a feature branch
git checkout -b feature/your-feature-name
# Or for bug fixes:
git checkout -b fix/your-bug-fix-name
```

### 3. Make Changes

- Follow the [coding standards](#coding-standards) below
- Write meaningful commit messages
- Keep commits focused and atomic
- Reference issues in commit messages (e.g., `Fixes #42`)

### 4. Build and Test

```bash
# Restore packages
dotnet restore

# Build all projects
dotnet build --configuration Debug

# Run the application
dotnet run --project src/Misery.App --configuration Debug

# Ensure no build warnings or errors
```

### 5. Commit Changes

```bash
# Stage your changes
git add .

# Commit with a descriptive message
git commit -m "Add feature: description of the change"
```

**Commit Message Format:**
```
<type>: <short description>

<optional body with details>

<optional footer with issue references>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Example:
```
feat: add auto-inject on Roblox launch detection

Implements a background process watcher that detects when
RobloxPlayerBeta.exe starts and automatically triggers injection.

Closes #12
```

### 6. Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub from your fork to the main repository.

---

## Coding Standards

### C# Conventions

- Use **.NET 8** features and patterns where appropriate
- Follow [Microsoft's C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- Use **nullable reference types** (`#nullable enable`)
- Use **file-scoped namespaces** where appropriate
- Use `var` for obvious types, explicit types when the type is not obvious
- Prefix private fields with `_` (e.g., `_myField`)
- Use `PascalCase` for public members, `camelCase` for locals and parameters
- Use XML documentation comments (`///`) for all public APIs

### Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Classes | PascalCase | `InjectionManager` |
| Interfaces | PascalCase with `I` prefix | `IMiseryPlugin` |
| Methods | PascalCase | `ExecuteScriptAsync` |
| Properties | PascalCase | `IsInjected` |
| Events | PascalCase | `ScriptExecuted` |
| Private fields | `_camelCase` | `_injectionManager` |
| Local variables | camelCase | `processList` |
| Constants | PascalCase | `MaxRetryCount` |
| Enums | PascalCase | `InjectionStatus` |

### Project Structure

- Place classes in appropriate namespaces (`Misery.Core.Injection`, `Misery.API.Interfaces`, etc.)
- One class per file (except small related types)
- Keep files under 500 lines where possible
- Use regions sparingly — prefer smaller, focused classes

### Error Handling

- Use custom exceptions (`InjectionException`, `ScriptExecutionException`) for domain errors
- Always log exceptions with meaningful messages
- Never swallow exceptions silently — at minimum, use `Debug.WriteLine`
- Use `try/catch` at service boundaries, not for control flow

### Async/Await

- Suffix async methods with `Async` (e.g., `InjectAsync`, `ExecuteScriptAsync`)
- Use `ConfigureAwait(false)` in library code
- Use `CancellationToken` for cancellable operations
- Avoid `async void` except for event handlers

---

## Pull Request Process

### Before Submitting

1. **Rebase on main** — Ensure your branch is up to date
2. **Build successfully** — Zero errors, zero warnings
3. **Test your changes** — Verify the feature or fix works as expected
4. **Update documentation** — If your change affects the API, update `API.md`
5. **Add XML comments** — All new public members must be documented
6. **Check formatting** — Follow the coding standards above

### PR Description Template

```markdown
## Description
[Clear description of the changes]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Code refactoring
- [ ] Other (please describe)

## Related Issues
Closes #[issue number]

## Testing
[Describe how you tested your changes]

## Screenshots (if applicable)
[Add screenshots here]

## Checklist
- [ ] Code builds with zero errors and warnings
- [ ] XML comments added for new public APIs
- [ ] Documentation updated (if applicable)
- [ ] Tested on Windows 10/11
- [ ] Follows project coding standards
```

### Review Process

1. At least one maintainer must review and approve
2. All CI checks must pass
3. Address review feedback promptly
4. Maintainers may request changes before merging

---

## Bug Reports

### Creating a Good Bug Report

Use the following template when reporting bugs:

```markdown
## Bug Description
[Clear, concise description of the bug]

## Steps to Reproduce
1. Go to '...'
2. Click on '...'
3. See error

## Expected Behavior
[What you expected to happen]

## Actual Behavior
[What actually happened]

## Screenshots
[If applicable, add screenshots]

## Environment
- OS: [Windows 10/11, version]
- .NET Version: [8.0.x]
- Misery Version: [1.0.0]
- Visual Studio Version: [2022, 17.x]

## Additional Context
[Any other relevant information]
```

### Before Reporting

1. Search existing issues to avoid duplicates
2. Update to the latest version and retest
3. Check the troubleshooting section in [INSTALL.md](INSTALL.md)

---

## Feature Requests

### Feature Request Template

```markdown
## Feature Description
[Clear description of the feature]

## Problem Statement
[What problem does this feature solve?]

## Proposed Solution
[How should this feature work?]

## Alternatives Considered
[What alternatives have you thought about?]

## Additional Context
[Screenshots, mockups, references, etc.]
```

---

## Documentation Contributions

Documentation is just as important as code! To contribute to docs:

1. Edit the relevant `.md` file in the `docs/` folder
2. Follow Markdown best practices
3. Use proper headings, code blocks, and links
4. Verify links are not broken
5. Submit a pull request with the `docs:` prefix

---

## Legal Disclaimer

**IMPORTANT:** All contributions must adhere to the project's educational purpose. Contributions that:

- Bypass Roblox anti-cheat mechanisms
- Enable unauthorized access to Roblox services
- Violate Roblox's Terms of Service
- Include malicious code or backdoors

...will be rejected. This project exists for **educational purposes only** to demonstrate software architecture, plugin systems, and inter-process communication.

---

## Getting Help

- **GitHub Issues** — For bugs and feature requests
- **Discussions** — For questions and community conversations
- **Pull Requests** — For code contributions

---

Thank you for contributing to Misery! 🎉