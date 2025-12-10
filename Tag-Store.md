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

```
tag-store/
├── tags.json           # Tag catalog
├── python/             # Python tags
├── javascript/         # JavaScript tags
├── java/              # Java tags
└── groovy/            # Groovy tags
```

### Catalog Format

The `tags.json` file contains:
```json
{
  "tags": [
    {
      "name": "tag_name",
      "author": "username",
      "language": "python",
      "description": "What the tag does",
      "file": "python/tag_name.py"
    }
  ]
}
```

## Contributing Tags

### Guidelines

Before submitting:

1. **Test thoroughly**: Ensure tag works correctly
2. **Write clear description**: Explain what it does and when to use it
3. **Document arguments**: Explain any parameters
4. **Handle errors**: Include error handling
5. **Keep it focused**: One purpose per tag

### Submission Process

1. Fork the Hackvertor repository
2. Add your tag file to appropriate language folder
3. Update `tags.json` with tag metadata
4. Create a pull request
5. Wait for review and merge

### Code Quality

Tags should:
- Be well-formatted
- Include error handling
- Not contain malicious code
- Work with standard Hackvertor inputs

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

### Example Template

```python
# Tag: my_useful_tag
# Description: Does something useful with the input
# Author: your_username
# Arguments: arg1 (string) - Description of argument

try:
    # Your transformation logic
    result = do_something(input, arg1)
    output = result
except Exception as e:
    output = "Error: " + str(e)
```
