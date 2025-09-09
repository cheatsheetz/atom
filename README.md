# Atom Cheat Sheet (Legacy Reference)

⚠️ **Note: Atom was sunset by GitHub on December 15, 2022. This cheat sheet serves as a legacy reference for existing users migrating to other editors.**

## Installation and Setup (Historical)

### Installation (No Longer Available)
```bash
# Ubuntu/Debian (archived)
sudo apt install atom

# macOS (archived)  
brew install --cask atom

# Windows (archived)
choco install atom
```

### Migration Alternatives
- **VS Code**: Most feature-compatible alternative
- **Sublime Text**: Lightweight, fast alternative
- **Neovim**: Terminal-based alternative
- **Pulsar**: Community fork of Atom (continuing development)

## Essential Shortcuts

### General Navigation
| Shortcut | Action |
|----------|---------|
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+P` | Fuzzy Finder |
| `Ctrl+B` | Browse Open Files |
| `Ctrl+Shift+B` | Browse Git Modified Files |
| `Ctrl+T` | Search Project Symbols |
| `Ctrl+R` | Search File Symbols |
| `Ctrl+G` | Go to Line |
| `Ctrl+M` | Go to Matching Bracket |
| `Alt+Right/Left` | Move to Word Boundary |

### File Operations
| Shortcut | Action |
|----------|---------|
| `Ctrl+N` | New File |
| `Ctrl+O` | Open File |
| `Ctrl+S` | Save File |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+W` | Close Tab |
| `Ctrl+Shift+W` | Close Window |
| `Ctrl+Shift+T` | Reopen Closed Item |
| `Ctrl+Tab` | Switch Between Open Files |

### Editing
| Shortcut | Action |
|----------|---------|
| `Ctrl+D` | Select Next |
| `Ctrl+L` | Select Line |
| `Ctrl+Shift+D` | Duplicate Line |
| `Ctrl+Shift+K` | Delete Line |
| `Ctrl+Up/Down` | Move Line Up/Down |
| `Ctrl+Shift+Up/Down` | Duplicate Line Up/Down |
| `Ctrl+J` | Join Lines |
| `Ctrl+/` | Toggle Comments |
| `Ctrl+[` / `Ctrl+]` | Indent/Unindent |

### Multiple Cursors
| Shortcut | Action |
|----------|---------|
| `Ctrl+Click` | Add Cursor |
| `Alt+Shift+Up/Down` | Add Cursor Above/Below |
| `Ctrl+D` | Select Next Occurrence |
| `Ctrl+K+D` | Skip Current Selection |
| `Ctrl+Shift+L` | Split into Lines |
| `Alt+F3` | Find All |

### Search and Replace
| Shortcut | Action |
|----------|---------|
| `Ctrl+F` | Find in Buffer |
| `Ctrl+Shift+F` | Find in Project |
| `F3` | Find Next |
| `Shift+F3` | Find Previous |
| `Ctrl+H` | Replace in Buffer |
| `Ctrl+Shift+H` | Replace in Project |

## Packages and Themes

### Essential Community Packages
```text
Core Development:
- autocomplete-plus
- bracket-matcher
- file-icons
- minimap
- git-plus
- project-manager

Language Support:
- language-javascript
- language-python
- language-html
- language-css
- emmet
- linter

Productivity:
- atom-beautify
- highlight-selected
- pigments
- color-picker
- advanced-open-file
- tree-view-git-status

UI Enhancement:
- atom-material-ui
- atom-material-syntax
- one-dark-ui
- one-light-ui
```

### Package Installation
```bash
# Command line installation
apm install package-name

# Multiple packages
apm install package1 package2 package3

# From GitHub
apm install user/repository

# List installed packages
apm list

# Update packages
apm update
```

### Package Development
```javascript
// package.json example
{
  "name": "my-package",
  "main": "./lib/my-package",
  "version": "0.0.0",
  "description": "A short description",
  "keywords": ["atom", "package"],
  "activationCommands": {
    "atom-workspace": "my-package:toggle"
  },
  "repository": "https://github.com/user/my-package",
  "license": "MIT",
  "engines": {
    "atom": ">=1.0.0 <2.0.0"
  }
}
```

## Customization

### Config.cson Settings
```cson
"*":
  core:
    projectHome: "/Users/username/Projects"
    telemetryConsent: "no"
    themes: [
      "one-dark-ui"
      "one-dark-syntax"
    ]
  editor:
    fontSize: 14
    fontFamily: "Source Code Pro"
    showIndentGuide: true
    tabLength: 2
    softWrap: true
    scrollPastEnd: true
  "bracket-matcher":
    autocompleteBrackets: true
  minimap:
    plugins:
      "git-diff": true
      "highlight-selected": true
  "tree-view":
    hideIgnoredNames: true
    hideVcsIgnoredFiles: true
```

### Keymap Customization
```cson
'atom-workspace':
  'ctrl-alt-r': 'application:reload-window'
  'ctrl-shift-c': 'tree-view:copy-full-path'

'atom-text-editor':
  'ctrl-shift-alt-d': 'editor:duplicate-lines'
  'ctrl-k ctrl-w': 'editor:toggle-soft-wrap'

'.platform-darwin':
  'cmd-shift-z': 'core:redo'
```

### Stylesheet Customization
```less
// styles.less example
atom-text-editor {
  .cursor {
    border-color: #ff0000;
    border-width: 2px;
  }
}

.tree-view {
  font-size: 12px;
  
  .selected:before {
    background: #3c3c3c;
  }
}

.tab-bar {
  .tab {
    font-size: 11px;
    
    &.active {
      background: #2d2d2d;
    }
  }
}
```

## Themes Development

### Creating a Syntax Theme
```less
// colors.less
@very-light-gray: #c5c8c6;
@light-gray: #969896;
@gray: #373b41;
@dark-gray: #282a2e;
@very-dark-gray: #1d1f21;

@cyan: #8abeb7;
@blue: #81a2be;
@purple: #b294bb;
@green: #b5bd68;
@red: #cc6666;
@orange: #de935f;
@light-orange: #f0c674;
```

```less
// index.less
@import "colors";

.syntax--comment {
  color: @light-gray;
  font-style: italic;
}

.syntax--string {
  color: @green;
}

.syntax--constant.syntax--numeric {
  color: @orange;
}

.syntax--keyword {
  color: @purple;
  font-weight: bold;
}
```

### UI Theme Structure
```text
my-ui-theme/
├── styles/
│   ├── ui-variables.less
│   ├── base.less
│   ├── buttons.less
│   ├── tabs.less
│   ├── tree-view.less
│   └── editor.less
├── index.less
└── package.json
```

## Best Practices and Tips

### Performance Optimization
```cson
core:
  disabledPackages: ["package-name"]
  useReactEditor: true

editor:
  useShadowDOM: false
  softWrap: false # For large files
```

### Project Management
- Use `.atom/config.cson` for project-specific settings
- Create project templates with consistent structure
- Use Git integration for version control
- Organize packages by project type

### Development Workflow
1. **Use linters**: Install language-specific linting packages
2. **Configure build tools**: Set up custom build commands
3. **Version control**: Use git-plus for enhanced Git workflow  
4. **Code formatting**: Use atom-beautify for consistent formatting
5. **Snippets**: Create custom snippets for repetitive code

## Migration Guide

### Migrating to VS Code
```json
// Similar VS Code extensions for Atom packages
{
  "atom-beautify": "Prettier",
  "minimap": "Minimap",
  "file-icons": "Material Icon Theme", 
  "git-plus": "GitLens",
  "project-manager": "Project Manager",
  "emmet": "Emmet",
  "linter": "ESLint",
  "pigments": "Color Highlight"
}
```

### Settings Migration
```javascript
// Atom to VS Code settings mapping
{
  "fontSize": "editor.fontSize",
  "fontFamily": "editor.fontFamily", 
  "tabLength": "editor.tabSize",
  "softWrap": "editor.wordWrap",
  "showIndentGuide": "editor.renderIndentGuides"
}
```

### Keymap Migration
Most Atom shortcuts work in VS Code, but some differences:
- `Ctrl+Shift+P`: Command Palette (same)
- `Ctrl+P`: Quick Open (same)
- `Ctrl+G`: Go to Line (same)
- `Ctrl+D`: Add Selection to Next Find Match (same)

## Alternative Editors

### Pulsar (Community Fork)
- Direct successor to Atom
- Maintains package compatibility
- Active community development
- Available at https://pulsar-edit.dev/

### VS Code Migration
- Most feature-compatible
- Large extension marketplace  
- Active Microsoft development
- Cross-platform support

### Sublime Text
- Lighter weight
- Faster performance
- Extensive package ecosystem
- One-time purchase license

## Legacy Resources

### Historical Documentation
- [Atom Flight Manual (archived)](https://flight-manual.atom.io/)
- [Atom Package Registry (archived)](https://atom.io/packages)
- [Atom API Documentation (archived)](https://atom.io/docs/api)
- [Community Discussions (archived)](https://discuss.atom.io/)

### Community Forks and Alternatives
- [Pulsar Editor](https://pulsar-edit.dev/) - Direct community fork
- [VS Code](https://code.visualstudio.com/) - Microsoft's alternative
- [Sublime Text](https://www.sublimetext.com/) - Lightweight alternative
- [Neovim](https://neovim.io/) - Terminal-based alternative

## Final Notes

Atom served the development community well from 2014-2022 as a hackable text editor. While it's no longer maintained, its influence lives on in:

1. **Electron Framework**: Originally developed for Atom, now powers many desktop apps
2. **Tree-sitter**: Parsing system that continues to be used in modern editors
3. **Community**: Many former Atom contributors now work on Pulsar and other editors
4. **Package Ecosystem**: Inspired package management in other editors

For current projects, migrating to actively maintained alternatives like VS Code, Pulsar, or Sublime Text is recommended.