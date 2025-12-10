# Global Variables

Global variables allow you to store values that persist across Hackvertor sessions and can be reused in any tag conversion.

## Opening the Variables Manager

- Go to Hackvertor menu > **Global variables**
- Or press **Ctrl+Alt+V**

## Interface Overview

The Variables Manager shows all your variables in a table:

| Column | Description |
|--------|-------------|
| Name | Variable identifier |
| Value | Stored value |
| Actions | Edit, Delete, Copy buttons |

## Creating Variables

### From the Variables Manager

1. Click **New Variable**
2. Enter a name (alphanumeric and underscores only)
3. Enter the value
4. Click **Save**

### Variable Naming Rules

- Must not be empty
- Only alphanumeric characters and underscores
- Case-sensitive
- Must be unique

**Valid names:** `api_key`, `token1`, `MY_SECRET`, `testValue`

**Invalid names:** `my-var`, `var name`, `123start`

## Using Variables

### In Hackvertor Tags

Use the `get_` prefix with your variable name:

```
<@get_api_key/>
<@get_my_token/>
```

### Example Usage

**Variable:** `secret` = `mysecretkey`

**Input:**
```
Authorization: Bearer <@get_secret/>
```

**Output:**
```
Authorization: Bearer mysecretkey
```

### In Nested Tags

Variables can be used inside other tags:

```
<@base64><@get_username/>:<@get_password/></@base64>
```

If `username` = `admin` and `password` = `secret123`:
```
Output: YWRtaW46c2VjcmV0MTIz
```

## Managing Variables

### Editing Variables

1. Find the variable in the list
2. Click **Edit**
3. Modify the value
4. Click **Save**

### Deleting Variables

1. Find the variable
2. Click **Delete**
3. Confirm deletion

### Copying Variable Tag

1. Find the variable
2. Click **Copy**
3. The tag `<@get_variableName/>` is copied to clipboard

## Persistence

### Session vs Persistent Variables

Variables set through the Variables Manager are **persistent**:
- Saved in Burp Suite's extension settings
- Available across sessions
- Survive Burp Suite restarts

Variables set via `set_variable` tags can be either:
- **Session-only** (`false` flag): Lost when Burp closes
- **Persistent** (`true` flag): Saved like manager variables

```
<@set_variable1(false)>temporary</@set_variable1>  // Session only
<@set_variable1(true)>permanent</@set_variable1>   // Persistent
```

## Use Cases

### API Keys and Tokens

Store frequently used authentication tokens:

```
Variable: bearer_token
Value: eyJhbGciOiJIUzI1NiIs...
```

Usage:
```
Authorization: Bearer <@get_bearer_token/>
```

### Test Credentials

Store test account credentials:

```
Variables:
  test_user = admin
  test_pass = password123
```

Usage:
```
POST /login
username=<@get_test_user/>&password=<@get_test_pass/>
```

### Dynamic Values

Store values that change between tests:

```
Variable: target_id
Value: 12345
```

Usage across multiple requests:
```
GET /api/user/<@get_target_id/>
DELETE /api/user/<@get_target_id/>
```

### Shared Secrets

Store encryption keys:

```
Variable: aes_key
Value: 0123456789abcdef
```

Usage:
```
<@aes_encrypt('<@get_aes_key/>','AES/CBC/PKCS5Padding','1234567890123456')>plaintext</@aes_encrypt>
```

## In-Tag Variable Setting

Besides the Variables Manager, you can set variables using tags:

### Set Variable Tag

```
<@set_variable1(false)>value_here</@set_variable1>
```

Arguments:
- Variable number (1, 2, 3, etc.)
- Persistence flag (`true` or `false`)

### Get Variable Tag

```
<@get_variable1/>
```

### Increment Variable

```
<@increment_var1/>
```

Auto-incrementing counter useful for sequences.

### Decrement Variable

```
<@decrement_var1/>
```

Auto-decrementing counter.

## Variable Scope

### Global Variables (Manager)

- Available everywhere in Hackvertor
- Persist across sessions
- Shared across all tabs

### Tag-Set Variables

- Available after being set in conversion
- Scope depends on persistence flag
- Can be overwritten

### Context Variables

Special variables for request context:

```
<@context_url('$host')/>      // Request host
<@context_header('Cookie')/>  // Cookie header
<@context_param('id')/>       // Parameter value
<@context_body/>              // Request body
<@context_request/>           // Full request
```

## Best Practices

### Naming Conventions

Use clear, descriptive names:
- `jwt_token` not `t1`
- `admin_password` not `pw`
- `encryption_key` not `k`

### Security

- Don't store production secrets
- Use for test/development values
- Clear sensitive variables after testing
- Variables are stored in Burp settings (may be exported)

### Organization

Group related variables with prefixes:
- `auth_token`, `auth_user`, `auth_refresh`
- `test1_id`, `test1_name`, `test2_id`

## Troubleshooting

### Variable Not Found

If `<@get_varname/>` returns nothing:
1. Check variable exists in manager
2. Verify spelling (case-sensitive)
3. Check for typos in tag syntax

### Value Not Updating

If changes don't reflect:
1. Make sure you saved the variable
2. Re-run the conversion
3. Check you're editing the right variable

### Variable Lost After Restart

If variables disappear:
1. Check they were created in the manager (persistent)
2. Variables set with `false` flag are session-only
3. Verify Burp Suite saved settings on exit
