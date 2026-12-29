# Software Engineering Tools: Code Editors and Linters

## 1. Code Editors

A code editor is software used by programmers to write and edit source code.

Examples:
- Visual Studio Code (VS Code)
- Sublime Text

### Important Features

1. Syntax Highlighting: Displays different programming elements in different colors to make code easier to read.
2. Autocomplete: Suggests code while a programmer types, saving time and reducing errors.
3. Extensions: Adds extra features and tools to a code editor.

## 2. Linters

A linter is a tool that analyzes source code to identify errors, formatting problems, and coding-style issues.

### ESLint

ESLint is a popular linter used for JavaScript.

Installation:
npm install --save-dev eslint

Configuration:
eslint.config.mjs

Checking code:
npx eslint example.js

Automatically fixing problems:
npx eslint example.js --fix

## 3. Practical Result

I created a JavaScript file named example.js containing intentional coding-style errors.

ESLint initially detected 5 errors and 0 warnings.

After running the automatic fixing command, I checked the file again. ESLint reported no remaining errors or warnings.

## Conclusion

Code editors help programmers write and manage source code efficiently, while linters improve code quality by identifying and helping correct coding problems.
