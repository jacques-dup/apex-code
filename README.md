# apex-code README

## This is not required. Salesforce has its own Apex language support plugin you can use

This plugin is using Yeoman to generate a language support plugin for VSCode/Cursor, using an existing TextMate grammar file.

### What is TextMate
TextMate grammar is just a file format for defining syntax highlighting rules. It's like JSON or XML - just a way to structure data. VS Code uses this format natively.

### Grammar source
- https://github.com/forcedotcom/apex-tmLanguage

## How to install

1. Install vscode/vsce: `npm install -g @vscode/vsce`
1. Open this plugin repository
1. Run `vsce package`
1. Open VSCode/Cursor
1. Navigate to the extensions tab
1. Click to install from .vsix

## Contributing

1. Install vscode/vsce: `npm install -g @vscode/vsce`
1. Clone the repo
1. Run Debugger
