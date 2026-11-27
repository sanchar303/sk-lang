<div align="center">
  <img src="favicon.png" alt="SKLang Logo" width="96" height="96" />
  <h1>SKLang</h1>
  <p><strong>A lightweight, human-readable programming language that compiles directly into standalone Windows <code>.exe</code> binaries.</strong></p>

  <p>
    <a href="./compiler.exe">
      <img src="https://img.shields.io/badge/Download-compiler.exe-16a34a?style=for-the-badge&logo=windows&logoColor=white" alt="Download compiler.exe" />
    </a>
    <a href="./skide.exe">
      <img src="https://img.shields.io/badge/Download-skide.exe-2563eb?style=for-the-badge&logo=windows&logoColor=white" alt="Download skide.exe" />
    </a>
    <img src="https://img.shields.io/badge/Target-Windows%20.exe-0ea5e9?style=for-the-badge" alt="Target Windows .exe" />
    <img src="https://img.shields.io/badge/Extension-.sk-1e293b?style=for-the-badge" alt="Extension .sk" />
  </p>

  <p>
    <strong>Direct Compiler Download:</strong> <a href="./compiler.exe"><code>compiler.exe</code></a> &bull;
    <strong>Direct IDE Download:</strong> <a href="./skide.exe"><code>skide.exe</code></a>
  </p>
</div>

---

## Overview

**SKLang** turns clean, indentation-driven `.sk` source files into native Windows executables with zero external runtime dependencies. Write and run programs inside **[`skide.exe`](./skide.exe)** or compile directly from the terminal with **[`compiler.exe`](./compiler.exe)**. Every compiled `.exe` supports custom window titles, embedded `.png`/`.ico` icons, native text-to-speech, shell command execution, and automatic pause-on-exit so double-clicked apps never close before you read the output.

---

## Quick Start

1. Download **[`compiler.exe`](./compiler.exe)** and place it in your project folder (or add its folder to your Windows `PATH`).
2. Create a source file with the compulsory **`.sk`** extension (e.g., `hello.sk`).
3. Compile from Command Prompt or PowerShell:

```bat
compiler.exe hello.sk
```

*(If `compiler.exe` is in your `PATH`, you can simply run `compiler hello.sk`.)*

### Compiler Output

```text
[compiler.exe] : hello.sk
[EXECUTABLE] : hello.exe
```

### Command Options

| Command | Description |
| :--- | :--- |
| `compiler.exe app.sk` | Compiles `app.sk` into `app.exe`. |
| `compiler.exe app.sk -r` | Compiles `app.sk` and immediately runs `app.exe`. |

> **Note:** Double-clicking any compiled `.exe` in File Explorer automatically waits for a keypress at the end of execution before closing the console window.

---

## SK IDE

Download **[`skide.exe`](./skide.exe)** to write, edit, compile, and run `.sk` programs in a single desktop window without using the terminal.

### Features

- **Syntax Highlighting & Line Gutter:** Color-coded keywords, strings, numbers, and comments with live line numbers and automatic indentation.
- **One-Click Compile & Run (`F5`):** Prompts for a `.sk` save location on new files, auto-saves edits on existing files, recompiles a fresh `.exe`, and opens the program window.
- **Live Compiler Log:** Displays `[skide.exe]` and `[EXECUTABLE]` build status alongside exact line numbers on syntax errors.
- **Standalone Compilation:** Uses `compiler.exe` when placed in the same folder, or compiles directly with its built-in SKLang compiler engine.

### Menu & Shortcuts

| Action | Menu | Shortcut |
| :--- | :--- | :--- |
| New `.sk` file | `File > New` | `Ctrl+N` |
| Open `.sk` file | `File > Open...` | `Ctrl+O` |
| Save | `File > Save` | `Ctrl+S` |
| Save As | `File > Save As...` | `Ctrl+Shift+S` |
| Compile & Run | `▶ Run (F5)` | `F5` |
| Exit IDE | `File > Exit` | `Alt+F4` |

---

## Language Syntax & Examples

### 1. Comments

Use `//` for single-line comments.

```text
// This is a comment and is ignored by the compiler
```

---

### 2. Window Header & Custom `.exe` Icon (`head` / `with`)

Set the console window title using `head`, and optionally attach a `.png`, `.jpg`, `.bmp`, or `.ico` file using `with` to embed a multi-resolution icon directly into the compiled `.exe`. Both single and double quotes are supported, as well as relative or full paths.

```text
// Title only (compiles without custom icon)
head 'My SK Application'

// Title + icon in the same directory
head 'Hello World' with 'favicon.png'

// Title + full path icon
head "System Monitor" with "D:/icons/favicon.png"
```

---

### 3. Output & Blank Lines (`say` / `line`)

`say` prints strings, numbers, expressions, and variables in either single (`'...'`) or double (`"..."`) quotes, joining adjacent items automatically. `line` inserts empty line gaps.

```text
say "Hello"
line
say 'World'

store "Sanchar" into user
store 2026 into year
say 'Welcome ' user ' - Year ' year '!'

// Insert 3 empty lines
line 3
say "Done."
```

**Output:**
```text
Hello

World
Welcome Sanchar - Year 2026!



Done.
```

---

### 4. Variables, User Input & Smart Mutation (`store`)

`store` handles direct assignment, interactive keyboard prompts, and in-place variable updates using `into` or `in`:

- **Double quotes (`"..."`)** store a string literal directly.
- **Single quotes (`'...'`)** print the text as a prompt, wait for user input, and store the entered value (automatically parsing numbers if numeric).
- **Prefix operators (`+`, `-`, `*`, `/`, `%`)** update an existing variable in place.

```text
// Store numbers, decimals, and strings
store 23 into roll
store 23.3 into mass
store "Sanchar Koirala" in full_name

// Interactive input (single quotes trigger prompt)
store 'Enter your name: ' into player
store 'Enter your score: ' into score

// Smart in-place arithmetic mutation
store 10 into count
store +5 into count      // count is now 15
store -3 into count      // count is now 12
store *2 into count      // count is now 24

// Smart string append vs overwrite
store "Sanchar" into name
store +" Koirala" into name
say 'Appended: ' name    // Output: Appended: Sanchar Koirala

store "Koirala" into name
say 'Replaced: ' name    // Output: Replaced: Koirala
```

---

### 5. Conditional Branching (`True` / `False`)

Write any condition directly followed by an indented block. Use `False <condition>` for `else if` branches and `False` alone for the final `else` branch.

```text
store 23 into age

age >= 18
          say 'You can vote.'
False age < 18
          say 'You cannot vote.'
False
          say 'Invalid!'
```

**Supported Operators:** `==`, `!=`, `<`, `<=`, `>`, `>=`, `and`, `or`, `not`

---

### 6. Loops (`repeat`)

SKLang supports both fixed-count loops and condition-driven loops:

- **`repeat N`**: Repeats the indented block `N` times.
- **`repeat a:var (condition) step`**: Repeats while `condition` is true (`a` denotes an unknown iteration count, `var` is the tracking variable, and `step` runs at the end of each cycle).

```text
// Fixed-count loop
store 1 into count
repeat 3
          say 'Tick #' count
          store +1 into count

line

// Condition-driven smart loop
store 1 into i
repeat a:i (i <= 5) store +1 into i
          say 'Loop index: ' i
```

---

### 7. Functions (`make` / `back` / `end`)

Define reusable functions with `make`, return a value with `back`, and close the block with `end`.

```text
make greet(user, score)
          say 'Welcome ' user '!'
          score >= 50
                    say 'Status: Passed (' score ' pts)'
          False
                    say 'Status: Failed (' score ' pts)'
          back mul(score, 2)
end

store 'Enter your name: ' into player
store 'Enter your score: ' into pts

store greet(player, pts) into bonus
say 'Double score bonus: ' bonus
```

---

### 8. Text-to-Speech (`speak`)

Convert any string, number, or combined expression into spoken audio using Windows native speech synthesis.

```text
store 23 into age
store "Sanchar" into name

speak age
speak name
speak name ' is ' age ' years old.'
speak 67
speak 'Six seven'
```

---

### 9. Windows Shell Commands & Output Capture (`run`)

Execute system commands or launch Windows programs using `run`. Combine `store` with `run` to capture command output into a variable.

```text
// Capture command output into a variable
store run 'echo System Ready' into status
say 'Result: ' status

// Capture using a variable
store "ver" into info_cmd
store run info_cmd into win_ver
say win_ver

// Run an interactive prompt command (e.g., "notepad" or "start notepad")
store 'What do you want to run? ' into task
run task
```

---

## Built-in Helper Functions

| Function | Example | Description |
| :--- | :--- | :--- |
| `add(a, b)` | `add(4, 2)` | Returns `a + b` |
| `sub(a, b)` | `sub(9, 4)` | Returns `a - b` |
| `mul(a, b)` | `mul(5, 3)` | Returns `a * b` |
| `div(a, b)` | `div(10, 2)` | Returns `a / b` |
| `mod(a, b)` | `mod(10, 3)` | Returns remainder `a % b` |
| `pow(a, b)` | `pow(2, 8)` | Returns `a` raised to power `b` |
| `sqrt(x)` | `sqrt(25)` | Returns square root of `x` |
| `abs(x)` | `abs(-12)` | Returns absolute value of `x` |
| `round(x)` | `round(3.7)` | Rounds `x` to nearest integer |
| `min(a, b)` | `min(4, 9)` | Returns smaller value |
| `max(a, b)` | `max(4, 9)` | Returns larger value |
| `len(s)` | `len("SKLang")` | Returns character length of string `s` |
| `upper(s)` | `upper("hello")` | Converts string `s` to uppercase |
| `lower(s)` | `lower("HELLO")` | Converts string `s` to lowercase |
| `str(x)` | `str(100)` | Converts value `x` to string |
| `num(x)` | `num("42")` | Converts string `x` to number |

---

## Complete Example (`hello.sk`)

```text
// My first compiled SKLang program
head 'Hello World' with 'favicon.png'

make greet(user, score)
          say 'Welcome ' user '!'
          score >= 50
                    say 'Status: Passed (' score ' pts)'
          False
                    say 'Status: Failed (' score ' pts)'
          back mul(score, 2)
end

store 'Enter your name: ' into player
store 'Enter your score: ' into pts

line
store greet(player, pts) into bonus
say 'Double score bonus: ' bonus
speak 'Hello ' player ', your bonus is ' bonus
line

store 1 into count
repeat 3
          say 'Tick #' count
          store +1 into count

line
store 1 into i
repeat a:i (i <= 5) store +1 into i
          say 'This is loop: ' i

line
store "Sanchar" into name
store +" Koirala" into name
say 'Final output is ' name
```

---

<div align="center">
  <sub>© 2026 Sanchar Koirala (<a href="https://github.com/sanchar303">@sanchar303</a>) | All rights reserved</sub>
</div>
