# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the GitHub wiki repository for **Hackvertor**, a Burp Suite extension for tag-based data transformation in security testing. The repository contains only Markdown documentation files - there is no code to build, test, or run.

## Wiki Structure

- **Home.md** - Main landing page with feature overview
- **_Sidebar.md** - Navigation sidebar shown on all wiki pages
- **Getting-Started.md** - Installation and first steps
- **Tag-Syntax.md** - Core tag syntax documentation
- **Tag-Reference.md** - Complete reference of all built-in tags
- **Custom-Tags.md** - Creating tags with Python, JavaScript, Java, or Groovy
- **Burp-Integration.md** - How Hackvertor integrates with Burp Suite tools

## Hackvertor Tag Syntax

Tags use XML-like syntax: `<@tag_name>content</@tag_name>`

Key patterns:
- Tags with arguments: `<@tag_name(arg1,arg2)>content</@tag_name>`
- String arguments use single quotes: `<@replace('old','new')>`
- Self-closing tags: `<@timestamp/>`
- Nested tags process innermost to outermost
- Decode tags typically prefixed with `d_`: `<@d_base64>`

## Custom Tag Execution Keys

Custom tags (Python, JavaScript, etc.) require an execution key as their first argument for security:
```
<@my_custom_tag('a1b2c3d4e5f6...')>input</@my_custom_tag>
```

The `input` variable contains tag content; set `output` for the result.

## Wiki Linking Convention

Internal wiki links use GitHub wiki format without file extensions:
```markdown
[Tag Syntax](Tag-Syntax)
[Custom Tags](Custom-Tags)
```

## Main Repository

The actual Hackvertor extension code is at: https://github.com/hackvertor/hackvertor
