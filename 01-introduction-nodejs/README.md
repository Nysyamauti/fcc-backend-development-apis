[⬅️ Back to main README](../README.md)

# 🚀 01 - Introduction to Node.js

> Introduction to the Node.js runtime environment, CLI execution flags, and the interactive Read-Eval-Print Loop (REPL).

## 🛠️ Activities
| # | Project | Type | Path |
| --- | --- | --- | :---: |
| 01 | **Learn Node.js REPL** | *Workshop* | - |

## 🧠 Key Concepts
- **Node.js:** JavaScript runtime built on Chrome's V8 engine that overcomes browser limitations, allowing developers to build web servers, command-line tools, and APIs that handle HTTP requests.
- **Non-Interactive Execution:** Running JavaScript directly from the terminal using files (`node app.js`) or flags such as `-e` (evaluate) and `-p` (print).
- **REPL (Read-Eval-Print Loop):** Interactive shell (`node`) that reads JavaScript expressions, evaluates them, prints the output, and loops for the next input.
- **REPL Shortcuts & Dot-Commands:** Using `_` to access the last evaluated result, `.editor` for multi-line code, `.save` / `.load` for session files, and `.exit` (or `Ctrl + C` twice) to quit.

## 💻 Quick Command Reference

```bash
# Check Node.js version
node -v

# Evaluate inline expression (does not print return value)
node -e "2 + 2"

# Evaluate and print result directly
node -p "2 + 2"                # 4

# Run a JavaScript file
node hello.js
```

> Open interactive shell with `node`:

```javascript
// Terminal interactive shell
>

// Variable declaration
> let name = "Goku"     // undefined
> name                  // 'Goku'

// Command for help
> .help
```
