# Tag Store

The Tag Store is a repository of community-contributed custom tags that you can browse, install, and use in Hackvertor.

## Opening the Tag Store

- Go to Hackvertor menu > **View tag store**
- Or press **Ctrl+Alt+T**

## Interface Overview

The Tag Store window displays available tags in a table:

| Column | Description |
|--------|-------------|
| Name | Tag name |
| Author | Creator of the tag |
| Language | Implementation language (Python, JS, Java, Groovy) |
| Description | What the tag does |
| Status | Installed or not |

## Browsing Tags

### Viewing Tag Details

Click on a tag to see:
- Full description
- Code implementation
- Usage examples
- Author information

### Filtering Tags

- Use the search box to filter by name or description
- Filter by language if looking for specific implementations

## Installing Tags

### From the Tag Store

1. Open the Tag Store
2. Find a tag you want
3. Click **Install**
4. Tag is added to your custom tags

### After Installation

- Tag appears in Custom category
- Available in all tag menus
- Can be edited like any custom tag

## Exporting Your Tags

Share your custom tags with the community:

### Exporting from Custom Tags

1. Go to Hackvertor menu > **List custom tags**
2. Select a tag
3. Click **Export to tag store**
4. Fill in the export form:
   - Description
   - Summary (optional, AI-generated)
   - Author name

### What Gets Exported

- Tag name
- Implementation code
- Language
- Arguments
- Description

### Submitting to Repository

After export:
1. Code is formatted for submission
2. Submit to the Hackvertor GitHub repository
3. Create a pull request with your tag
4. Tag becomes available to all users after review

## Tag Store Repository

### Location

Tags are stored in the GitHub repository:
`https://github.com/hackvertor/hackvertor/tree/master/tag-store`

### Structure

Each tag has its own folder with the same name as the tag:

```
tag-store/
├── tag-store.json      # Tag catalog
├── hello_world/        # Example tag folder
│   └── hello_world.py  # Tag implementation
├── base62_encode/
│   └── base62_encode.py
└── pretty_json/
    └── pretty_json.js
```

### Catalog Format

The `tag-store.json` file contains an array of tag definitions:

```json
[
  {
    "tagName": "base62_encode",
    "description": "Performs a base62 encode.",
    "author": "H1v0lt4g3",
    "numberOfArgs": 0,
    "language": "Python"
  },
  {
    "tagName": "hello_world",
    "description": "An example tag that shows the JSON structure.",
    "author": "hackvertor",
    "numberOfArgs": 2,
    "argument1": "strHello",
    "argument1Type": "String",
    "argument1Default": "Hello world",
    "argument2": "intTest",
    "argument2Type": "Number",
    "argument2Default": "1337",
    "language": "Python"
  }
]
```

For tags with arguments, add fields for each argument:
- `argument1`, `argument1Type`, `argument1Default`
- `argument2`, `argument2Type`, `argument2Default`

Argument types can be: `String` or `Number`

## Contributing Tags

### Rules of Submission

Before submitting, ensure you follow these rules:

1. **One tag per pull request**: Only submit one tag per pull request
2. **Single file only**: There should only be one file with your code - you cannot import multiple files
3. **Naming convention**: Create a folder with your tag name, and the file inside should also have the same name (e.g., `my_tag/my_tag.py`)
4. **Author property**: The author property must reflect your GitHub username
5. **No obfuscation**: Any form of obfuscated code will be rejected
6. **No malicious code**: Malicious code submissions are prohibited
7. **Test first**: You must test your tag before submission

### Submission Process

1. Create and test your custom tag in Hackvertor
2. Use "Export to tag store" feature from the tag editor
3. Fork the Hackvertor repository
4. Add your tag's JSON data to `tag-store.json`
5. Create a folder in `tag-store/` with your tag name
6. Add your code file inside with the same name and appropriate extension
7. Submit a pull request
8. Wait for review (approval may take some time)

## Security Considerations

### Before Installing Tags

- Review the code before installing
- Understand what the tag does
- Tags can execute arbitrary code
- Only install from trusted sources

### Code Execution

Installed tags execute with the same permissions as other custom tags:
- Require code execution key
- Require "Code execution tags enabled" setting
- Have access to input/output variables

### Reporting Issues

If you find a problematic tag:
1. Don't install it
2. Report to the repository maintainers
3. Open a GitHub issue

## Updating Tags

### Checking for Updates

Currently, tags don't auto-update. To get updated versions:

1. Open Tag Store
2. Find the updated tag
3. Reinstall (overwrites existing)

### Manual Updates

If you've modified an installed tag:
1. Your changes will be overwritten on reinstall
2. Export your modified version first
3. Consider contributing improvements back

## Troubleshooting

### Tags Not Loading

1. Check internet connectivity
2. Verify GitHub is accessible
3. Try refreshing the Tag Store

### Installation Failed

1. Check for naming conflicts
2. Verify tag file format is valid
3. Look for errors in Burp alerts

### Tag Not Working After Install

1. Verify code execution is enabled
2. Check the tag appears in custom tags list
3. Use Rehydrate to update execution key
4. Test with simple input first

## Popular Tags

Some commonly used tags from the store:

### Encoding/Decoding
- Additional base encodings
- Custom escape sequences
- Format-specific encoding

### Security Testing
- Payload generators
- Fuzzing helpers
- Bypass techniques

### Data Processing
- JSON manipulation
- XML handling
- Format conversion

### Utilities
- Timestamp conversion
- Random data generation
- String manipulation

## Creating Quality Tags

### Tips for Contributors

1. **Solve a real problem**: Create tags that help with actual testing needs
2. **Be thorough**: Handle edge cases and errors
3. **Document well**: Help users understand when and how to use your tag
4. **Test extensively**: Verify with various inputs
5. **Keep it simple**: Single-purpose tags are more useful than complex ones

### Example: hello_world Tag

The `hello_world` tag demonstrates the structure. Here's the JSON entry in `tag-store.json`:

```json
{
  "tagName": "hello_world",
  "description": "An example tag that shows the JSON structure.",
  "author": "hackvertor",
  "numberOfArgs": 2,
  "argument1": "strHello",
  "argument1Type": "String",
  "argument1Default": "Hello world",
  "argument2": "intTest",
  "argument2Type": "Number",
  "argument2Default": "1337",
  "language": "Python"
}
```

And the implementation file at `tag-store/hello_world/hello_world.py`:

```python
output = input + strHello + str(intTest)
```

Note: The `input` variable contains the tag input, argument variables (like `strHello` and `intTest`) are automatically available based on your JSON definition, and you assign the result to `output`.
