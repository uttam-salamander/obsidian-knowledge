how to setup # Obsidian CLI Commands

This vault uses Obsidian CLI (built into Obsidian 1.12+). Enable CLI in Settings > General > Command line interface.

## Current Setup
- **Obsidian Version**: 1.12.4
- **Vault Name**: Knowledge
- **Files**: 2 (Untitled.canvas, Welcome.md)
- **Theme**: Default
- **Sync**: Not configured
- **Tags**: None
- **Templates**: Not configured

## Quick Reference

### Vault & Navigation
```bash
obsidian vaults                    # List all vaults
obsidian vault                    # Show vault info
obsidian recents                  # List recently opened files
obsidian reload                   # Reload the vault
```

### Files
```bash
obsidian files                    # List all files
obsidian files folder=<path>      # Filter by folder
obsidian read file=<name>         # Read file contents
obsidian create name=<name>       # Create new file
obsidian create name=<name> content=<text> template=<name>
obsidian delete file=<name>       # Delete file
obsidian move file=<name> to=<path>  # Move/rename file
obsidian open file=<name>          # Open file in Obsidian
```

### Search
```bash
obsidian search query=<text>           # Search vault
obsidian search:context query=<text>   # Search with context
```

### Daily Notes
```bash
obsidian daily                 # Open daily note
obsidian daily:read            # Read daily note
obsidian daily:append content=<text>  # Append to daily
obsidian daily:prepend content=<text> # Prepend to daily
```

### Links & References
```bash
obsidian backlinks file=<name>    # List backlinks
obsidian links file=<name>        # List outgoing links
obsidian orphans                 # List orphan files
obsidian deadends                # List dead-end files
obsidian unresolved              # List broken links
```

### Properties & Tags
```bash
obsidian properties               # List all properties
obsidian property:read file=<name> name=<prop>
obsidian property:set file=<name> name=<prop> value=<val> type=<type>
obsidian tags                     # List all tags
obsidian tag name=<tag>           # Get tag info
```

### Tasks
```bash
obsidian tasks                    # List all tasks
obsidian tasks todo               # List incomplete tasks
obsidian tasks done               # List completed tasks
obsidian task ref=<path:line> toggle
```

### Templates
```bash
obsidian templates                # List templates
obsidian template:read name=<name>
obsidian template:insert name=<template>
```

### Plugins & Themes
```bash
obsidian plugins                  # List all plugins
obsidian plugins:enabled         # List enabled plugins
obsidian plugin:enable id=<id>
obsidian plugin:disable id=<id>
obsidian themes                   # List themes
obsidian theme                    # Show current theme
```

### Sync & History
```bash
obsidian sync:status              # Check sync status
obsidian history file=<name>      # View file history
obsidian history:restore file=<name> version=<n>
obsidian sync:history file=<name>  # View sync versions
```

### Development
```bash
obsidian dev:console              # View console logs
obsidian dev:screenshot path=<file>
obsidian eval code=<js>
```

## Aliases

The CLI supports file resolution by name (like wikilinks) or exact path. Quote values with spaces:
```bash
obsidian open file="My Note"
obsidian create name="New Note" content="Hello\nWorld"
```

## Notes

- Most commands accept `vault=<name>` to target a specific vault
- File resolves by name (like wikilinks), path is exact (folder/note.md)
- Use `\n` for newline, `\t` for tab in content values
