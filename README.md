# 🌍 NeoScript Visual Basic Edition

**NeoScript Visual Basic Edition** is a branch of [NeoScript Stable Release v1.0](https://github.com/Ken15-vn/NeoScript-Stable-Release-v1.0) rewritten in **Visual Basic (.NET)**.

---

## 📜 Current Commands:
* `write "message"`: Output text or variable values to the console.
* `input "variable"`: Prompt user for numeric input.
* `input_str "variable"`: Prompt user for string/text input.
* `set "name" value`: Initialize a numeric or string variable.
* `add "name" value/variable`: Add a value or another variable to a variable.
* `sub "name" value/variable`: Subtract a value or another variable from a variable.
* `wait X`: Pause program execution for X seconds.
* `clear`: Clear the entire console window for a fresh workspace.
* `color "name"`: Change the text color (e.g., color "cyan", "green", "red").
* `note "message"`: Add non-executable notes/comments to your script.

---

## 🛠️ System Requirements:
* Windows 10/11 (64-bit).
* [.NET 10.0 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) (Required to run the compiled executable).
* Internet connection (Only for initial setup and downloading tools).

---

## 💡 Recommendation:
For the best development experience, we recommend using the following tools:
* [Visual Studio Code](https://code.visualstudio.com/) (Lightweight & Powerful)
* [Visual Studio 2026 Community](https://visualstudio.microsoft.com/vs/community/) (Full IDE features - Used for this version)

---

## 🚀 How to Use (4 Steps):
1. **Download**: Download the latest release package from this repository and extract it.
2. **Environment**: Ensure you have the [.NET 10.0 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) installed.
3. **Code**: Open `ide.ns` with any text editor (Notepad, VS Code, etc.) and write your NeoScript commands.
4. **Run**: Double-click `run.bat` (which calls the compiled Visual Basic executable) to see your code in action.

---

## 📜 File Structure:
* **Neoscript Visual Basic Edition.exe**: The compiled interpreter (Written in VB.NET).
* **Neoscript Visual Basic Edition.dll**: The logic library required for execution.
* **Neoscript Visual Basic Edition.runtimeconfig.json**: Configuration file required for the runtime.
* **ide.ns**: Your script file where you write your NeoScript code.
* **run.bat**: The quick-launch file for easy execution.
* **Program.vb**: The Visual Basic source code for transparency and open-source contribution.

*Note, we made a mistake in naming the project file: Neoscript we recorded as neoscirpt*

---

**Open Source Project**
