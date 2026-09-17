# Context Menus

Hackvertor integrates with Burp Suite's right-click context menus throughout the application. This page documents all context menu options and when they appear.

## Where Context Menus Appear

Hackvertor context menus are available in:

- **Message Editor Request** - When editing requests
- **Message Viewer Request** - When viewing requests
- **Message Viewer Response** - When viewing responses
- **Site Map** - Tree and table views
- **Proxy History** - Request/response list
- **Repeater** - Request editor
- **Intruder** - Payload positions
- **Scanner Results** - Request details

## Accessing the Menu

1. Right-click on selected text or in a request/response area
2. Navigate to **Extensions** > **Hackvertor**
3. Choose from available options

**Shortcut labels:** menu items show the hotkey combination that is currently configured. If you change the hotkey modifier in **Settings > Hotkeys** (v2.2.65), the labels on this page read Ctrl+Shift+D, Ctrl+Shift+Alt+D and so on instead of Ctrl+Alt+D. See [Keyboard Shortcuts](Keyboard-Shortcuts).

## Context Menu Options

### Send to Hackvertor

Sends the current request or selected text to a new Hackvertor tab.

**Location:** Main menu level

**Behavior:**
- Opens a new tab in the Hackvertor panel
- Selected text is wrapped in `<@auto_decode_no_decrypt>` tags
- If no selection, entire request/body is sent

**Use case:** Start working with a request in Hackvertor's full interface.

### Send Selection to Hackvertor

Sends only the selected text to Hackvertor. Available for both requests and responses.

**Location:** Main menu level (requires text selection)

**Behavior:**
- Opens new Hackvertor tab with selected text
- Works on both request and response selections
- Useful for quickly analyzing specific portions of data

### Send Response to Hackvertor

Sends response content to Hackvertor for analysis.

**Location:** Main menu level (only on responses)

**Behavior:**
- Opens new Hackvertor tab
- If text is selected, sends selected text
- If no selection, sends entire response body
- Wrapped in auto-decode tags

### Apply Tag Automation

Submenu showing enabled Tag Automator rules.

**Location:** Main menu level

**Behavior:**
- Shows only enabled context menu rules
- Rules filtered by current tool (Repeater, Proxy, etc.)
- Rules filtered by analysis type (request/response)

**See also:** [Tag Automator](Tag-Automator)

### Insert Last Tag

Quickly wraps selection with the most recently used tag.

**Location:** Main menu level

**Shortcut:** Ctrl+Alt+I

**Behavior:**
- Remembers last tag you applied
- Wraps current selection with that tag
- Useful for repetitive encoding tasks

**Example:** If you last used `<@base64>`, this wraps selection as `<@base64>selection</@base64>`

### Copy URL

Copies the URL after processing any Hackvertor tags.

**Location:** Main menu level

**Behavior:**
- Extracts URL from request
- Processes any tags in the URL
- Copies result to clipboard

**Use case:** Get the actual URL that will be sent after tag conversion.

### Convert Tags

Processes all Hackvertor tags in the current request/selection.

**Location:** Main menu level

**Shortcut:** Ctrl+Alt+C

**Behavior:**
- Finds all `<@tag>...</@tag>` patterns
- Converts them to their outputs
- Modifies the request in place

**Example:**
Before: `GET /api?user=<@base64>admin</@base64>`
After: `GET /api?user=YWRtaW4=`

### Clear Tags

Removes all Hackvertor tags from the input.

**Location:** Main menu level

**Behavior:**
- Strips tag wrappers
- Leaves content intact
- Useful for cleanup

**Example:**
Before: `<@base64>hello</@base64>`
After: `hello`

### Learn Encoding from This Request

Uses AI to analyze and learn encoding patterns.

**Location:** Main menu level (requires settings)

**Requirements:**
- AI support enabled
- "Learn from Repeater" setting enabled

**Behavior:**
- Analyzes request for encoding patterns
- Learns common transformations
- Helps with auto-encoding in future

### Smart Decode (Ctrl+Alt+D)

Automatically detects and decodes selected text. In v2.2.42, the "smart decode" and "super decode" features were merged into this single unified action for a streamlined experience.

**Location:** Main menu level

**Requirements:** Text must be selected

**Shortcut:** Ctrl+Alt+D

**Behavior:**
- Analyzes selected text
- Identifies encoding (Base64, URL, hex, deflate, base32, etc.)
- Wraps with appropriate decode tags
- Handles multiple encoding layers
- Detects compressed headers (e.g., gzip, deflate)
- Uses stricter matching rules for better accuracy
- Decodes base64 split across several lines, common in SMTP and email bodies (v2.2.52-v2.2.54)

**Example:**
Select: `SGVsbG8gV29ybGQ=`
Result: `<@d_base64>SGVsbG8gV29ybGQ=</@d_base64>`

### Multi Encoder (Ctrl+Alt+M)

Opens the Multi Encoder window.

**Location:** Main menu level

**Requirements:** Text must be selected

**Shortcut:** Ctrl+Alt+M

**Behavior:**
- Opens Multi Encoder window
- Selected text becomes input
- Explore multiple encoding combinations

**See also:** [Multi Encoder](Multi-Encoder)

### Popular Tags for This Context

Shows most-used tags based on current request type.

**Location:** Submenu

**Requirements:** "Allow tag count" setting enabled

**Categories:**
- **GET requests** - Tags commonly used with GET
- **POST requests** - Tags for POST bodies
- **JSON requests** - Tags for JSON content

**Behavior:**
- Tracks your tag usage per context
- Shows top tags for similar requests
- Quick access to frequently used tags

### Popular Tags

Shows globally most-used tags across all contexts.

**Location:** Submenu

**Requirements:** "Allow tag count" setting enabled

**Behavior:**
- Tracks all tag usage
- Sorted by frequency
- Quick access to your favorites

### Tag Categories

Submenus for each tag category.

**Location:** Individual submenus

**Categories:**
- Encode
- Decode
- Hash
- HMAC
- String
- Convert
- Math
- Compression
- Encrypt
- Decrypt
- Variables
- Conditions
- Date
- Fake
- Charsets
- Languages
- System
- Custom
- XSS

**Behavior:**
- Each category expands to show available tags
- Click tag to wrap selection
- Tags without arguments are applied directly
- Tags with arguments show input dialog

## Menu Structure Diagram

```
Right-click → Extensions → Hackvertor
├── Send to Hackvertor
├── Send selection to Hackvertor (when text selected)
├── Send response to Hackvertor (responses only)
├── Apply Tag Automation ►
│   └── [Your automation rules]
├── Insert last tag
├── Copy URL
├── Convert tags
├── Clear tags
├── Learn encoding from this request (if AI enabled)
├── ─────────────
├── Smart decode (CTRL+Alt+D)
├── Multi Encoder (Ctrl+Alt+M)
├── ─────────────
├── Popular tags for this context ► (if enabled)
├── Popular tags ► (if enabled)
├── ─────────────
├── Encode ►
│   ├── base64
│   ├── base32
│   ├── hex
│   └── ... (all encoding tags)
├── Decode ►
├── Hash ►
├── HMAC ►
├── String ►
├── Convert ►
├── Math ►
├── Compression ►
├── Encrypt ►
├── Decrypt ►
├── Variables ►
├── Conditions ►
├── Date ►
├── Fake ►
├── Charsets ►
├── Languages ►
├── System ►
├── Custom ►
└── XSS ►
```

## Tags with Arguments

When you select a tag that requires arguments:

1. A dialog appears
2. Enter required argument values
3. Click OK to apply
4. Tag wraps selection with your arguments

**Example:** Selecting `rotN` prompts for rotation amount:
- Enter: `13`
- Result: `<@rotN(13)>selection</@rotN>`

## Selection Behavior

### With Text Selected

- Tags wrap the selected text
- `<@tag>selected text</@tag>`

### Without Selection

- Some operations work on entire request
- Some operations are disabled (Smart Decode, Multi Encoder)
- Tags may insert at cursor or wrap nothing

## Tool-Specific Behavior

### In Repeater

- Full menu available
- Tags processed before sending
- History maintains tag versions

### In Proxy

- Menu available if configured
- Tags processed based on "Tags in Proxy" setting
- Be cautious with automatic tag processing

### In Intruder

- Menu available for payload configuration
- Tags work in payload markers
- Each tag is also an Intruder payload processor

### In Scanner

- Menu available for request editing
- Tags processed if "Tags in Scanner" enabled

## Customizing Context Menus

Context menu content is influenced by:

1. **Settings** - Which tools have tags enabled
2. **Tag Automator** - Custom rules appear in menu
3. **Tag Count** - Popular tags sections
4. **Custom Tags** - Appear in Custom category
5. **Tool Context** - Request vs response menus differ

## Tips

### Quick Encoding Workflow

1. Select parameter value
2. Right-click > Hackvertor > Encode > base64
3. For same encoding again: Ctrl+Alt+I

### Finding Tags Quickly

1. Use Tag Finder (Ctrl+Alt+F) for searching
2. Popular tags for common operations
3. Learn keyboard shortcuts for favorites

### Chained Encodings

1. Apply first tag via menu
2. Select result (including tags)
3. Apply second tag via menu
4. Result: nested tags
