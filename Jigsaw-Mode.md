# Jigsaw Mode

Jigsaw mode (added in v2.2.61) lets you build conversions by dragging tag pieces together instead of typing tags by hand. It replaces the plain input area in the Hackvertor tab with a board of interlocking pieces, and the pieces and the raw tags stay in sync in both directions.

## Switching Modes

Above the input area there is a dropdown with two choices:

| Mode | Input area |
|------|------------|
| **Jigsaw mode** | The jigsaw board (default) |
| **Tag mode** | The classic text input where you type tags |

Your choice is remembered between sessions, so if you prefer typing tags, switch to **Tag mode** once and it stays that way.

**Note:** Jigsaw mode is only available in the Hackvertor main tab. Message editor tabs (Repeater, Proxy, etc.) always use the tag input.

## Building a Chain

```
┌──────────────────────────────────────────────┐
│ [Jigsaw mode ▾] [+Text] [Clear board]        │
├──────────────────────────────────────────────┤
│  ┌────────────────┐                          │
│  │ ⣿ hello        │  ← text piece (innermost)│
│  ├────────────────┤                          │
│  │ ⣿ base64       │  ← wraps the piece above │
│  ├────────────────┤                          │
│  │ ⣿ urlencode    │  ← wraps everything above│
│  └────────────────┘                          │
└──────────────────────────────────────────────┘

Serialises to: <@urlencode><@base64>hello</@base64></@urlencode>
```

1. Click **+Text** to add a text piece and type your payload into it
2. Click a tag in the category tabs below the input to add a tag piece
3. Pieces are added onto the currently selected piece, or onto the end of the last chain if nothing is selected

A chain reads **innermost first**: the top piece is the content and every piece below it wraps everything above it. Self-closing tags (tags with no input, such as `<@space/>`) are appended alongside the content rather than wrapping it.

Several chains can sit on the board at once. Each chain is serialised in order, top to bottom, and the results are concatenated.

## Editing Pieces

| Action | How |
|--------|-----|
| Move a piece | Drag it by its grip or its tag name |
| Join pieces | Drag a piece near another one - a ghost outline shows where it will snap |
| Select a piece | Click it |
| Edit tag arguments | Type into the argument fields on the piece itself (choice arguments show a dropdown) |
| Edit text | Type into the text piece |
| Delete the selected piece | Press **Delete** or **Backspace** |
| Delete a chain | Drag it outside the board and release ("Release to remove" appears) |

Hovering a piece shows the tag's tooltip, the same description you get in the tag menus.

### Piece Right-Click Menu

| Option | Effect |
|--------|--------|
| **Delete piece** | Remove just this piece and rejoin the pieces around it |
| **Delete whole chain** | Remove every piece in the chain |
| **Detach from previous piece** | Break the chain here and leave this piece as its own chain |

### Board Right-Click Menu

| Option | Effect |
|--------|--------|
| **Add text piece** | Same as the **+Text** button |
| **Clear board** | Same as the **Clear board** button |

## Staying in Sync with Tag Mode

The board and the tag input are two views of the same thing:

- Rearranging or editing pieces rewrites the input text, so the output panel updates as you drag
- Switching to **Tag mode** shows the tags the board built
- Editing the tags by hand and switching back rebuilds the board from that text
- Anything the parser cannot turn into a tag piece becomes a text piece, so text round-trips unchanged

This means you can start a payload in Jigsaw mode, switch to Tag mode to paste something in, and switch back.

## When to Use Which Mode

**Jigsaw mode is good for:**
- Learning which tags exist and how nesting works
- Reordering a chain of conversions without editing text
- Filling in tag arguments without remembering the argument order

**Tag mode is good for:**
- Pasting in an existing payload
- Large inputs
- Tag expressions and anything else that is quicker to type than to assemble

## See Also

- [Tag Syntax](Tag-Syntax) - The tags the board builds
- [Getting Started](Getting-Started) - The rest of the Hackvertor interface
- [Multi Encoder](Multi-Encoder) - Trying many conversion combinations at once
