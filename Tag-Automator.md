# Tag Automator

The Tag Automator allows you to create rules that automatically apply transformations to requests and responses. This is useful for automating repetitive encoding tasks during security testing.

## Opening Tag Automator

- Go to Hackvertor menu > **Tag Automator**
- Or press **Ctrl+Alt+A**

## Rule Types

### Context Menu Rules

Rules that appear in the right-click context menu. You manually choose when to apply them.

**Use cases:**
- Quick transformations you frequently need
- Situational encodings
- Complex multi-step operations

### HTTP Handler Rules

Rules that automatically apply to all matching HTTP traffic. These run without manual intervention.

**Use cases:**
- Automatic encoding/decoding for specific endpoints
- Header transformations
- Request/response modifications

**Warning:** HTTP handler rules can slow down Burp Suite and increase memory usage. Use sparingly.

## Creating Rules

### New Rule Dialog

1. Click **New Rule** in the Tag Automator window
2. Configure the rule:

| Field | Description |
|-------|-------------|
| Name | Display name for the rule |
| Type | Context Menu or HTTP Handler |
| Analysis | When to analyze (Request or Response) |
| Modification | Transformation code (Python) |
| Contexts | Which Burp tools (Proxy, Repeater, etc.) |
| Enabled | Toggle rule on/off |

### Rule Configuration Details

#### Name
A descriptive name shown in menus and the rule list.

#### Type
- **Context Menu**: Adds option to right-click menu
- **HTTP Handler**: Runs automatically on matching requests

#### Analysis
- **Request**: Process outgoing requests
- **Response**: Process incoming responses

#### Modification
Python code that performs the transformation. Available variables:
- `request` - The HTTP request object
- `response` - The HTTP response object (if analyzing response)
- Access headers, body, and other request components

#### Contexts
Select which Burp tools the rule applies to:
- **Proxy** - Proxy traffic
- **Repeater** - Repeater requests
- **Intruder** - Intruder attacks
- **Scanner** - Scanner requests
- **Extensions** - Other extension traffic

## Rule Examples

### Example 1: Add Authorization Header

**Name:** Add Bearer Token

**Type:** HTTP Handler

**Analysis:** Request

**Modification:**
```python
# Add or update Authorization header
headers = request.headers()
token = "eyJhbGciOiJIUzI1NiIs..."
request.withHeader("Authorization", "Bearer " + token)
```

### Example 2: Base64 Encode Body

**Name:** Base64 Encode Request Body

**Type:** Context Menu

**Analysis:** Request

**Modification:**
```python
import base64
body = request.bodyToString()
encoded = base64.b64encode(body.encode()).decode()
request.withBody(encoded)
```

### Example 3: Decode Response

**Name:** Auto-decode Base64 Response

**Type:** HTTP Handler

**Analysis:** Response

**Modification:**
```python
import base64
body = response.bodyToString()
try:
    decoded = base64.b64decode(body).decode()
    response.withBody(decoded)
except:
    pass  # Keep original if not valid base64
```

### Example 4: URL Parameter Encoding

**Name:** Encode URL Parameters

**Type:** Context Menu

**Analysis:** Request

**Modification:**
```python
# Custom URL parameter encoding logic
import urllib.parse
# Process specific parameters
```

## Managing Rules

### Rule List

The Tag Automator window shows all rules in a table:

| Column | Description |
|--------|-------------|
| Enabled | Checkbox to enable/disable |
| Type | Context Menu or HTTP Handler |
| Name | Rule name |
| Analysis | Request or Response |
| Modification | Code preview |
| Context | Tool selection |

### Editing Rules

1. Select a rule in the list
2. Click **Edit Rule**
3. Modify settings
4. Click **Save**

### Deleting Rules

1. Select a rule
2. Click **Delete Rule**
3. Confirm deletion

### Enabling/Disabling Rules

- Check/uncheck the **Enabled** column
- Disabled rules don't appear in menus or process traffic

## Import/Export

### Export to Clipboard

1. Select rules to export
2. Click **Export to Clipboard**
3. Rules are copied as JSON

### Import from Clipboard

1. Copy JSON rule configuration
2. Click **Import from Clipboard**
3. Rules are added to your list

### JSON Format

```json
{
  "rules": [
    {
      "name": "My Rule",
      "type": "context_menu",
      "analysis": "request",
      "modification": "# Python code here",
      "contexts": ["repeater", "proxy"],
      "enabled": true
    }
  ]
}
```

## Using Context Menu Rules

When you right-click in a supported Burp tool:

1. Go to **Extensions** > **Hackvertor**
2. Look for **Apply Tag Automation**
3. Select your rule from the submenu
4. The transformation is applied

Rules only appear if:
- They are enabled
- Their context matches the current tool
- Their analysis matches (request menu shows request rules)

## Performance Considerations

### HTTP Handler Impact

HTTP handler rules check **every** matching request/response. This can:
- Slow down Burp Suite
- Increase memory usage
- Affect proxy performance

### Best Practices

1. **Limit scope**: Only enable rules for tools you need
2. **Be specific**: Target specific endpoints if possible
3. **Keep code simple**: Avoid complex operations in rules
4. **Disable when not needed**: Turn off rules you're not actively using
5. **Test first**: Test rules with Context Menu before making them HTTP handlers

### Monitoring

Watch for:
- Burp Suite slowdown
- High memory usage
- Delayed request/response handling

If issues occur, disable HTTP handler rules and switch to Context Menu rules.

## Troubleshooting

### Rule Not Appearing in Menu

- Verify rule is enabled
- Check context matches current tool
- Confirm analysis type matches (request vs response)
- Ensure rule type is Context Menu

### Rule Not Processing Traffic

- Check rule is enabled
- Verify tool is selected in contexts
- Confirm rule type is HTTP Handler
- Check for Python errors in modification code

### Errors in Modification Code

- Test code separately first
- Check Python syntax
- Verify variable names are correct
- Add try/except for error handling

### Performance Issues

- Reduce number of active HTTP handler rules
- Simplify modification code
- Limit to specific tools
- Consider using Context Menu rules instead

## Advanced Usage

### Combining with Hackvertor Tags

Your modification code can include Hackvertor tags:
```python
body = request.bodyToString()
# Use Hackvertor for transformation
encoded = "<@base64>" + body + "</@base64>"
# Hackvertor processes the tags
```

### Conditional Processing

```python
# Only process specific endpoints
url = request.url()
if "/api/sensitive" in url:
    # Apply transformation
    pass
```

### Multiple Transformations

```python
# Chain multiple operations
body = request.bodyToString()
body = body.replace("old", "new")
body = base64.b64encode(body.encode()).decode()
request.withBody(body)
```

## Security Notes

- Rules execute Python code with access to requests/responses
- Be careful with rules from untrusted sources
- Review imported rules before enabling
- HTTP handler rules see all matching traffic
