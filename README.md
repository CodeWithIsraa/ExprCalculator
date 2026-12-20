<div align="center">

# 🧮 Expression Calculator

**Type an expression in Infix, Postfix or Prefix — get all three notations, the answer, and a live drawing of the expression tree.**

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-5%20%7C%206-41CD52?logo=qt&logoColor=white)
![CMake](https://img.shields.io/badge/build-CMake%20%7C%20qmake-064F8C?logo=cmake&logoColor=white)
![Theme](https://img.shields.io/badge/theme-dark-111318)

<!-- Add a screenshot of the app here:
<img src="docs/screenshot.png" alt="Expression Calculator screenshot" width="850">
-->

</div>

---

## ✨ Features

- **Three input modes** — write the expression as **Infix**, **Postfix** or **Prefix**.
- **Instant conversion** — the app shows the same expression in all three notations at once.
- **Expression tree** — the binary tree is drawn automatically, with colour-coded nodes:
  numbers, `+ -`, `* /` and `^` each get their own colour, and the tree scales to fit the window.
- **Friendly error messages** — division by zero, mismatched parentheses, missing operands, unknown characters and more are caught and explained.
- **Clickable history** — click an old calculation to run it again.
- **Binary history file** — history is saved in a binary file while the app is open and **wiped when the app closes** (see [History](#-history-file)).
- **On-screen keypad** + keyboard input (press `Enter` to calculate).
- **Modern dark UI** built with Qt Widgets.

## 🚀 Quick examples

| Mode | You type | Result |
|---|---|---|
| Infix | `3 + 56 * (2 - 1)` | **59** |
| Infix | `2 ^ 3 ^ 2` | **512** (`^` is right-associative) |
| Infix | `(7 - 3) * -2.5` | **-10** (unary minus supported) |
| Postfix | `3 4 2 1 - * +` | **7** |
| Prefix | `+ 3 * 4 - 2 1` | **7** |

For `3 4 2 1 - * +` the app shows:

```
Infix    3 + (4 * (2 - 1))
Postfix  3 4 2 1 - * +
Prefix   + 3 * 4 - 2 1
Result   7
```

### Input rules

- Operators: `+  -  *  /  ^`  and parentheses `( )` (**Infix only**).
- Numbers may be decimals and may be negative (`-2.5`).
- Each number can have **at most 2 digits before the decimal point** (`56` ✅, `100` ❌).
- In **Postfix** and **Prefix** mode, separate every token with a **space**.

## 🧠 How it works

```mermaid
flowchart LR
    A[User input] --> B{Mode}
    B -->|Infix| C["Shunting-yard<br/>(stack)"]
    B -->|Prefix| D["Right-to-left scan<br/>(stack)"]
    B -->|Postfix| E[Tokens as they are]
    C --> F[Postfix tokens]
    D --> F
    E --> F
    F --> G["Build expression tree<br/>(stack of nodes)"]
    G --> H["Traversals:<br/>preorder → prefix<br/>postorder → postfix<br/>toInfix → infix"]
    F --> I["Evaluate postfix<br/>(stack)"]
    H --> J[Show results + draw tree]
    I --> J
```

Everything is converted to postfix first, because postfix is the easiest form to build a tree from and to evaluate.

| Step | Technique |
|---|---|
| Infix → Postfix | **Shunting-yard algorithm** with operator precedence (`^` > `* /` > `+ -`) and associativity |
| Prefix → Postfix | Scan **right to left**, keeping a stack of postfix sub-expressions |
| Build the tree | Postfix tokens + a stack of node pointers (`LLStack<TreeNode*>`) |
| Prefix / Postfix output | **Preorder** / **Postorder** traversal of the tree |
| Infix output | Recursive traversal with parentheses |
| Evaluate | Postfix evaluation with a stack |
| Draw the tree | **In-order** traversal gives every node its own x-position, so nodes never overlap |

For `3 + 56 * (2 - 1)` the tree is:

```mermaid
graph TD
    P["+"] --> N3["3"]
    P --> M["*"]
    M --> N56["56"]
    M --> S["-"]
    S --> N2["2"]
    S --> N1["1"]
```

### Data structures (written from scratch)

- **`LLStack<T>`** — a class template: a stack implemented as a **linked list** (`push`, `pop`, `top`, `size`, `empty`, `clear`, `display`).
- **`ExprTree`** — a **binary expression tree** with deep copy (copy constructor and `operator=`), destructor, traversals, `height()` and `evaluate()`.

## 💾 History file

While the app is running, every successful calculation is appended to a **binary file**:

| File | Purpose |
|---|---|
| `history.bin` | The real history (binary). Loaded when the app starts. |
| `history.txt` | A readable copy, so you can open it in Notepad and check the history. |

**When the app closes, both files are deleted and the history list is cleared.**
If the app crashes, the files stay on disk and the history is restored the next time it opens.

The files are saved inside the project folder (the build passes its path as `HISTORY_DIR`; if that is missing, the per-user app-data folder is used instead).

<details>
<summary><b>Binary format (click to expand)</b></summary>

All numbers are little-endian.

```
header : 4 bytes magic "EXHF" | uint8 version (1)
record : uint8 mode (0 Infix, 1 Postfix, 2 Prefix)
         uint32 textLen   | text bytes
         uint32 resultLen | result bytes
         ... records repeat until the end of the file
```

A wrong magic/version is ignored, and a damaged or half-written last record is skipped safely.
To inspect the file on Windows: `Format-Hex history.bin`

</details>

## 🛠️ Build & run

**Requirements:** a C++17 compiler and **Qt 5 or Qt 6** (Widgets module).

### Option 1 — Qt Creator (easiest)
1. Open `CMakeLists.txt` (or `ExprCalculator.pro`) in Qt Creator.
2. Pick a kit and press **Run** ▶.

### Option 2 — CMake
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>/ExprCalculator
cmake -S . -B build
cmake --build build
./build/ExprCalculator        # on Windows: build\ExprCalculator.exe
```

### Option 3 — qmake
```bash
cd ExprCalculator
qmake ExprCalculator.pro
make            # or mingw32-make / nmake on Windows
```

## 📁 Project structure

```
ExprCalculator/
├── main.cpp               # app entry point
├── MainWindow.h/.cpp      # Qt GUI: keypad, modes, history list, tree drawing
├── Calculator.h/.cpp      # tokenizers, conversions, evaluation (no Qt dependency)
├── ExprTree.h/.cpp        # binary expression tree
├── LLStack.h              # linked-list stack (class template)
├── HistoryFile.h/.cpp     # binary history file handler (no Qt dependency)
├── resources.qrc          # embeds the font and images
├── fonts/                 # PressStart2P font
├── images/                # arrow icon
├── CMakeLists.txt
└── ExprCalculator.pro
```

## 🧪 Error handling

| Input | Message |
|---|---|
| `10 / 0` | `Division by zero` |
| `100 + 1` | `Number '100' is too big (max 2 digits, e.g. 56)` |
| `(1 + 2` | `Mismatched parentheses` |
| `3 +` | `Expression is empty or incomplete` |
| `3 $ 4` | `Invalid character '$'` |

## 🗺️ Ideas for the future

- [ ] More operators (`%`, functions like `sqrt`)
- [ ] Export the expression tree as an image
- [ ] Light theme toggle
- [ ] Unit tests for `Calculator` and `HistoryFile`

## 📄 License

Add a license of your choice (for example MIT) in a `LICENSE` file.

---

<div align="center">
Made with ❤️ and C++ · Data Structures project
</div>
