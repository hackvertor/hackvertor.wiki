# Keyboard Shortcuts

Hackvertor provides keyboard shortcuts for quick access to common features.

## Global Shortcuts

These shortcuts work anywhere in Burp Suite when Hackvertor is installed.

| Shortcut | Action | Description |
|----------|--------|-------------|
| **Ctrl+Alt+C** | Convert tags | Process all Hackvertor tags in selection/request |
| **Ctrl+Alt+D** | Smart decode | Auto-detect and decode selected text |
| **Ctrl+Alt+F** | Find a tag | Open tag finder window |
| **Ctrl+Alt+I** | Insert last tag | Wrap selection with last used tag |
| **Ctrl+Alt+M** | Multi Encoder | Open Multi Encoder with selected text |
| **Ctrl+Alt+N** | New custom tag | Create a new custom tag |
| **Ctrl+Alt+L** | List custom tags | Open custom tags list |
| **Ctrl+Alt+V** | Global variables | Open variables manager |
| **Ctrl+Alt+A** | Tag Automator | Open Tag Automator |
| **Ctrl+Alt+S** | Settings | Open Hackvertor settings |
| **Ctrl+Alt+T** | Tag store | View and install community tags |

## Hackvertor Panel Shortcuts

These work within the Hackvertor main tab.

| Shortcut | Action |
|----------|--------|
| **Ctrl+Z** | Undo last change |
| **Ctrl+Y** | Redo last change |
| **Ctrl+A** | Select all text |
| **Ctrl+C** | Copy selected text |
| **Ctrl+V** | Paste from clipboard |
| **Ctrl+X** | Cut selected text |
| **Ctrl+F** | Open find/replace |

## Quick Reference Card

```
┌─────────────────────────────────────────────────┐
│            HACKVERTOR SHORTCUTS                 │
├─────────────────────────────────────────────────┤
│  Ctrl+Alt+D   Smart Decode (auto-detect)       │
│  Ctrl+Alt+C   Convert tags in request          │
│  Ctrl+Alt+I   Insert last used tag             │
│  Ctrl+Alt+M   Multi Encoder window             │
│  Ctrl+Alt+F   Find/search for tags             │
├─────────────────────────────────────────────────┤
│  Ctrl+Alt+N   Create custom tag                │
│  Ctrl+Alt+L   List custom tags                 │
│  Ctrl+Alt+V   Global variables                 │
│  Ctrl+Alt+A   Tag Automator                    │
├─────────────────────────────────────────────────┤
│  Ctrl+Alt+S   Settings                         │
│  Ctrl+Alt+T   Tag store                        │
├─────────────────────────────────────────────────┤
│  Ctrl+Z       Undo                             │
│  Ctrl+Y       Redo                             │
└─────────────────────────────────────────────────┘
```

## Using Shortcuts

### Smart Decode (Ctrl+Alt+D)

The most commonly used shortcut:

1. Select encoded text anywhere in Burp
2. Press **Ctrl+Alt+D**
3. Hackvertor analyzes and wraps with decode tags
4. Original encoding chain is reconstructed

**Example:**
- Select: `SGVsbG8gV29ybGQ=`
- Press Ctrl+Alt+D
- Result: `<@d_base64>SGVsbG8gV29ybGQ=</@d_base64>`

### Insert Last Tag (Ctrl+Alt+I)

Quickly reapply your most recent tag:

1. Select text
2. Press **Ctrl+Alt+I**
3. Selection is wrapped with the last tag you used

**Tip:** After encoding something with base64, use Ctrl+Alt+I to quickly base64 encode other selections.

### Convert Tags (Ctrl+Alt+C)

Process Hackvertor tags in place:

1. Position cursor in request with tags
2. Press **Ctrl+Alt+C**
3. All tags are converted to their outputs

### Find Tag (Ctrl+Alt+F)

Quick tag search and insertion:

1. Press **Ctrl+Alt+F**
2. Type tag name
3. Press Enter or click to insert
4. Selected text is wrapped with chosen tag

### Multi Encoder (Ctrl+Alt+M)

Open the encoding exploration tool:

1. Select text
2. Press **Ctrl+Alt+M**
3. Multi Encoder opens with your text

## Customizing Shortcuts

Hackvertor uses Burp Suite's hotkey system. The shortcuts are registered when the extension loads and cannot be customized within Hackvertor.

If shortcuts conflict with other extensions or system shortcuts:
- Consider which tool you use more frequently
- Use the menu alternatives for less common operations
- Report conflicts as feature requests

## Menu Alternatives

All shortcuts have menu equivalents:

| Shortcut | Menu Path |
|----------|-----------|
| Ctrl+Alt+D | Right-click > Hackvertor > Smart decode |
| Ctrl+Alt+M | Right-click > Hackvertor > Multi Encoder |
| Ctrl+Alt+N | Hackvertor menu > Create custom tag |
| Ctrl+Alt+L | Hackvertor menu > List custom tags |
| Ctrl+Alt+V | Hackvertor menu > Global variables |
| Ctrl+Alt+A | Hackvertor menu > Tag Automator |
| Ctrl+Alt+S | Hackvertor menu > Settings |
| Ctrl+Alt+T | Hackvertor menu > View tag store |

## Troubleshooting Shortcuts

### Shortcut Not Working

1. Verify Hackvertor is loaded (check Extensions tab)
2. Check for conflicts with other extensions
3. Try the menu alternative
4. Restart Burp Suite

### Conflict with Other Software

If system or other application shortcuts override Hackvertor:
- Use menu alternatives
- Close conflicting applications
- Check system keyboard settings

### Shortcut Works Inconsistently

Some shortcuts require:
- Text to be selected (Smart Decode, Multi Encoder)
- Focus in specific areas (Undo/Redo in panel)
- Request context (Convert Tags)

Ensure prerequisites are met before using shortcuts.
