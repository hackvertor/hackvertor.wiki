# Frequently Asked Questions

Common questions and answers about Hackvertor.

## General Questions

### What is Hackvertor?

Hackvertor is a Burp Suite extension that provides tag-based data transformation. You wrap text in tags like `<@base64>text</@base64>` to encode, decode, hash, encrypt, and transform data during security testing.

### How do I install Hackvertor?

1. Download the JAR from the [releases page](https://github.com/hackvertor/hackvertor/releases)
2. In Burp Suite, go to Extensions > Installed
3. Click Add and select the JAR file

### Is Hackvertor free?

Yes, Hackvertor is free and open source.

### What version of Burp Suite do I need?

Hackvertor works with both Burp Suite Community and Professional editions. It supports both the legacy API and modern Montoya API.

## Tags and Syntax

### How do I use a tag?

Wrap your text in tag markers:
```
<@base64>Hello World</@base64>
```
The text inside is transformed according to the tag.

### Can I nest tags?

Yes, tags process from innermost to outermost:
```
<@urlencode><@base64>payload</@base64></@urlencode>
```

### How do I add arguments to a tag?

Use parentheses with single quotes for strings:
```
<@rotN(13)>Hello</@rotN>
<@replace('old','new')>old text</@replace>
```

### Where can I find a list of all tags?

See the [Tag Reference](Tag-Reference) page for a complete list.

### Why isn't my tag working?

Common issues:
1. Check tag syntax (opening and closing tags must match)
2. Verify the tag name is correct (case-sensitive)
3. For custom tags, ensure code execution is enabled
4. Check for typos in arguments

## Features

### What is Smart Decode?

Smart Decode (Ctrl+Alt+D) automatically detects encoding and wraps selected text with appropriate decode tags. It handles multiple encoding layers, including base64 split over several lines.

### What is Smart Paste?

Smart Paste (Ctrl+Shift+V, v2.2.57) runs the same detection on your clipboard and inserts the decoded result at the caret. It works in the Hackvertor tab and in Repeater. There is also a **Smart Paste** button in the Hackvertor tab.

### What is Jigsaw mode?

Jigsaw mode (v2.2.61) replaces the input area with a board of tag pieces you drag together, instead of typing tags. It is the default; switch to **Tag mode** with the dropdown above the input if you prefer typing, and the choice is remembered. See [Jigsaw Mode](Jigsaw-Mode).

### How do I make a conversion conditional?

Use the `check` tag with `&&`, `||` and `!` (v2.2.65):

```
<@check(isJson,'exec_key')>{}</@check> && <@base64>foo</@base64>
```

`check` runs any built-in or custom tag as a predicate. Operators only become operators when a `check` tag is present, so existing payloads containing `&&` are unaffected. See [Tag Syntax](Tag-Syntax).

### Can I use Hackvertor tags in a Bambda?

Yes. Hackvertor menu > **Copy Bambda code to clipboard** gives you a snippet that calls the conversion engine from a Custom Action, filter or match-and-replace Bambda. See [Burp Integration](Burp-Integration).

### What is Multi Encoder?

Multi Encoder lets you select multiple tags and see all possible transformation combinations. Useful for finding encoding chains that bypass filters.

### What is Tag Automator?

Tag Automator creates rules that automatically apply transformations to requests. Rules can be manual (context menu) or automatic (HTTP handler).

### How do I create custom tags?

1. Go to Hackvertor menu > Create custom tag
2. Choose a language (Python, JavaScript, Java, Groovy)
3. Write your transformation code
4. Use `input` for the tag content and set `output` for the result

See [Custom Tags](Custom-Tags) for details.

### What is the Tag Store?

A repository of community-contributed tags you can browse and install. Access via Hackvertor menu > View tag store.

## Security

### Are custom tags safe?

Custom tags execute code, which is a security consideration:
- Code execution is disabled by default
- An execution key prevents unauthorized execution
- Review custom tags before using them
- Only install tags from trusted sources

### What is the execution key?

A random key generated each session that custom tags require to execute. This prevents copied tags from running without your knowledge.

### How do I enable code execution?

1. Go to Settings (Ctrl+Alt+S)
2. Enable "Code execution tags enabled"
3. Acknowledge the security warning

### Can Hackvertor access my system?

System tags (`system`, `read_file`, `read_url`) can access the system but:
- They require code execution to be enabled
- They require a valid execution key
- They're disabled by default

## Performance

### Hackvertor is slowing down Burp. What can I do?

1. Disable "Tags in Proxy" in settings
2. Disable unused Tag Automator HTTP handler rules
3. Reduce "Max body length" setting
4. Disable "Allow tag count" if not needed

### Tags aren't processing in large requests

The "Max body length" setting (default 3MB) prevents processing of very large bodies. Increase this setting if needed, but be aware of memory implications.

## Integration

### Which Burp tools support Hackvertor?

- Repeater (enabled by default)
- Intruder (enabled by default)
- Scanner (enabled by default)
- Extensions (enabled by default)
- Proxy (disabled by default)
- WebSockets (disabled by default)

Configure in Settings.

### Can I use Hackvertor tags in Intruder payloads?

Yes, each tag is registered as an Intruder payload processor. You can also use tags directly in payload positions.

### Do tags work in automated scans?

Yes, if "Tags in Scanner" is enabled in settings.

## Troubleshooting

### Tags aren't converting in Repeater

1. Check "Tags in Repeater" is enabled in settings
2. Verify tag syntax is correct
3. Try using "Convert tags" from context menu

### Custom tag shows error about execution key

The execution key from another session is invalid. Click "Rehydrate Tags" to update keys to the current session.

### Variable tags return empty

1. Verify the variable exists (Ctrl+Alt+V)
2. Check variable name spelling (case-sensitive)
3. Ensure variable was set before being read

### Multi Encoder shows no results

1. Verify input is not empty
2. Select at least one tag per layer
3. Check category filters aren't hiding all tags
4. Reduce number of selections if hitting limits

### Shortcuts not working

1. Verify Hackvertor is loaded in Extensions
2. Check for conflicts with other extensions
3. Try using menu alternatives
4. Restart Burp Suite

### Hackvertor hotkeys fire while I'm typing

On Windows, AltGr reports itself as Ctrl+Alt, so keyboard layouts that type diacritics with AltGr trigger the Hackvertor hotkeys. Change **Hotkey modifier** under Settings > Hotkeys to Ctrl+Shift or Ctrl+Shift+Alt and reload the extension (v2.2.65).

## Comparison

### How is Hackvertor different from Decoder?

Burp's Decoder is for one-off conversions. Hackvertor:
- Uses tag syntax that stays in requests
- Processes automatically when requests are sent
- Supports custom transformations
- Chains multiple operations
- Integrates throughout Burp Suite

### Can I use Hackvertor with other extensions?

Yes, Hackvertor can process tags from other extensions if "Tags in Extensions" is enabled.

## Contributing

### How do I report a bug?

Open an issue on the [GitHub repository](https://github.com/hackvertor/hackvertor/issues).

### How do I contribute a tag?

1. Create and test your custom tag
2. Export it from the custom tags dialog
3. Submit to the tag-store in the GitHub repository
4. Create a pull request

See [Tag Store](Tag-Store) for details.

### How do I contribute code?

1. Fork the repository
2. Make your changes
3. Run tests: `./gradlew test`
4. Submit a pull request

## Version and Updates

### How do I check my Hackvertor version?

The version is displayed in:
- Extension details in Burp's Extensions tab
- Hackvertor's main tab header

### How do I update Hackvertor?

1. Download the latest JAR
2. Remove the old extension
3. Add the new JAR

### Where can I find release notes?

Check the [GitHub releases page](https://github.com/hackvertor/hackvertor/releases).
