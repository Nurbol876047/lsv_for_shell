# Shell Integration Guide

This comprehensive guide covers all aspects of shell integration in **lsv**, including running commands, previewing files, handling output, and platform-specific considerations.

## Overview

lsv provides powerful shell integration capabilities that allow you to:
- Execute shell commands and capture their output
- Run interactive shell commands
- Configure custom preview commands for different file types
- Safely quote arguments for cross-platform compatibility
- Access runtime context information in your commands

## Core Shell Functions

### `lsv.os_run(cmd)` — Captured Output

Runs a shell command and captures its stdout/stderr, displaying the result in the Output panel.

**Platform Behavior:**
- **Windows**: Executes via `cmd /C <command>`
- **Unix/Linux/macOS**: Executes via `sh -lc <command>`

**Example:**
```lua
lsv.map_action("gs", "Git Status", function(lsv, config)
  local dir = config.context.cwd or "."
  local quoted = lsv.quote(dir)
  lsv.os_run("git -C " .. quoted .. " status")
end)
```

**Output Handling:**
- If the command produces output (stdout or stderr) or fails, it's shown in the Output panel
- If the command succeeds with no output, a brief message is displayed
- Both stdout and stderr are captured and combined
- Exit codes are logged when tracing is enabled

### `lsv.os_run_interactive(cmd)` — Interactive Execution

Suspends the TUI, runs the command attached to the terminal, then resumes the TUI.

**Use Cases:**
- Opening files in your editor (`$EDITOR`)
- Running interactive commands that require user input
- Launching applications that need full terminal control

**Example:**
```lua
lsv.map_action("e", "Edit in $EDITOR", function(lsv, config)
  local path = config.context.current_file or "."
  local quoted = lsv.quote(path)
  lsv.os_run_interactive("$EDITOR " .. quoted)
end)
```

**Behavior:**
- The TUI is temporarily suspended (raw mode disabled, alternate screen exited)
- The command runs in the foreground with full terminal access
- After completion, the TUI resumes automatically
- Exit status is captured and displayed in the Output panel

## Safe Shell Quoting

### `lsv.quote(s)` — OS-Aware Quoting

Returns a properly quoted string for safe use in shell commands, handling platform differences automatically.

**Platform Differences:**
- **Windows**: Uses double quotes (`"..."`) with internal quotes doubled
- **Unix/Linux/macOS**: Uses single quotes (`'...'`) with safe escaping

**Example:**
```lua
local function shquote(s)
  return lsv.quote(tostring(s))
end

-- Safe even with spaces and special characters
local path = "/path with spaces/file.txt"
lsv.os_run("cat " .. shquote(path))
```

**Why It Matters:**
- Prevents shell injection attacks
- Handles paths with spaces, quotes, and special characters
- Ensures cross-platform compatibility

### Manual Quoting (Alternative)

If you prefer manual quoting for Unix systems:

```lua
local function shquote(s)
  return "'" .. tostring(s):gsub("'", "'\\''") .. "'"
end
```

**Note:** Manual quoting may not work correctly on Windows. Always prefer `lsv.quote()` for cross-platform code.

## Preview Commands

### `lsv.set_previewer(function(ctx) ... end)`

Configure custom preview commands for different file types. The previewer function receives a context object and returns a shell command string or `nil` to use the default preview.

### Preview Context (`ctx`)

The context object provides comprehensive information about the selected file:

```lua
ctx = {
  current_file            = "/absolute/path/to/file.ext",  -- Full absolute path
  current_file_dir        = "/absolute/path/to",            -- Parent directory
  current_file_name       = "file.ext",                     -- Basename
  current_file_extension  = "ext",                          -- Extension (without dot)
  current_file_ctime      = 1234567890,                     -- Creation time (Unix timestamp)
  current_file_mtime      = 1234567890,                     -- Modification time (Unix timestamp)
  is_binary               = true|false,                     -- Binary file heuristic
  preview_height          = 24,                            -- Preview pane height (rows)
  preview_width           = 80,                            -- Preview pane width (columns)
  preview_x               = 40,                            -- Preview pane X coordinate
  preview_y               = 0,                             -- Preview pane Y coordinate
}
```

### Preview Command Execution

**Platform Behavior:**
- **Windows**: Executes via `cmd /C <command>`
- **Unix/Linux/macOS**: Executes via `sh -lc <command>`

**Environment Variables:**
- `FORCE_COLOR=1` — Forces color output (for tools like `bat`)
- `CLICOLOR_FORCE=1` — Forces color output (macOS compatibility)
- Working directory is set to `current_file_dir`

**Output Handling:**
- Output is captured and rendered with ANSI color support (SGR codes)
- Output is trimmed to fit the preview pane height
- Lines are processed and displayed in the preview pane

### Preview Examples

#### Markdown Files with `glow`

```lua
lsv.set_previewer(function(ctx)
  if ctx.current_file_extension == "md" or ctx.current_file_extension == "markdown" then
    return string.format(
      "glow --style=dark --width %d %s",
      ctx.preview_width - 2,
      lsv.quote(ctx.current_file)
    )
  end
  return nil
end)
```

#### Code Files with `bat`

```lua
lsv.set_previewer(function(ctx)
  if not ctx.is_binary then
    return string.format(
      "bat --color=always --style=numbers --paging=never --wrap=never --line-range=:%d %s",
      ctx.preview_height,
      lsv.quote(ctx.current_file)
    )
  end
  return nil
end)
```

#### Images with `viu`

```lua
lsv.set_previewer(function(ctx)
  local img_exts = { "jpg", "jpeg", "png", "gif", "bmp", "tiff" }
  for _, ext in ipairs(img_exts) do
    if ctx.current_file_extension == ext then
      return string.format(
        "VIU_NO_KITTY=1 viu --static --width %d --height %d %s",
        ctx.preview_width - 2,
        ctx.preview_height - 4,
        lsv.quote(ctx.current_file)
      )
    end
  end
  return nil
end)
```

#### Binary Files with `hexyl`

```lua
lsv.set_previewer(function(ctx)
  if ctx.is_binary then
    local bytes = math.max(256, (ctx.preview_height - 4) * 16)
    return string.format(
      "hexyl -n %d %s",
      bytes,
      lsv.quote(ctx.current_file)
    )
  end
  return nil
end)
```

#### Complete Previewer Example

```lua
local function shquote(s)
  return lsv.quote(tostring(s))
end

lsv.set_previewer(function(ctx)
  -- Markdown files
  if ctx.current_file_extension == "md" or ctx.current_file_extension == "markdown" then
    return string.format(
      "glow --style=dark --line-numbers=true --width %d %s",
      ctx.preview_width - 2,
      shquote(ctx.current_file)
    )
  end
  
  -- Image files
  local img_exts = { "jpg", "jpeg", "png", "gif", "bmp", "tiff" }
  for _, ext in ipairs(img_exts) do
    if ctx.current_file_extension == ext then
      return string.format(
        "VIU_NO_KITTY=1 viu --static --width %d --height %d %s",
        ctx.preview_width - 2,
        ctx.preview_height - 4,
        shquote(ctx.current_file)
      )
    end
  end
  
  -- Text files
  if not ctx.is_binary then
    return string.format(
      "bat --color=always --style=numbers --paging=never --wrap=never --line-range=:%d %s",
      ctx.preview_height,
      shquote(ctx.current_file)
    )
  end
  
  -- Binary files
  local bytes = math.max(256, (ctx.preview_height - 4) * 16)
  return string.format(
    "hexyl -n %d %s",
    bytes,
    shquote(ctx.current_file)
  )
end)
```

## Context Information

### `config.context` — Runtime Context

Available in action handlers, `config.context` provides real-time information about the current state:

```lua
config.context = {
  cwd                    = "/current/working/directory",    -- Current working directory
  selected_index         = 5,                              -- Selected item index (0-based)
  current_len            = 42,                             -- Total items in current list
  current_file           = "/absolute/path/to/file.ext",   -- Selected file path (or cwd if dir)
  current_file_dir        = "/absolute/path/to",            -- Parent directory of selected file
  current_file_name       = "file.ext",                     -- Basename of selected file
  current_file_extension  = "ext",                          -- File extension (without dot)
  current_file_ctime      = 1234567890,                     -- Creation time (Unix timestamp)
  current_file_mtime      = 1234567890,                     -- Modification time (Unix timestamp)
}
```

### Using Context in Actions

```lua
lsv.map_action("info", "Show File Info", function(lsv, config)
  local ctx = config.context
  local info = string.format(
    "File: %s\nSize: %s\nModified: %s",
    ctx.current_file_name or "N/A",
    ctx.current_file_size or "N/A",
    os.date("%Y-%m-%d %H:%M", ctx.current_file_mtime)
  )
  lsv.display_output(info, "File Information")
end)
```

## Advanced Examples

### Git Integration

```lua
local function shquote(s)
  return lsv.quote(tostring(s))
end

-- Git status
lsv.map_action("gs", "Git Status", function(lsv, config)
  local dir = config.context.cwd or "."
  lsv.os_run("git -C " .. shquote(dir) .. " status")
end)

-- Git diff
lsv.map_action("gd", "Git Diff", function(lsv, config)
  local file = config.context.current_file
  if file then
    lsv.os_run("git diff " .. shquote(file))
  else
    lsv.display_output("No file selected", "Error")
  end
end)

-- Git log
lsv.map_action("gl", "Git Log", function(lsv, config)
  local dir = config.context.cwd or "."
  lsv.os_run("git -C " .. shquote(dir) .. " log --oneline -20")
end)

-- Git add
lsv.map_action("ga", "Git Add", function(lsv, config)
  local file = config.context.current_file
  if file then
    lsv.os_run("git add " .. shquote(file))
    lsv.display_output("Added: " .. config.context.current_file_name, "Git")
  end
end)
```

### File Operations

```lua
local function shquote(s)
  return lsv.quote(tostring(s))
end

-- Open in default application
lsv.map_action("o", "Open File", function(lsv, config)
  local file = config.context.current_file
  if file then
    local os_name = lsv.get_os_name()
    if os_name == "windows" then
      lsv.os_run_interactive("start " .. shquote(file))
    elseif os_name == "macos" then
      lsv.os_run_interactive("open " .. shquote(file))
    else
      lsv.os_run_interactive("xdg-open " .. shquote(file))
    end
  end
end)

-- Copy file path to clipboard
lsv.map_action("cp", "Copy Path", function(lsv, config)
  local file = config.context.current_file
  if file then
    local os_name = lsv.get_os_name()
    if os_name == "windows" then
      lsv.os_run("echo " .. shquote(file) .. " | clip")
    elseif os_name == "macos" then
      lsv.os_run("echo " .. shquote(file) .. " | pbcopy")
    else
      lsv.os_run("echo " .. shquote(file) .. " | xclip -selection clipboard")
    end
    lsv.display_output("Copied: " .. file, "Clipboard")
  end
end)
```

### Directory Operations

```lua
local function shquote(s)
  return lsv.quote(tostring(s))
end

-- Find files
lsv.map_action("ff", "Find Files", function(lsv, config)
  local dir = config.context.cwd or "."
  lsv.os_run("find " .. shquote(dir) .. " -type f -name '*.rs' | head -20")
end)

-- Directory size
lsv.map_action("ds", "Directory Size", function(lsv, config)
  local dir = config.context.cwd or "."
  local os_name = lsv.get_os_name()
  if os_name == "windows" then
    lsv.os_run("powershell -Command \"(Get-ChildItem -Path " .. shquote(dir) .. " -Recurse | Measure-Object -Property Length -Sum).Sum\"")
  else
    lsv.os_run("du -sh " .. shquote(dir))
  end
end)
```

### Process Management

```lua
-- List processes
lsv.map_action("ps", "List Processes", function(lsv, config)
  local os_name = lsv.get_os_name()
  if os_name == "windows" then
    lsv.os_run("tasklist")
  else
    lsv.os_run("ps aux | head -20")
  end
end)

-- System information
lsv.map_action("sys", "System Info", function(lsv, config)
  local os_name = lsv.get_os_name()
  if os_name == "windows" then
    lsv.os_run("systeminfo | findstr /B /C:\"OS Name\" /C:\"OS Version\"")
  elseif os_name == "macos" then
    lsv.os_run("sw_vers")
  else
    lsv.os_run("uname -a && lsb_release -a 2>/dev/null || cat /etc/os-release")
  end
end)
```

## Platform-Specific Considerations

### Windows

**Shell:** Commands run via `cmd.exe /C`

**Path Handling:**
- Use forward slashes or escaped backslashes
- Always quote paths containing spaces
- Use `lsv.quote()` for cross-platform compatibility

**Tool Installation:**
- Install Windows builds of CLI tools (`bat.exe`, `glow.exe`, etc.)
- Ensure tools are on `PATH` or use full paths
- Consider using `scoop` or `chocolatey` for package management

**Terminal:**
- Use Windows Terminal for best ANSI color support
- Legacy `cmd.exe` may have limited color support

**Example:**
```lua
lsv.map_action("e", "Edit", function(lsv, config)
  local file = config.context.current_file
  if file then
    -- Use notepad or your preferred editor
    lsv.os_run_interactive("notepad " .. lsv.quote(file))
  end
end)
```

### Unix/Linux/macOS

**Shell:** Commands run via `sh -lc`

**Path Handling:**
- Standard Unix path conventions
- Use `lsv.quote()` for safe argument handling
- Tilde expansion (`~`) works in shell commands

**Tool Installation:**
- Use system package managers (`apt`, `brew`, `pacman`, etc.)
- Many tools available via `cargo install` (Rust tools)

**Environment Variables:**
- `$EDITOR`, `$HOME`, `$PATH` are available
- Custom environment variables can be set in commands

**Example:**
```lua
lsv.map_action("e", "Edit", function(lsv, config)
  local file = config.context.current_file
  if file then
    lsv.os_run_interactive("$EDITOR " .. lsv.quote(file))
  end
end)
```

## Error Handling

### Command Failures

When a command fails:
- Exit codes are logged (if tracing is enabled)
- Error output (stderr) is captured and displayed
- The Output panel shows the error message

**Example Error Handling:**
```lua
lsv.map_action("test", "Test Command", function(lsv, config)
  -- Commands that fail will show errors in Output panel
  lsv.os_run("nonexistent-command")
  -- You can also check context after execution if needed
end)
```

### Missing Tools

If a preview command or action requires a tool that's not installed:
- The preview will show an error message
- The Output panel will display the command failure
- Consider adding fallback commands

**Example with Fallback:**
```lua
lsv.set_previewer(function(ctx)
  if ctx.current_file_extension == "md" then
    -- Try glow first, fallback to cat
    return "glow --width " .. ctx.preview_width .. " " .. lsv.quote(ctx.current_file) .. " 2>/dev/null || cat " .. lsv.quote(ctx.current_file)
  end
  return nil
end)
```

## Tracing and Debugging

### Enable Tracing

Set environment variables to enable detailed logging:

```bash
# Linux/macOS
LSV_TRACE=1 LSV_TRACE_FILE=/tmp/lsv-trace.log lsv

# Windows PowerShell
$env:LSV_TRACE=1
$env:LSV_TRACE_FILE="$env:TEMP\lsv-trace.log"
lsv
```

### Trace Output

The trace log includes:
- Command execution: `[os_run] cwd='...' cmd='...'`
- Preview commands: `[preview] run: shell='...' cwd='...' cmd='...' file='...'`
- Exit codes: `[os_run] exit=0 bytes_out=1234`
- Errors: `[os_run] error: ...`

### Debugging Tips

1. **Check trace logs** for command syntax errors
2. **Verify tool availability** by running commands manually
3. **Test quoting** with paths containing spaces/special characters
4. **Check working directory** — commands run from `current_file_dir` or `cwd`
5. **Verify environment variables** are set correctly

## Best Practices

### 1. Always Use `lsv.quote()`

```lua
-- ❌ Bad - vulnerable to injection
lsv.os_run("cat " .. file_path)

-- ✅ Good - safe and cross-platform
lsv.os_run("cat " .. lsv.quote(file_path))
```

### 2. Check Context Availability

```lua
lsv.map_action("action", "Description", function(lsv, config)
  local ctx = config.context
  if ctx and ctx.current_file then
    -- Safe to use current_file
    lsv.os_run("command " .. lsv.quote(ctx.current_file))
  else
    lsv.display_output("No file selected", "Error")
  end
end)
```

### 3. Provide Fallbacks

```lua
lsv.set_previewer(function(ctx)
  if ctx.current_file_extension == "md" then
    -- Try preferred tool, fallback to simpler one
    return "glow " .. lsv.quote(ctx.current_file) .. " 2>/dev/null || cat " .. lsv.quote(ctx.current_file)
  end
  return nil
end)
```

### 4. Use Appropriate Execution Method

- **`os_run`**: For commands that produce output you want to display
- **`os_run_interactive`**: For editors, interactive tools, or commands needing user input

### 5. Handle Platform Differences

```lua
local os_name = lsv.get_os_name()
if os_name == "windows" then
  -- Windows-specific command
else
  -- Unix-specific command
end
```

## Complete Configuration Example

```lua
-- Shell Integration Configuration
local function shquote(s)
  return lsv.quote(tostring(s))
end

-- Previewer with multiple file type support
lsv.set_previewer(function(ctx)
  -- Markdown
  if ctx.current_file_extension == "md" or ctx.current_file_extension == "markdown" then
    return string.format(
      "glow --style=dark --width %d %s",
      ctx.preview_width - 2,
      shquote(ctx.current_file)
    )
  end
  
  -- Images
  local img_exts = { "jpg", "jpeg", "png", "gif", "bmp", "tiff" }
  for _, ext in ipairs(img_exts) do
    if ctx.current_file_extension == ext then
      return string.format(
        "VIU_NO_KITTY=1 viu --static --width %d --height %d %s",
        ctx.preview_width - 2,
        ctx.preview_height - 4,
        shquote(ctx.current_file)
      )
    end
  end
  
  -- Text files
  if not ctx.is_binary then
    return string.format(
      "bat --color=always --style=numbers --paging=never --wrap=never --line-range=:%d %s",
      ctx.preview_height,
      shquote(ctx.current_file)
    )
  end
  
  -- Binary files
  local bytes = math.max(256, (ctx.preview_height - 4) * 16)
  return string.format(
    "hexyl -n %d %s",
    bytes,
    shquote(ctx.current_file)
  )
end)

-- Git actions
lsv.map_action("gs", "Git Status", function(lsv, config)
  local dir = config.context.cwd or "."
  lsv.os_run("git -C " .. shquote(dir) .. " status")
end)

lsv.map_action("gd", "Git Diff", function(lsv, config)
  local file = config.context.current_file
  if file then
    lsv.os_run("git diff " .. shquote(file))
  end
end)

-- File operations
lsv.map_action("e", "Edit in $EDITOR", function(lsv, config)
  local file = config.context.current_file
  if file then
    lsv.os_run_interactive("$EDITOR " .. shquote(file))
  end
end)

lsv.map_action("o", "Open File", function(lsv, config)
  local file = config.context.current_file
  if file then
    local os_name = lsv.get_os_name()
    if os_name == "windows" then
      lsv.os_run_interactive("start " .. shquote(file))
    elseif os_name == "macos" then
      lsv.os_run_interactive("open " .. shquote(file))
    else
      lsv.os_run_interactive("xdg-open " .. shquote(file))
    end
  end
end)
```

## Related Documentation

- [Configuration Reference](configuration.md) — Complete configuration options
- [Getting Started](getting_started.md) — Installation and basic setup
- [Troubleshooting](troubleshooting.md) — Common issues and solutions
- [Default Keybindings](keybindings.md) — Built-in keyboard shortcuts

