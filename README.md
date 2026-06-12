# Competitive Programming VS Code Setup Guide

This folder saves the VS Code configuration I use for competitive programming, plus notes for CPH.

## 1. Folder structure

Keep these files inside the repo:

```txt
repo/
  .vscode/
    settings.json
    tasks.json
    launch.json
  README.md
```

`.vscode/settings.json` controls editor behavior.
`.vscode/tasks.json` builds the current C++ file.
`.vscode/launch.json` runs/debugs the compiled `.exe`.

---

## 2. Main editor settings

### Cleaner build output

The `presentation` settings in `tasks.json` make the build terminal behave nicely for practice: it opens automatically, focuses on the result, reuses the same panel, clears old output, and hides the long compile command. This keeps each run clean so you can focus on compiler errors or test output instead of terminal clutter.

### Indentation

```json
"editor.tabSize": 4,
"editor.insertSpaces": true,
"editor.detectIndentation": false
```

This makes Tab equal 4 spaces in this workspace.

### Autocomplete off

```json
"editor.quickSuggestions": {
  "other": "off",
  "comments": "off",
  "strings": "off"
},
"editor.suggestOnTriggerCharacters": false,
"editor.acceptSuggestionOnEnter": "off",
"C_Cpp.autocomplete": "disabled"
```

This stops annoying autocomplete while practicing.

### Quotes and brackets

```json
"editor.autoClosingQuotes": "never",
"editor.autoClosingBrackets": "always"
```

Recommended for CP:

- Brackets auto-close because they are useful.
- Quotes do not auto-close because `''`, `""`, and `'\n'` editing can get annoying.

### TabOut extension

Install extension: **TabOut**

Use it to press Tab and jump outside brackets/quotes.

Example:

```cpp
cout << "hello|";
```

After pressing Tab:

```cpp
cout << "hello"|;
```

---

## 3. Build current C++ file

Ctrl + Shift + B

---

## 4. Debug current C++ file

F5

---

## 5. CPH usage guide

CPH = Competitive Programming Helper extension.

Use it to test sample cases quickly inside VS Code.

Install:

* VS Code extension: **Competitive Programming Helper (CPH)**
* Browser extension: **Competitive Companion**

### Basic workflow

1. Open the problem in the browser.
2. Use the **Competitive Companion** browser extension, or copy the sample input/output manually.
3. Open VS Code.
4. Choose the language you want to solve with.
5. Test cases are added automatically.
6. A file is created automatically with the problem title.
7. Write your solution and run the test cases from CPH.

## 6. My standard CP template

```cpp
#include <bits/stdc++.h>
using namespace std;

#define ll long long
#define all(v) (v).begin(), (v).end()
#define sz(v) ((int)(v).size())

void solve() {
    // code here
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t = 1;
    // cin >> t;

    while (t--) {
        solve();
    }

    return 0;
}
```

Use `cin >> t;` only when the problem has multiple test cases.

---


