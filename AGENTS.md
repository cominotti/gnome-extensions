# AGENTS.md - Coding Agent Guidelines

## Repository Overview

This is a collection of GNOME Shell extensions. Each extension lives in its own directory 
as a git submodule, laser-focused on solving one thing well and being easily maintainable.

**Repository Structure:**
```
gnome-extensions/               # Root mono-repo
  gnome-ext-window-tracker/     # Git submodule: Window Size Tracker extension
    window-size-tracker@gnome-extension/
      extension.js              # All extension logic
      metadata.json             # Extension metadata
    install.sh                  # Per-extension install script
    AGENTS.md                   # Extension-specific guidelines
  ...                           # Future extensions as submodules
```

## Working with Submodules

```bash
# Clone with submodules
git clone --recursive <repo-url>

# If already cloned, initialize submodules
git submodule update --init --recursive

# Update all submodules to latest
git submodule update --remote

# Work within a submodule (changes tracked separately)
cd gnome-ext-window-tracker
git add . && git commit -S -m "feat: ..."
git push
```

## Build/Install Commands

There is **no build step** - extensions are pure JavaScript (ES Modules) that run directly
in GNOME Shell. Each extension has its own install script:

```bash
# Install/update an extension
./gnome-ext-window-tracker/install.sh

# Remove an extension
./gnome-ext-window-tracker/install.sh --remove

# Show help
./gnome-ext-window-tracker/install.sh --help
```

Extensions are installed to `~/.local/share/gnome-shell/extensions/<uuid>/`.

## Testing

**No automated tests exist.** Extensions must be tested manually on a GNOME Wayland session:

1. Install via the extension's `install.sh`
2. Log out and log back in (required on Wayland - no hot reload)
3. Enable via GNOME Extensions app or CLI
4. View logs: `journalctl -f -o cat /usr/bin/gnome-shell`

```bash
# Enable an extension
gnome-extensions enable window-size-tracker@gnome-extension

# Disable an extension
gnome-extensions disable window-size-tracker@gnome-extension

# List enabled extensions
gnome-extensions list --enabled
```

## Linting/Formatting

**No linting or formatting tools are configured.** Follow the code style guidelines below.

## Versioning

When making ANY changes to extension code, **increment the `version` field** in 
`metadata.json`. This is a simple integer (1 -> 2 -> 3).

## Git Commit Guidelines

All commits **MUST**:
1. Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification
2. Be signed with GPG or SSH (use `git commit -S`)

### Commit Signing

All commits **MUST** be signed. Use the `-S` flag when committing:

```bash
git commit -S -m "feat: add new feature"
```

To configure automatic signing for this repository:

```bash
git config commit.gpgsign true
```

### Format
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types
| Type       | Description                                              |
|------------|----------------------------------------------------------|
| `feat`     | A new feature                                            |
| `fix`      | A bug fix                                                |
| `docs`     | Documentation only changes                               |
| `style`    | Code style changes (formatting, whitespace, etc.)        |
| `refactor` | Code change that neither fixes a bug nor adds a feature  |
| `perf`     | Performance improvement                                  |
| `test`     | Adding or updating tests                                 |
| `chore`    | Maintenance tasks (build scripts, dependencies, etc.)    |

### Rules
1. Type and description are **required**
2. Description must be lowercase and not end with a period
3. Use imperative mood ("add feature" not "added feature")
4. Body explains **what** and **why**, not how
5. Breaking changes: `BREAKING CHANGE:` in footer or `!` after type

### Examples
```bash
feat: add window position tracking
fix(restore): handle minimized windows correctly
feat!: drop support for GNOME 45
```

## Code Style Guidelines

### Language & Environment

- **JavaScript ES Modules** targeting GNOME Shell 49+
- Uses `gi://` imports for GNOME libraries (GLib, Gio, Meta, Shell)
- Uses `resource:///` imports for GNOME Shell internal modules
- Code runs directly in GNOME Shell process - no transpilation

### Import Order

1. GLib/GNOME libraries from `gi://` (alphabetical)
2. GNOME Shell modules from `resource:///`
3. Local imports (if any)

```javascript
import GLib from 'gi://GLib';
import Gio from 'gi://Gio';
import Meta from 'gi://Meta';
import Shell from 'gi://Shell';

import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';
```

### Naming Conventions

| Element               | Convention             | Example                        |
|-----------------------|------------------------|--------------------------------|
| Constants             | SCREAMING_SNAKE_CASE   | `SAVE_DEBOUNCE_MS`             |
| Classes               | PascalCase             | `WindowDataStore`              |
| Methods/Functions     | camelCase              | `saveWindowSize`               |
| Private methods       | Underscore prefix      | `_onWindowCreated`             |
| Private fields        | Underscore prefix      | `this._dataStore`              |
| Signal handlers       | `_on` prefix           | `_onSizeChanged`               |
| Boolean methods       | `is` prefix            | `_isTrackableWindow`           |

### Formatting

- **Indentation**: 4 spaces (no tabs)
- **Quotes**: Single quotes for strings
- **Semicolons**: Required at end of statements
- **Trailing commas**: Not used
- **Line length**: ~100 characters (soft limit)
- **Braces**: Same line for control structures (`if (x) {`)

### Class Structure

1. Constructor
2. Public methods (`enable`, `disable`)
3. Private methods (prefixed with `_`)
4. Signal handlers (`_on*` methods)
5. Cleanup methods (`destroy`)

### Error Handling

- Wrap risky operations (file I/O, window access) in try-catch
- Log errors with `console.error()` using the extension prefix
- **Fail gracefully** - never crash GNOME Shell
- Window references may become invalid at any time - always check

```javascript
try {
    if (!window.get_compositor_private())
        return;
    // ... work with window
} catch (e) {
    console.error(`[ExtensionName] Error: ${e.message}`);
}
```

### Logging

Always prefix log messages with `[ExtensionName]`:

```javascript
console.log('[WindowSizeTracker] Extension enabled');
console.warn('[WindowSizeTracker] Invalid data format');
console.error(`[WindowSizeTracker] Error: ${e.message}`);
console.debug(`[WindowSizeTracker] Debug info`);
```

### Async Patterns

- Use `async/await` for asynchronous operations
- Use `GLib.timeout_add()` for scheduling (not `setTimeout`)
- Wrap callback-based GIO APIs in Promises when needed
- Always return `GLib.SOURCE_REMOVE` or `GLib.SOURCE_CONTINUE` from timeout callbacks

### Resource Management (Critical)

**Memory leaks crash GNOME Shell.** Always:

- Track all signal connections and timeout IDs
- Disconnect ALL signals in `disable()`
- Clear ALL timeouts in `disable()`
- Use Maps to track per-window resources
- Set all references to `null` in cleanup

```javascript
disable() {
    if (this._timeoutId) {
        GLib.Source.remove(this._timeoutId);
        this._timeoutId = null;
    }
    if (this._signalId) {
        someObject.disconnect(this._signalId);
        this._signalId = null;
    }
}
```

### GNOME Shell 49 API Notes

- `Meta.is_wayland_compositor()` - Check for Wayland session
- `window.is_maximized()` - Use this, NOT `get_maximized()`
- `Shell.WindowTracker.get_default()` - Get app info for windows
- `global.display` - Connect to display-level signals
- `global.compositor.get_window_actors()` - Enumerate windows
- `workspace.get_work_area_for_monitor(index)` - Get work area

### Extension Lifecycle

```javascript
export default class MyExtension extends Extension {
    enable() {
        // Initialize resources, connect signals
        // Called when extension is enabled or GNOME Shell starts
    }

    disable() {
        // Disconnect ALL signals
        // Clear ALL timeouts  
        // Set ALL references to null
        // Called when extension is disabled, GNOME Shell exits,
        // or screen is locked (if not in session-modes: ["unlock-dialog"])
    }
}
```

### Data Persistence

Store data in XDG directories:

```javascript
const dataDir = GLib.build_filenamev([
    GLib.get_user_data_dir(),           // ~/.local/share
    'gnome-shell-extensions',
    this.uuid
]);
GLib.mkdir_with_parents(dataDir, 0o755);
```

### File Structure for Extensions

```
my-extension@domain/
  extension.js      # All logic in single file (preferred for simple extensions)
  metadata.json     # Required: uuid, name, description, shell-version
  stylesheet.css    # Optional: custom styles
  prefs.js          # Optional: preferences dialog
  schemas/          # Optional: GSettings schemas
```

### metadata.json Required Fields

```json
{
    "uuid": "my-extension@domain",
    "name": "My Extension",
    "description": "What it does",
    "shell-version": ["49"],
    "version": 1
}
```
