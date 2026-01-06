---
description: Check hackvertor repo for changes and update wiki
allowed-tools: WebFetch, Read, Edit, Write, Glob, Grep, TodoWrite
---

Check the main Hackvertor repository for recent changes and update this wiki accordingly.

## Steps

1. Fetch recent commits from https://github.com/hackvertor/hackvertor/commits/master
2. Fetch the changelog from https://github.com/hackvertor/hackvertor/blob/master/CHANGELOG.md
3. Check for recently merged PRs at https://github.com/hackvertor/hackvertor/pulls?q=is%3Apr+is%3Amerged
4. Compare against current wiki documentation
5. Update relevant wiki pages:
   - **Home.md** - Version number and date
   - **Tag-Reference.md** - New tags
   - **Custom-Tags.md** - New scripting features
   - **Multi-Encoder.md** - UI changes
   - **Context-Menus.md** - New menu options
   - **Settings.md** - New settings
   - **Burp-Integration.md** - Integration changes

## Focus on

- New tags added (check PRs and changelog)
- Changed tag behavior
- New features
- UI changes
- Bug fixes that affect documented behavior
- Version number updates

## Output

Summarize what was updated and list any changes that couldn't be automatically documented (e.g., need screenshots or clarification).
