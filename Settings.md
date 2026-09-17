# Settings

Hackvertor settings allow you to customize behavior and control which features are enabled.

## Accessing Settings

- Go to Hackvertor menu > **Settings**
- Or press **Ctrl+Alt+S**

## Settings Categories

### Tag Permissions

Control where Hackvertor tags are processed.

| Setting | Default | Description |
|---------|---------|-------------|
| **Tags in Proxy** | Off | Process tags in Proxy requests |
| **Tags in Intruder** | On | Process tags in Intruder attacks |
| **Tags in Repeater** | On | Process tags in Repeater |
| **Tags in Scanner** | On | Process tags in Scanner |
| **Tags in Extensions** | On | Process tags from other extensions |
| **Tags in Response** | Off | Process tags in HTTP responses |
| **Tags in WebSockets** | Off | Process tags in WebSocket messages |

**Note:** Enabling "Tags in Proxy" can affect all proxy traffic. Enable only when needed.

### Requests

| Setting | Default | Description |
|---------|---------|-------------|
| **Auto-update Content-Length** | On | Automatically update Content-Length header after tag processing |
| **Max body length** | 3MB | Maximum body size to process (prevents memory issues with large bodies) |

### Security

| Setting | Default | Description |
|---------|---------|-------------|
| **Code execution tags enabled** | Off | Allow custom tags that execute code (Python, JS, etc.) |

**Warning:** Enabling code execution allows custom tags to run arbitrary code. Only enable if you trust all custom tags.

### Statistics

| Setting | Default | Description |
|---------|---------|-------------|
| **Allow tag count** | On | Track which tags you use most frequently |

When enabled, Hackvertor shows "Popular tags" in context menus based on your usage patterns.

### AI Features

| Setting | Default | Description |
|---------|---------|-------------|
| **Allow AI to generate code** | Off | Let AI generate code for custom tags |
| **Allow AI to summarize code** | Off | Let AI create descriptions for custom tags |
| **Allow AI tags** | Off | Enable AI-powered tags |
| **Debug AI** | Off | Show AI request/response debugging info |
| **Learn from Repeater** | Off | Allow AI to learn encoding patterns from requests |

**Note:** AI features require network access and send data to AI services.

### Miscellaneous

| Setting | Default | Description |
|---------|---------|-------------|
| **Sort tag categories** | On | Alphabetically sort tags within categories |
| **Auto-convert clipboard** | Off | Automatically process clipboard content when switching tabs |
| **Show output in message editor** | Off | Display output panel in message editor tabs |
| **Attempt to undo common UTF-8 mojibake in WebSocket text payloads** | Off | Reverse double-encoding when binary data is treated as text |

### Hotkeys

| Setting | Default | Description |
|---------|---------|-------------|
| **Hotkey modifier** | Ctrl+Alt | Modifier used by all Hackvertor hotkeys - Ctrl+Alt, Ctrl+Shift or Ctrl+Shift+Alt |

Added in v2.2.65. Reload the extension to apply a change. Useful on Windows, where AltGr reports itself as Ctrl+Alt and so fires Hackvertor hotkeys while typing diacritics. See [Keyboard Shortcuts](Keyboard-Shortcuts) for the full list and the one key that changes with the modifier.

### System

| Setting | Default | Description |
|---------|---------|-------------|
| **Python module path** | (empty) | Additional path for Python modules (Jython) |

## Recommended Settings

### Basic Security Testing

```
Tags in Proxy:      Off
Tags in Repeater:   On
Tags in Intruder:   On
Tags in Scanner:    On
Code execution:     Off
```

### Advanced/Trusted Environment

```
Tags in Proxy:      On (if needed)
Tags in Repeater:   On
Tags in Intruder:   On
Tags in Scanner:    On
Code execution:     On
AI features:        Based on preference
```

### Minimal/Performance

```
Tags in Proxy:      Off
Tags in Intruder:   Off
Tags in Scanner:    Off
Allow tag count:    Off
```

## Setting Details

### Tags in Proxy

When enabled:
- All proxy requests are scanned for Hackvertor tags
- Tags are converted before forwarding
- Can slow down proxy performance
- Useful for testing with automatic encoding

**Use case:** You want all requests through proxy to have tags processed automatically.

### Tags in Response

When enabled:
- HTTP responses are scanned for tags
- Tags in response bodies are converted
- Useful for decoding server responses

**Caution:** May interfere with application behavior if responses contain tag-like content.

### Code Execution Tags Enabled

**Security warning:** This setting allows execution of arbitrary code.

When enabled:
- Custom tags written in Python, JavaScript, Java, or Groovy will execute
- System tags (read_url, read_file, system) become functional
- Required for many advanced custom tags

When disabled:
- Custom code tags show an error
- Only built-in tags work
- Safer default for untrusted environments

### Auto-Update Content-Length

When enabled:
- After tag processing, Content-Length header is recalculated
- Ensures servers receive correct body length
- Recommended to keep enabled

When disabled:
- Original Content-Length is preserved
- May cause issues with some servers
- Useful for specific testing scenarios

### Max Body Length

Prevents processing of very large request/response bodies:
- Default: 3MB (3,145,728 bytes)
- Bodies larger than this limit are not processed
- Prevents memory issues and timeouts

Increase if:
- You need to process large payloads
- You have sufficient system resources

### Allow Tag Count

Tracks your tag usage to show personalized "Popular tags":
- Per-context tracking (GET, POST, JSON requests)
- Global popularity tracking
- Shown in context menus

Disable if:
- You don't want usage tracking
- You prefer smaller context menus

### Python Module Path

For custom Python tags that need additional modules:
- Add path to Python libraries
- Used by Jython interpreter
- Separate multiple paths with system path separator

**Example:** `/Users/me/python-libs:/opt/python-modules`

## Resetting Settings

To reset to defaults:
1. Open Settings
2. Manually change settings back to defaults
3. Or unload and reload the extension

Settings are persisted in Burp Suite's extension settings.

## Troubleshooting

### Tags Not Processing

1. Check tags are enabled for the current tool
2. Verify body size is under max limit
3. Confirm tags have correct syntax

### Custom Tags Not Working

1. Verify "Code execution tags enabled" is On
2. Check execution key is valid (use Rehydrate)
3. Look for errors in Burp's alerts

### Performance Issues

1. Disable "Tags in Proxy"
2. Reduce "Max body length"
3. Disable "Allow tag count"
4. Disable AI features

### AI Features Not Working

1. Verify AI settings are enabled
2. Check network connectivity
3. Enable "Debug AI" to see errors
4. Confirm AI service availability
