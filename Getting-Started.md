# Getting Started

This guide will help you get started with Hackvertor in Burp Suite.

## Installation

1. Download the Hackvertor JAR file from the [releases page](https://github.com/hackvertor/hackvertor/releases)
2. In Burp Suite, go to **Extensions** > **Installed**
3. Click **Add**
4. Select the Hackvertor JAR file
5. Click **Next** to install

## The Hackvertor Interface

After installation, you'll see a new **Hackvertor** tab in Burp Suite's main tab bar.

### Main Panel

The main Hackvertor panel consists of:

1. **Input Area** (top) - Enter your text and tags here
2. **Output Area** (bottom) - See the converted result
3. **Tag Categories** (tabs below input) - Click to insert tags
4. **Control Buttons** - Various actions like Clear, Swap, Convert

### Control Buttons

| Button | Description |
|--------|-------------|
| **Clear** | Clear both input and output areas |
| **Select input/output** | Select all text in the respective area |
| **Swap** | Swap the contents of input and output |
| **Paste inside tags** | Paste clipboard content inside existing tags |
| **Convert** | Manually trigger tag conversion |
| **Smart Decode** | Automatically detect and decode content (Ctrl+Alt+D) |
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

This works with multiple layers of encoding and supports common formats like Base64, URL encoding, hex, and more.

## Next Steps

- Learn about [Tag Syntax](Tag-Syntax) for writing effective tags
- Browse the [Tag Reference](Tag-Reference) for all available tags
- Create your own [Custom Tags](Custom-Tags)
- Set up automation with [Tag Automator](Tag-Automator)
