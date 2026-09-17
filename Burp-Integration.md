# Burp Suite Integration

Hackvertor integrates deeply with Burp Suite, providing tag processing capabilities throughout the application.

## Integration Points

### Main Tab

Hackvertor adds a main tab to Burp Suite's interface.

**Features:**
- Multiple workspace tabs
- Input/output conversion panels, in [Jigsaw mode](Jigsaw-Mode) or Tag mode
- Tag category buttons
- History navigation
- Find and replace
- A **What's new** tab listing recently added features (v2.2.67)

**Access:** Click the "Hackvertor" tab in Burp's main tab bar.

### Message Editor Tab

Hackvertor appears as a tab option in message editors.

**Where it appears:**
- Repeater request/response panels
- Proxy intercept
- Any message editor

**Features:**
- Convert tags before sending
- View converted output (optional)
- Edit requests with tags
- Per-tab history (separate from global history)

**Settings:** Enable "Show output in message editor" to see conversion results.

### Conversion History

Hackvertor maintains conversion history at two levels:

**Per-Tab History:**
- Each message editor tab has its own history
- Navigate with history buttons in the editor
- Preserved within the session

**Global History:**
- Accessible in the main Hackvertor tab
- Shared across all operations
- Tab states persist in project files

### Context Menus

Right-click menus throughout Burp Suite.

**Available in:**
- Proxy History
- Site Map
- Repeater
- Intruder
- Scanner results
- Any request/response view

**See:** [Context Menus](Context-Menus) for full documentation.

### Intruder Payload Processors

Each Hackvertor tag is registered as an Intruder payload processor.

**Usage:**
1. Configure Intruder attack
2. Go to Payloads > Payload processing
3. Add rule > Invoke Burp extension
4. Select `hackvertor_tagname`

**Example:** Add `hackvertor_base64` to Base64 encode all payloads.

**Note:** Only tags without required arguments are available as processors.

### HTTP Handler

Automatic tag processing for HTTP traffic.

**Configuration:**
- Enable per-tool in settings
- Configure Tag Automator rules

**Behavior:**
- Requests are scanned for tags before sending
- Tags are converted to their outputs
- Content-Length is updated (if enabled)

**Tools:**
- Proxy (disabled by default)
- Repeater (enabled by default)
- Intruder (enabled by default)
- Scanner (enabled by default)
- Extensions (enabled by default)

### WebSocket Handler

Tag processing for WebSocket messages.

**Configuration:** Enable "Tags in WebSockets" in settings.

**Behavior:**
- WebSocket messages scanned for tags
- Tags converted before sending

### Hotkeys

Global keyboard shortcuts.

| Shortcut | Action |
|----------|--------|
| Ctrl+Alt+H | Convert tags |
| Ctrl+Alt+D | Smart decode |
| Ctrl+Shift+V | Smart paste |
| Ctrl+Alt+F | Find tag |
| Ctrl+Alt+I | Insert last tag |
| Ctrl+Alt+M | Multi Encoder |
| Ctrl+Alt+N | New custom tag |
| Ctrl+Alt+L | List custom tags |
| Ctrl+Alt+V | Global variables |
| Ctrl+Alt+A | Tag Automator |
| Ctrl+Alt+S | Settings |
| Ctrl+Alt+T | Tag store |

The Ctrl+Alt modifier is configurable under **Settings > Hotkeys** (v2.2.65). See [Keyboard Shortcuts](Keyboard-Shortcuts).

### Bambdas

Hackvertor exposes its conversion engine to Burp's Bambdas, so you can convert tags from a Custom Action, a Proxy/Logger filter, or an HTTP match-and-replace Bambda.

**Getting the snippet:** Hackvertor menu > **Copy Bambda code to clipboard** (v2.2.46), then paste it into your Bambda.

**How it works:** the extension publishes two shared functions as system properties while it is loaded:

| System property | Type | Purpose |
|-----------------|------|---------|
| `hackvertor.convert` | `Function<String,String>` | Converts a string containing Hackvertor tags |
| `hackvertor.getTagExecutionKey` | `Supplier<String>` | Returns the current code execution key |

```java
var hackvertorConvert = (java.util.function.Function) System.getProperties().get("hackvertor.convert");
var hackvertorGetTagExecutionKey = (java.util.function.Supplier) System.getProperties().get("hackvertor.getTagExecutionKey");
if(hackvertorConvert != null && hackvertorGetTagExecutionKey != null) {
  var executionKey = (String) hackvertorGetTagExecutionKey.get();
  logging().logToOutput(hackvertorConvert.apply("<@base64>test</@base64>"));
}
```

The copied snippet includes commented examples for `auto_decode`, `auto_decode_no_decrypt`, `auto_decode_partial` and a code execution tag. Both properties are removed when the extension unloads, so always null-check them.

## Tool-Specific Behavior

### Proxy

**Settings required:** "Tags in Proxy" must be enabled.

**Behavior:**
- All proxy traffic is scanned for tags
- Tags converted before forwarding
- Both request and response (if enabled)

**Caution:** Can affect all traffic through Burp. Enable only when needed.

**Use cases:**
- Testing with automatic encoding
- Intercepting and modifying with tags
- Response decoding

### Repeater

**Settings:** Enabled by default.

**Behavior:**
- Tags in request are converted before sending
- Original tags preserved in editor
- Each send processes tags fresh

**Workflow:**
1. Add tags to request
2. Click Send
3. Tags are converted in the sent request
4. View response
5. Modify tags and resend

### Intruder

**Settings:** Enabled by default.

**Integration methods:**

1. **Tags in positions:**
   - Add tags around payload markers
   - Tags process for each payload

2. **Payload processors:**
   - Use tag as processor
   - Apply to all payloads automatically

**Example with positions:**
```
username=<@base64>§payload§</@base64>
```

**Example with processor:**
1. Set position: `username=§payload§`
2. Add processor: `hackvertor_base64`

### Scanner

**Settings:** Enabled by default.

**Behavior:**
- Scanner requests processed for tags
- Useful for custom scan configurations

### Extensions

**Settings:** Enabled by default.

**Behavior:**
- Requests from other extensions can use Hackvertor tags
- Enables integration with custom tools

## Request Processing Flow

When a request is sent:

1. **Check settings** - Is tool enabled for tag processing?
2. **Scan for tags** - Find all `<@tag>...</@tag>` patterns
3. **Process tags** - Convert innermost to outermost
4. **Update headers** - Recalculate Content-Length (if enabled)
5. **Send request** - Modified request goes to server

## Response Processing

When "Tags in Response" is enabled:

1. Response received from server
2. Body scanned for tags
3. Tags converted
4. Modified response shown in UI

**Use cases:**
- Decoding encoded responses
- Transforming response data

## Theme Integration

Hackvertor adapts to Burp Suite's theme:

**Light themes:**
- GTK, Windows, Aqua
- FlatLaf - Burp Light

**Dark themes:**
- Darcula
- FlatLaf - Burp Dark

UI elements automatically adjust colors and styling.

**Fonts:** the input and output areas use the font configured in Burp rather than a hardcoded one (v2.2.45), so changing Burp's font settings changes Hackvertor's editors too.

## API Support

Hackvertor supports both Burp Suite APIs:

**Legacy API (IBurpExtender):**
- Full compatibility
- Older Burp Suite versions

**Montoya API (BurpExtension):**
- Modern API
- Current Burp Suite versions
- Enhanced features

Both APIs are initialized simultaneously for maximum compatibility.

## Extension Lifecycle

### Loading

When Hackvertor loads:
1. Register with both APIs
2. Initialize UI components
3. Load custom tags from storage
4. Load global variables
5. Register context menus
6. Register hotkeys
7. Register payload processors
8. Set up HTTP/WebSocket handlers

### Unloading

When Hackvertor unloads:
1. Save custom tags
2. Save settings
3. Save tab states
4. Clean up handlers
5. Remove UI components

## State Persistence

Hackvertor saves state in Burp Suite's extension settings:

**Persisted:**
- Custom tags
- Global variables
- Settings
- Tab configurations
- Multi Encoder state
- Tag Automator rules

**Session only:**
- Conversion history
- Last used tag
- Tag usage counts (can be persisted)

## Troubleshooting Integration

### Tags not processing

1. Check tool is enabled in settings
2. Verify extension is loaded
3. Check for syntax errors in tags

### Context menu missing

1. Verify extension is loaded
2. Check right-click in supported area
3. Look under Extensions > Hackvertor

### Hotkeys not working

1. Check for conflicts
2. Verify extension loaded
3. Try menu alternatives

### Performance issues

1. Disable "Tags in Proxy"
2. Reduce Tag Automator rules
3. Check "Max body length" setting
