# Getting Started

This guide will help you get started with Hackvertor in Burp Suite.

## Installation

1. In order to use Hackvertor you need to open Burp Suite.
2. Click the Extender tab
3. Click the BApp store tab inside the Extender tab
4. Search for Hackvertor and scroll down and click Hackvertor
5. Then click install on the right

## The Hackvertor Interface

After installation, you'll see a new **Hackvertor** tab in Burp Suite's main tab bar.

### Main Panel

The main Hackvertor panel consists of:

1. **Input Area** (top) - Enter your text and tags here
2. **Output Area** (bottom) - See the converted result
3. **Tag Categories** (tabs below input) - Click to insert tags
4. **Control Buttons** - Various actions like Clear, Swap, Convert
5. **Input Mode dropdown** (above the input) - Switch between [Jigsaw mode](Jigsaw-Mode) and Tag mode

### Input Modes

The input area has two modes and remembers the one you last used:

- **Jigsaw mode** (default) - build conversions by clicking tags and dragging the resulting pieces together. See [Jigsaw Mode](Jigsaw-Mode).
- **Tag mode** - the classic text input where you type or paste tags directly.

Clicking a tag adds a jigsaw piece in Jigsaw mode, or inserts the tag text in Tag mode. Both modes drive the same output panel.

### Control Buttons

| Button | Description |
|--------|-------------|
| **Clear** | Clear both input and output areas |
| **Select input/output** | Select all text in the respective area |
| **Swap** | Swap the contents of input and output |
| **Paste inside tags** | Paste clipboard content inside existing tags |
| **Convert** | Manually trigger tag conversion |
| **Smart Decode** | Automatically detect and decode content (Ctrl+Alt+D) |
| **Smart Paste** | Smart decode the clipboard and paste it at the caret (Ctrl+Shift+V) |
| **Clear tags** | Remove all Hackvertor tags from input |
| **Rehydrate Tags** | Update execution keys in custom tags |

### History Navigation

Navigate through your conversion history:
- **⏮** - Go to first entry
- **←** - Previous entry
- **→** - Next entry
- **⏭** - Go to last entry
- **Clear history** - Clear all history

### Multiple Tabs

Click the **...** tab to create additional Hackvertor workspaces. Each tab maintains its own input/output and history.

### What's New Tab

The **What's new** tab (v2.2.67) lists the features added in recent releases, with a link to this wiki. It sits alongside your workspace tabs and cannot be closed.

## Your First Conversion

1. Go to the **Hackvertor** tab
2. In the input area, type:
   ```
   <@base64>Hello World</@base64>
   ```
3. The output area will show: `SGVsbG8gV29ybGQ=`

## Using Tags from the Menu

Instead of typing tags manually:

1. Type your text in the input area: `Hello World`
2. Select the text
3. Click the **Encode** tab below the input area
4. Click **base64**
5. The selected text is now wrapped: `<@base64>Hello World</@base64>`

## Using in Repeater/Proxy

Hackvertor tags work directly in Burp Suite's request editors:

1. Open a request in Repeater
2. Select a parameter value
3. Right-click and choose **Extensions** > **Hackvertor**
4. Select a tag to wrap the selection
5. Send the request - Hackvertor automatically converts tags before sending

### Example

Original parameter:
```
username=admin
```

With Hackvertor tag:
```
username=<@base64>admin</@base64>
```

When sent, the request contains:
```
username=YWRtaW4=
```

## Context Menu Access

Right-click in various Burp tools to access Hackvertor features:

- **Send to Hackvertor** - Open content in Hackvertor tab
- **Convert tags** - Process all tags in the current request
- **Clear tags** - Remove all Hackvertor tags
- **Smart decode** - Auto-detect and decode selected text
- **Multi Encoder** - Open multi-layer encoding window
- **Insert last tag** - Quickly reinsert the last used tag
- **Tag categories** - Browse and insert tags by category

## Smart Decode

The Smart Decode feature (Ctrl+Alt+D) automatically detects encoding and wraps content with appropriate tags:

1. Select encoded text (e.g., `SGVsbG8gV29ybGQ=`)
2. Press **Ctrl+Alt+D** or click **Smart Decode**
3. Hackvertor identifies it as Base64 and shows: `<@base64>Hello World</@base64>`

This works with multiple layers of encoding and supports common formats like Base64, URL encoding, hex, and more. Base64 detection also handles base64 split across several lines (v2.2.52-v2.2.54), which is what you normally get in SMTP and email bodies.

## Smart Paste

Smart Paste (Ctrl+Shift+V, added in v2.2.57) does the same detection on the way in, so you can paste encoded data and get the decoded version:

1. Copy encoded data from anywhere
2. Put the caret in the Hackvertor input or a Repeater message editor
3. Press **Ctrl+Shift+V** or click **Smart Paste**

It falls back to partial decoding when the whole string isn't encoded, so pasting `id=dGVzdA==&name=x` gives you `id=<@base64>test</@base64>&name=x` - the decoded value, still wrapped in the tag that re-encodes it.

## Next Steps

- Learn about [Tag Syntax](Tag-Syntax) for writing effective tags
- Browse the [Tag Reference](Tag-Reference) for all available tags
- Create your own [Custom Tags](Custom-Tags)
- Set up automation with [Tag Automator](Tag-Automator)
