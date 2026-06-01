# 💻 Bash Scripting: References & Modern Crash Course

Navigating Bash can sometimes feel like trying to decipher ancient runes, but having the right references and a solid grasp of modern best practices makes a world of difference.

This repository serves as a dual-purpose help guide:

* **Curated Reference List:** The most reliable, up-to-date resources and tooling for Bash scripting.
* **Modern Crash Course:** A heavily commented, single-file guide emphasizing **Bash 4.0+** features, defensive programming, and modern syntax choices to help you avoid the most common pitfalls that plague beginners.

---

## Part 1: Essential References & Tooling

Whether you need a quick syntax reminder, a deep dive into best practices, or a tool to catch bugs, here are the most reliable resources for Bash scripting:

### 1. Comprehensive Guides & Best Practices

* **[Greg's Wiki (BashGuide)](http://mywiki.wooledge.org/BashGuide):** Widely considered the gold standard for writing safe and robust Bash scripts. It focuses heavily on best practices and explicitly outlines common pitfalls (like exactly why and when you need to quote your variables).
* **[Advanced Bash-Scripting Guide (TLDP)](https://tldp.org/LDP/abs/html/):** A massive, book-length tutorial and reference. While it has been around for a while, it remains an incredibly thorough deep dive into shell scripting techniques, packed with heavily commented examples.

### 2. The Official Source

* **[GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html):** This is the definitive, absolute source of truth directly from the maintainers. It can be dense and academic, but if you need to know exactly how a built-in command or parameter expansion works under the hood, this is the place to check.

### 3. Quick Cheatsheets

* **[Devhints Bash Cheatsheet](https://devhints.io/bash):** If you already know what you want to achieve but just forgot the exact syntax for an array operation, a loop, or string manipulation, this page is visually clean, highly scannable, and gets straight to the point.
* **[Learn X in Y Minutes (Bash)](https://learnxinyminutes.com/docs/bash/):** A whirlwind tour of Bash syntax presented entirely as a single script. Perfect if you already know how to program in other languages and just want to map your existing knowledge to Bash syntax.

### 4. Essential Tooling

* **[ShellCheck](https://www.shellcheck.net/):** Arguably the most important site for any Bash developer. You can paste your script into the browser (or run it locally via CLI/IDE plugins), and it will automatically analyze your code for syntax errors, bugs, and bad practices, providing links to a wiki that explains exactly *why* something is wrong and how to fix it.

### 5. YouTube Visual Guide

* **[You Suck at Programming](https://www.youtube.com/watch?v=Sx9zG7wa4FA):**
A comprehensive, no-nonsense deep dive into writing robust scripts. This video highlights common pitfalls, essential best practices, and practical techniques to immediately level up your command-line workflow.

---

## Part 2: Modern Bash Crash Course

This section emphasizes **Bash 4.0+** features, defensive programming (like strict modes), and modern syntax choices (`[[` over `[`, `$()` over backticks) while explaining *why* these choices are made.

### 1. Shebang & Strict Mode

Modern Bash scripts should almost always start with these flags to prevent catastrophic failures. (Often called the "Unofficial Bash Strict Mode").

```bash
#!/usr/bin/env bash
# Using `/usr/bin/env bash` is more portable than `/bin/bash`. It tells the OS
# to find the first executable named 'bash' in the user's $PATH.

# -e: Exits immediately if a command exits with a non-zero (failure) status.
# -u: Treats unset variables as an error and exits. Catches typos!
# -o pipefail: Pipeline returns the exit status of the LAST command to fail.
set -euo pipefail

# IFS (Internal Field Separator) controls how Bash splits words. 
# Setting it to newline and tab prevents unexpected splits on spaces in filenames.
IFS=$'\n\t'

```

### 2. Variables & Quoting

Always double-quote variables to prevent Word Splitting and Globbing.

```bash
# Variable assignment: NO spaces around the equals sign!
NAME="Ada"
AGE=35

# Always double-quote variables when using them!
echo "Hello, my name is $NAME."

# Single quotes prevent variable expansion (literal strings).
echo 'My name is $NAME.' # Prints: My name is $NAME.

# Default values (Parameter Expansion)
# If GREETING is unset or empty, use "Hello" instead.
echo "${GREETING:-Hello}, $NAME!"

```

### 3. Command Substitution

Use `$()` to run a command and capture its output into a variable. It is visually clearer than backticks (` `) and can be easily nested.

```bash
CURRENT_DIR=$(pwd)
echo "We are in: $CURRENT_DIR"

```

### 4. Conditional Logic (if / else)

Use `[[ ]]` instead of `[ ]`. It is a safer Bash keyword that supports pattern matching, native logic operators (`&&`, `||`), and doesn't perform word splitting inside.

```bash
if [[ "$NAME" == "Ada" ]]; then
    echo "Access granted."
elif [[ "$NAME" == "Grace" || "$AGE" -gt 40 ]]; then
    echo "Alternative access granted."
else
    echo "Access denied."
fi

# Checking file attributes
# -f (is regular file), -d (is directory), -z (string is empty), -n (not empty)
if [[ ! -f "config.json" ]]; then
    echo "Warning: config.json is missing."
fi

```

### 5. Arrays

Bash supports both indexed (lists) and associative (dictionaries) arrays.

```bash
# --- Indexed Arrays ---
FRUITS=("Apple" "Banana" "Cherry")
FRUITS+=("Date") # Add an element

echo "First fruit: ${FRUITS[0]}"
echo "All fruits: ${FRUITS[@]}"
echo "Number of fruits: ${#FRUITS[@]}"

# --- Associative Arrays (Requires Bash 4.0+) ---
declare -A CAPITALS
CAPITALS["UK"]="London"
CAPITALS["Japan"]="Tokyo"

echo "The capital of Japan is ${CAPITALS["Japan"]}"

```

### 6. Loops

Iterating over arrays and reading files safely.

```bash
# For loop (iterating over an array)
# Using "@" ensures each element is treated as a separate word.
for fruit in "${FRUITS[@]}"; do
    echo "I like $fruit"
done

# Standard C-style for loop (good for counters)
for (( i=1; i<=3; i++ )); do
    echo "Count: $i"
done

# While loop (Reading a file line by line safely)
# -r prevents backslashes from being interpreted as escape characters.
while IFS= read -r line; do
    echo "Read: $line"
done < "temp.txt"

```

### 7. Functions

Always use `local` variables inside functions to avoid overriding global scope.

```bash
function greet_user() {
    local user_name="$1"              # First argument
    local greeting_type="${2:-Hello}" # Second argument, default to "Hello"
    
    echo "$greeting_type, $user_name!"
}

greet_user "Alan" "Welcome"

```

### 8. Redirection & Process Substitution

```bash
# Redirect stdout to a file (overwrite)
echo "Standard output" > output.log

# Redirect stderr to a file
ls /nonexistent-folder 2> error.log

# Redirect stderr to stdout (so both go to the same place)
ls /nonexistent-folder > combined.log 2>&1

# Process Substitution: <(command)
# Treats output of a command as a temporary file. Useful for 'diff'.
# diff <(ls dirA) <(ls dirB)

```

### 9. Traps (Cleanup on Exit)

Ensures temporary files or processes are cleaned up even if the script crashes or is aborted.

```bash
function cleanup() {
    echo "Cleaning up temporary files..."
    rm -f temp.txt
}

# Execute the cleanup function when the script exits (EXIT signal)
trap cleanup EXIT

```

### 10. Math & Arithmetic

Use `$(( ))` for integer math. It's faster and safer than piping to the old `expr` command. Note that Bash does not natively support floating-point (decimal) numbers.

```bash
TOTAL=$(( 5 + 3 * 2 ))
echo "Total is: $TOTAL" # Prints 11 (follows order of operations)

# Note: Bash only does integers. If you need decimals, use a tool like 'bc' or 'awk'.

```

### 11. Case Statements

Cleaner than multiple `if/elif` statements and natively supports pattern matching.

```bash
COMMAND="start"

case "$COMMAND" in
    start|up)
        echo "Starting..."
        ;; # The double semicolon ends the block for this match
    stop|down)
        echo "Stopping..."
        ;;
    *) # The asterisk acts as a default catch-all
        echo "Usage: $0 {start|stop}"
        ;;
esac

```

### 12. Script Arguments & Special Variables

Handle arguments passed directly to your script.

```bash
echo "The name of this script is: $0"
echo "You passed $# arguments to this script."

# $@ represents ALL arguments passed to the script.
# Always quote it as "$@" to prevent word-splitting if arguments contain spaces.
for arg in "$@"; do
    echo "Argument: $arg"
done

```

### 13. String Manipulation (Parameter Expansion)

Modify strings natively without needing to call external tools like `sed`, which keeps your scripts fast.

```bash
FILENAME="report_2026.txt"

# Substring Replacement: ${variable/search/replace}
# Use double slashes (//) to replace ALL matches.
echo "Replaced: ${FILENAME/report/summary}"

# Strip from end (Remove suffix): ${variable%pattern}
# Useful for changing file extensions.
echo "Without extension: ${FILENAME%.txt}"

# Strip from beginning (Remove prefix): ${variable#pattern}
echo "Without prefix: ${FILENAME#report_}"

```

---

## Part 3: Beyond the Basics

**Once you are comfortable with the crash course above,** you will inevitably run into scenarios that require a bit more power. Here is a quick overview of advanced features and tools to explore next:

### 1. External CLI Tools

Bash is the ultimate glue, but for heavy text processing, it relies on external tools that are practically languages unto themselves:

* **`grep`**: The standard for searching plain-text data for lines that match a regular expression.
* **`awk`**: Incredible for processing column-based data and generating reports.
* **`sed`**: A stream editor used to perform basic text transformations on an input stream (complex text replacement).

### 2. Interactive Prompts

While modern best practice often prefers passing arguments upfront (to allow scripts to run automatically in pipelines), sometimes you need to ask a user for input mid-script.

```bash
# (Note: The double comma syntax requires Bash 4.0+)
# Use 'read -p' to prompt the user and store their answer in a variable.
read -p "Do you want to continue? [Y/n] " response

# Parameter expansion (${response,,}) converts the input to lowercase for easier matching.
# -z checks if they just pressed Enter (empty string), defaulting to "Yes".
if [[ "${response,,}" == "y" || -z "$response" ]]; then
    echo "Continuing..."
else
    echo "Aborting."
    exit 1
fi

```

### 3. Deep Debugging

The strict mode (`set -euo pipefail`) prevents many silent failures, but logic errors still happen. When you need to see exactly what Bash is doing under the hood, use the `-x` flag.

```bash
# 'set -x' prints every command and its expanded arguments to the terminal 
# immediately before running it. It is a lifesaver for debugging complex variables.

set -x  # Turn on debugging

NAME="Ada"
echo "Debugging this exact step for $NAME..."

set +x  # Turn off debugging so the rest of the script runs quietly

```

### 4. Multi-line Text (Here Documents)

Instead of writing a dozen `echo` statements to generate a configuration file or print a long help menu, use a "Here Document" (`<<EOF`). It allows you to write clean, multi-line text blocks natively while still expanding variables.

```bash
# Create a multi-line configuration file in one single step
cat <<EOF > config.yml
server:
  host: "localhost"
  port: 8080
user: "$NAME" # Variables are still expanded inside the block!
EOF

```

> [!NOTE]
> If you want to prevent variables from expanding, wrap the opening EOF in quotes like `<<"EOF"`.

### 5. Running Tasks in Parallel (Concurrency)

Bash scripts execute line-by-line by default. If you need to download five files or compress multiple directories, doing it one by one is painfully slow. You can send tasks to the background using `&` and then wait for them all to finish using the `wait` command.

```bash
echo "Starting heavy background tasks..."

# The '&' immediately sends the command to the background and moves to the next line
sleep 3 &  
sleep 2 &
sleep 4 &

# The script will pause here until ALL background jobs have finished
wait 

echo "All background tasks completed at the same time!"

```

---

## Part 4: Terminal Status Banner Overview Project

### 1. Banner Source Code

This script creates a dynamic, colorful top-bar banner for the terminal. It functions as a lightweight status line that runs immediately when a terminal session starts, displaying system information and a custom title without interfering with the user's standard command prompt.

**Visual Layout:**

* `Left (Orange):` Displays the operating system label (Ubuntu LTS Pro).

* `Center (Red/Blue):` Displays a custom decorative title (Master ~ Terminal).

* `Right (Blue):` Displays the current system kernel and architecture (uname -sr).

```bash
#!/usr/bin/env bash

# 1. COLORS
ORANGE='\033[1;38;5;214m'
BLUE='\033[1;34m'
RED='\033[1;31m'
RESET='\033[0m'

# 2. GATHER INFO
SYS_INFO=$(uname -sr)

# Calculate Terminal Width:
# 'tput cols' queries the terminal to find out exactly how many character 
# columns wide the window is right now. We need this for our layout math.
COLUMNS=$(tput cols)

# 3. DISPLAY - INITIALIZING THE CANVAS
# 'tput sc' (Save Cursor): Memorizes exactly where the user's cursor is right now 
# before we start drawing. This ensures we don't break their active command prompt.
tput sc

# 'tput cup 0 0' (Cursor Position): Teleports the cursor to Row 0 (absolute top 
# of the screen), Column 0 (absolute far left).
tput cup 0 0

# 'tput el' (Erase Line): Clears any existing text on this top line so our 
# banner has a completely clean slate to draw on.
tput el
 
# Print "Ubuntu LTS Pro" in Orange. 
# Because we are already at 0,0, this naturally draws on the far left.
echo -ne "${ORANGE}Ubuntu LTS Pro${RESET}"

# 4. CENTERING THE TITLE
TITLE="Master ~ Terminal"
title_len=${#TITLE}

# Centering Math: 
# Take the total screen width (COLUMNS) and cut it in half to find the center.
# Then, step back to the left by exactly half the length of the title text.
mid_pos=$(( (COLUMNS / 2) - (title_len / 2) ))

# Teleport cursor to Row 0, at the exact middle column we just calculated.
tput cup 0 $mid_pos
echo -ne "${RED}Master ${BLUE}~${RED} Terminal${RESET}"

# 5. RIGHT-ALIGNING SYSTEM INFO
info_len=${#SYS_INFO}

# Right-Alignment Math: 
# Take the total screen width (COLUMNS) and subtract the exact length of the 
# system info text so it ends perfectly flush against the right wall.
right_pos=$((COLUMNS - info_len))

# Teleport cursor to Row 0, at the far-right column we just calculated.
tput cup 0 $right_pos
echo -ne "${BLUE}${SYS_INFO}${RESET}"
 
# 6. CLEANUP
# 'tput rc' (Restore Cursor): Teleports the cursor back down to the exact spot 
# we saved earlier with 'tput sc', returning control to the user.
tput rc

# Print a blank line to ensure the active prompt renders cleanly.
echo ""
```

---

## Part 5: How to Run This Automatically on Startup (Ubuntu/Bash)

Want to see this banner every time you open a new terminal window? You can easily set this up by calling your script from your `~/.bashrc` file, which runs automatically whenever you start an interactive bash session.

### 1. Save the script

Save the code above to a hidden file in your home directory. For example, let's name it `.term_banner.sh`:

```bash
nano ~/.term_banner.sh

```

*(Paste the code in, then press `Ctrl+O` to save, `Enter` to confirm, and `Ctrl+X` to exit.)*

### 2. Make the script executable

Before your system can run the script, you need to grant it execution permissions:

```bash
chmod +x ~/.term_banner.sh

```

### 3. Add it to your `.bashrc`

Now, tell your terminal to run this script every time it starts. Open your `.bashrc` file:

```bash
nano ~/.bashrc

```

Scroll to the very bottom of the file and add this single line:

```bash
~/.term_banner.sh

```

*(Save and exit using `Ctrl+O`, `Enter`, `Ctrl+X`.)*

### 4. Apply the changes

To see it in action without closing your current window, reload your `.bashrc` file:

```bash
source ~/.bashrc

```

**Boom!** From now on, every new terminal window or tab you open will be greeted with your custom status banner.

---

## ⚠️ Disclaimer

> [!CAUTION]
> This information is provided "As-is" without warranty. I am not responsible for any issues, Data loss, (code-related or otherwise) that may or may not occur. **Use at your own risk**.
