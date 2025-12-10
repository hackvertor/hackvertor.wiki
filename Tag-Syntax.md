# Tag Syntax

This page explains Hackvertor's tag syntax and how to use tags effectively.

## Basic Syntax

Hackvertor uses XML-like tags to wrap content for transformation:

```
<@tag_name>content</@tag_name>
```

### Examples

```
<@base64>Hello World</@base64>
→ SGVsbG8gV29ybGQ=

<@uppercase>hello</@uppercase>
→ HELLO

<@md5>password</@md5>
→ 5f4dcc3b5aa765d61d8327deb882cf99
```

## Tags with Arguments

Some tags accept arguments in parentheses:

```
<@tag_name(arg1,arg2)>content</@tag_name>
```

String arguments use single quotes:
```
<@replace('old','new')>old text</@replace>
→ new text
```

Numeric arguments don't need quotes:
```
<@rotN(13)>Hello</@rotN>
→ Uryyb

<@substring(0,5)>Hello World</@substring>
→ Hello
```

### Common Tag Arguments

| Tag | Arguments | Example |
|-----|-----------|---------|
| `rotN` | rotation amount | `<@rotN(13)>text</@rotN>` |
| `substring` | start, length | `<@substring(0,5)>Hello World</@substring>` |
| `replace` | search, replace | `<@replace('a','b')>banana</@replace>` |
| `xor` | key | `<@xor('key')>secret</@xor>` |
| `hmac_sha256` | secret | `<@hmac_sha256('key')>message</@hmac_sha256>` |
| `repeat` | count | `<@repeat(3)>A</@repeat>` |
| `range` | start, end, step | `<@range(1,5,1)></@range>` |
| `ascii2hex` | separator | `<@ascii2hex(' ')>ABC</@ascii2hex>` |
| `utf7` | exclusion pattern | `<@utf7('[A-Za-z0-9]')>text</@utf7>` |

## Self-Closing Tags

Some tags don't require content and can be self-closing:

```
<@get_variable1/>
<@timestamp/>
<@uuid/>
```

## Nested Tags

Tags can be nested to chain transformations. Processing occurs from **innermost to outermost**:

```
<@urlencode_all><@base64>payload</@base64></@urlencode_all>
```

Processing order:
1. `payload` → Base64 encode → `cGF5bG9hZA==`
2. `cGF5bG9hZA==` → URL encode all → `%63%47%46%35%62%47%39%68%5a%41%3d%3d`

### Multi-Level Nesting

```
<@hex_escapes><@base64><@gzip_compress>data</@gzip_compress></@base64></@hex_escapes>
```

Processing:
1. `data` → gzip compress
2. compressed data → Base64 encode
3. Base64 string → hex escape each character

## Multiple Tags

You can use multiple separate tags in the same input:

```
User: <@base64>admin</@base64>
Pass: <@base64>password</@base64>
```

Result:
```
User: YWRtaW4=
Pass: cGFzc3dvcmQ=
```

## Variables

### Setting Variables

Store values for later use:

```
<@set_variable1(false)>my_value</@set_variable1>
```

The `false` argument means the variable is session-only. Use `true` for persistent storage.

### Getting Variables

Retrieve stored values:

```
<@get_variable1/>
```

### Example

```
<@set_variable1(false)>secret</@set_variable1>
Key: <@get_variable1/>
Hash: <@md5><@get_variable1/></@md5>
```

Result:
```
Key: secret
Hash: 5ebe2294ecd0e0f08eab7690d2a6ee69
```

## Context Tags

Access request context information:

| Tag | Description |
|-----|-------------|
| `<@context_request/>` | Full HTTP request |
| `<@context_body/>` | Request body |
| `<@context_url('$host')/>` | URL component ($protocol, $host, $path, etc.) |
| `<@context_header('name')/>` | Header value |
| `<@context_param('name')/>` | Parameter value |

## Regex Pattern Arguments

Some conversion tags use regex patterns to identify values to convert:

```
<@dec2hex('(\\d+)')>The number is 255</@dec2hex>
→ The number is ff

<@hex2dec('([a-f0-9]+)')>Value: ff</@hex2dec>
→ Value: 255
```

The regex pattern in single quotes identifies which parts of the content to transform.

## Code Execution Tags

Tags that execute code (Python, JavaScript, etc.) require an execution key for security:

```
<@python('exec_key')>
output = input.upper()
</@python>
```

The execution key is automatically inserted when creating custom tags through the UI.

## Whitespace Handling

Whitespace inside tags is preserved:

```
<@base64> </@base64>
→ IA==

<@base64>
multiline
content
</@base64>
→ Cm11bHRpbGluZQpjb250ZW50Cg==
```

## Error Handling

If a tag cannot be processed, it may be:
- Returned as-is (malformed tags)
- Return an error message in the output
- Partially processed (inner tags may still work)

### Examples

Incomplete tag (no closing):
```
<@base64>hello
→ <@base64>hello (returned as-is)
```

Invalid argument:
```
<@jwt('INVALID','secret')>{}
→ Unsupported algorithm
```

## Tag Naming Conventions

- Tag names are **case-sensitive**
- Multi-word tags use **underscores**: `html_entities`, `base64url`
- Decode tags typically start with `d_`: `d_base64`, `d_url`
- Hash tags use the algorithm name: `md5`, `sha256`
- HMAC tags are prefixed: `hmac_sha256`

## Best Practices

1. **Start simple**: Test tags individually before nesting
2. **Use the UI**: Click tag buttons to avoid syntax errors
3. **Check output**: Verify transformations produce expected results
4. **Mind the order**: Remember tags process inside-out
5. **Use variables**: Store intermediate values for complex transformations
6. **Smart Decode**: Use Ctrl+Alt+D to auto-detect encodings
