# Custom Tags

Hackvertor allows you to create custom tags using several scripting languages. This enables you to extend Hackvertor's functionality with your own transformation logic.

## Supported Languages

- **Python** - Uses Jython interpreter
- **JavaScript** - Uses GraalVM engine
- **Java** - Uses BeanShell interpreter
- **Groovy** - Uses Groovy shell
- **AI** - AI-powered code generation

## Creating a Custom Tag

### Via Menu

1. Go to the Hackvertor menu bar
2. Click **Create custom tag** (or press Ctrl+Alt+N)
3. Fill in the tag details:
   - **Tag name**: Unique identifier for your tag
   - **Language**: Select the scripting language
   - **Code**: Your transformation logic
   - **Arguments**: Optional parameters (up to 2)

### Tag Dialog Fields

| Field | Description |
|-------|-------------|
| Tag name | The name used in tags: `<@your_tag_name>` |
| Language | Python, JavaScript, Java, Groovy, or AI |
| Code | The transformation code |
| Number of arguments | 0, 1, or 2 additional arguments |
| Argument type | String or Number |
| Argument name | Variable name in your code |
| Default value | Default if not provided |

## Code Execution Context

Your custom tag code has access to these variables:

| Variable | Description |
|----------|-------------|
| `input` | The text content inside your tag |
| `output` | Set this to your result |
| Argument names | Any arguments defined for your tag |
| `request` | The current Burp `HttpRequest`, when there is one |
| `response` | The current Burp `HttpResponse`, when there is one |
| `executionKey` | The current code execution key |
| `hackvertor` | The Hackvertor instance |

### Request and Response Objects

Since v2.2.51 the Montoya `request` and `response` objects are passed into custom tag code in every language, so a tag can read the message it is running against rather than going through the `context_*` tags:

```python
# Python: pull a header off the live request
output = request.headerValue("Host") if request else ""
```

```javascript
// JavaScript: length of the response body
output = response ? String(response.body().length()) : "0";
```

Both are `null`/`None` when Hackvertor is converting text that has no message behind it, such as typing in the Hackvertor tab, so check before using them. This is what makes request and response data available to [Tag Automator](Tag-Automator) rules.

### Custom Tags as Conditions

A custom tag that outputs `true` or `false` can be used as a predicate by the `check` tag, letting you build conditional payloads:

```
<@check('my_predicate','exec_key')>input</@check> && <@base64>payload</@base64>
```

Arguments fall back to their defaults when a tag is called through `check`. See [Tag Syntax](Tag-Syntax) for the expression rules.

## Examples by Language

### Python Example

**Tag name:** `rot13_custom`

**Code:**
```python
output = input.encode('rot13')
```

**Usage:**
```
<@rot13_custom('exec_key')>Hello</@rot13_custom>
```

### Python with Arguments

**Tag name:** `prefix_suffix`

**Arguments:**
- Argument 1: `prefix` (String)
- Argument 2: `suffix` (String)

**Code:**
```python
output = prefix + input + suffix
```

**Usage:**
```
<@prefix_suffix('exec_key','[',']')>content</@prefix_suffix>
```
Result: `[content]`

### JavaScript Example

**Tag name:** `json_prettify`

**Code:**
```javascript
try {
    var obj = JSON.parse(input);
    output = JSON.stringify(obj, null, 2);
} catch(e) {
    output = "Invalid JSON: " + e.message;
}
```

**Usage:**
```
<@json_prettify('exec_key')>{"name":"test","value":123}</@json_prettify>
```

### JavaScript with Arguments

**Tag name:** `repeat_text`

**Arguments:**
- Argument 1: `times` (Number)

**Code:**
```javascript
var result = '';
for (var i = 0; i < times; i++) {
    result += input;
}
output = result;
```

### Java Example

**Tag name:** `word_count`

**Code:**
```java
String[] words = input.trim().split("\\s+");
output = String.valueOf(words.length);
```

### Groovy Example

**Tag name:** `reverse_words`

**Code:**
```groovy
output = input.split(' ').reverse().join(' ')
```

### AI-Powered Tag

**Tag name:** `smart_transform`

**Prompt:**
```
Transform the input text by capitalizing the first letter of each word
```

The AI will generate appropriate code based on your description.

## Security: Code Execution Key

For security, custom tags require an **execution key**. This prevents unauthorized code execution.

### How It Works

1. When Hackvertor loads, it generates a random 32-character hex key
2. Custom tags include this key as their first argument
3. Tags only execute if the key matches

### In Practice

When you create a custom tag, Hackvertor automatically inserts the execution key:
```
<@my_custom_tag('a1b2c3d4e5f6...')>input</@my_custom_tag>
```

### Rehydrating Tags

If you copy tags from one session to another, the execution key will be invalid. Use the **Rehydrate Tags** button to update all execution keys in the input to the current session's key.

### Enabling Code Execution

By default, code execution tags are disabled. To enable:

1. Go to **Settings** (Ctrl+Alt+S)
2. Enable **Code execution tags enabled**
3. Confirm the security warning

## Managing Custom Tags

### List Custom Tags

1. Go to Hackvertor menu > **List custom tags** (or Ctrl+Alt+L)
2. See all your custom tags in a table
3. Actions available:
   - **Edit** - Modify the tag
   - **Delete** - Remove the tag
   - **Export** - Share to tag store

### Editing Tags

1. Open the custom tags list
2. Select a tag
3. Click **Edit**
4. Modify the code or settings
5. Click **Save**

### Deleting Tags

1. Open the custom tags list
2. Select a tag
3. Click **Delete**
4. Confirm deletion

## Exporting to Tag Store

Share your custom tags with the community:

1. Create or edit a custom tag
2. Click **Export to tag store**
3. Add a description
4. Generate summary (optional, AI-powered)
5. Submit to the GitHub repository

## Importing from Tag Store

Install community tags:

1. Go to Hackvertor menu > **View tag store** (or Ctrl+Alt+T)
2. Browse available tags
3. Click **Install** on desired tags

See [Tag Store](Tag-Store) for more details.

## Best Practices

### Performance

- Keep transformations simple
- Avoid infinite loops
- Handle errors gracefully
- Test with various input sizes

### Security

- Never expose sensitive data in custom tags
- Be cautious with system access
- Review tag store imports before installing

### Code Quality

```python
# Good: Clear and handles edge cases
if input:
    output = input.upper()
else:
    output = ""

# Bad: No error handling
output = input.upper()  # Fails if input is None
```

### Naming Conventions

- Use descriptive names: `json_extract_field` not `jef`
- Use underscores for multi-word names
- Avoid names that conflict with built-in tags

## Troubleshooting

### Tag Not Executing

1. Check that code execution is enabled in settings
2. Verify the execution key is valid (use Rehydrate)
3. Check for syntax errors in your code

### Syntax Errors

The tag will return an error message in the output. Check:
- Missing quotes or brackets
- Invalid language syntax
- Undefined variables

### Performance Issues

- Reduce loop iterations
- Avoid processing very large inputs
- Consider breaking into multiple tags

## Advanced: Accessing Burp Context

Custom tags can access request context using built-in context tags:

```python
# Get current request body
body = "<@context_body/>"

# Get header value
auth = "<@context_header('Authorization')/>"
```

Combine custom logic with context tags for powerful transformations.
