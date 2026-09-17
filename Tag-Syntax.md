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

## Tag Expressions

Added in v2.2.65, the `check` tag runs any built-in or custom tag against its input and returns `true` or `false`. Combine checks with `&&` and `||`, and negate them with `!`, to make a conversion conditional.

```
<@check('isJson','exec_key')>{"a":1}</@check> && <@base64>foo</@base64>
→ Zm9v
```

### The check Tag

```
<@check(tag_name,'exec_key')>input</@check>
```

| Argument | Description |
|----------|-------------|
| tag name | The built-in or custom tag to run against the input |
| exec key | The code execution key (see [Custom Tags](Custom-Tags)) |

The tag name only needs quoting if it contains an underscore, because a bare tag argument cannot contain one:

```
<@check('is_admin','exec_key')>...</@check>   quoted, has an underscore
<@check(isJson,'exec_key')>...</@check>       bare is fine
```

Two predicates ship with it:

| Tag | Returns true when |
|-----|-------------------|
| `<@isJson>` | The input is a JSON object or array |
| `<@isNumeric>` | The input is a decimal number, with optional sign, fraction and exponent |

Any custom tag that outputs `true` or `false` works as a predicate too. Custom tag arguments fall back to their defaults when called through `check`.

### Operators

| Expression | Output |
|------------|--------|
| `A && B` | `B` when `A` is truthy, otherwise `A` |
| `A \|\| B` | `A` when `A` is truthy, otherwise `B` |
| `!A` | Inverts a check |

Rules to remember:

- **Falsy** means an empty output, the text `false`, or an operand that threw an error
- `&&` binds tighter than `||`, so `A || B && C` means `A || (B && C)`
- Evaluation **short circuits** - an operand that cannot change the outcome never runs, so a tag that would error is skipped
- A boolean result (a bare check, or a negation) renders as **nothing**, like a boolean in JSX
- Whitespace around operators is optional

```
<@check(isJson,'exec_key')>{}</@check> && It is JSON
→ It is JSON

!<@check(isJson,'exec_key')>nope</@check> && Not JSON
→ Not JSON
```

### One Expression per Line

An expression ends at a line break, so a document can hold one expression per line:

```
<@check(isJson,'exec_key')>{}</@check> && That is JSON
!<@check(isJson,'exec_key')>blah</@check> && That is not JSON
```

A line that ends on an operator continues onto the next line:

```
<@check(isJson,'exec_key')>{}</@check> &&
<@base64>foo</@base64>
→ Zm9v
```

### Operators Stay Literal Without a check Tag

Operators are only treated as operators when a `check` tag is present, so existing payloads containing `&&`, `||` or `!` keep working unchanged:

```
<@base64>foo</@base64> && <@md5>x</@md5>
→ Zm9v && 9dd4e461268c8034f5c8564e155c67a6
```

The same applies inside another tag's content - `<@base64>a && b</@base64>` encodes the operators as text.

Expressions also work inside other tags:

```
<@base64><@check(isJson,'exec_key')>{}</@check> && foo</@base64>
→ Zm9v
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
