# Bash Productivity Tips & Shortcuts

## Introduction

This guide complements the [Bash Commands Handbook](bash_commands_handbook.md) by focusing on **workflow efficiency** and **productivity techniques** for daily bash usage. While the handbook teaches you *what commands exist*, this guide teaches you *how to use bash faster and smarter*.

<div align="center">
    <em>-- Salhi Aymane - 2026 --</em>
</div>

---

## Essential Keyboard Shortcuts

### Cursor Movement

**Basic Navigation:**
- `Ctrl + A` - Jump to beginning of line
- `Ctrl + E` - Jump to end of line
- `Alt + B` - Move back one word
- `Alt + F` - Move forward one word
- `Ctrl + XX` - Toggle between current position and beginning of line

---

### Line Editing 

**Cutting and Pasting:**
- `Ctrl + U` - Cut from cursor to beginning of line
- `Ctrl + K` - Cut from cursor to end of line
- `Ctrl + W` - Cut the word before cursor
- `Alt + D` - Cut the word after cursor
- `Ctrl + Y` - Paste (yank) what was cut
- `Ctrl + _` - Undo last edit

**Character/Word Manipulation:**
- `Ctrl + T` - Swap the last two characters before cursor
- `Alt + T` - Swap the last two words before cursor
- `Alt + U` - Uppercase word from cursor to end
- `Alt + L` - Lowercase word from cursor to end
- `Alt + C` - Capitalize character at cursor and move to end of word

**Deletion:**
- `Ctrl + D` - Delete character under cursor (or exit if line is empty)
- `Ctrl + H` - Delete character before cursor (backspace)
- `Alt + Backspace` - Delete word before cursor

**Real-world example:**
```bash
# You typed this long command:
sudo apt install package-name-with-typo additional-package

# Instead of using arrow keys to navigate, you can:
# 1. Ctrl + A to jump to start
# 2. Navigate to the typo
# 3. Fix it quickly
# 4. Ctrl + E to jump back to end
```

---

### Process Control

- `Ctrl + C` - Kill/interrupt current process
- `Ctrl + Z` - Suspend current process (resume with `fg` or `bg`)
- `Ctrl + D` - Exit current shell or signal EOF
- `Ctrl + L` - Clear screen (same as `clear` command)
- `Ctrl + S` - Freeze terminal output (stop scrolling)
- `Ctrl + Q` - Resume terminal output (after Ctrl+S)

**Common use case:**
```bash
# You accidentally started a long-running process
./very-long-script.sh

# Press Ctrl + Z to suspend it
# [1]+  Stopped    ./very-long-script.sh

# Now you can:
bg          # Continue in background
fg          # Bring back to foreground
kill %1     # Kill the job
```

---

## Command History

### History Navigation

**Basic Movement:**
- `↑` / `↓` - Navigate through command history
- `Ctrl + R` - **Reverse search**
- `Ctrl + G` - Escape from reverse search
- `Ctrl + O` - Execute command and bring up next one from history

### Reverse Search (Ctrl + R)

This is one of the most powerful bash features. Press `Ctrl + R` and start typing to search through your history:

```bash
# Press Ctrl + R, then type "docker"
(reverse-i-search)`docker': docker-compose up -d

# Press Ctrl + R again to see previous docker commands
# Press Enter to execute
# Press Ctrl + G to cancel
```

---

### History Expansion

**Quick Recall:**
- `!!` - Repeat last command (`sudo !!` is a common use case)
- `!*` - All arguments of previous command
- `!n` - Execute command number n from history
- `!string` - Execute most recent command starting with "string"

**Practical examples:**
```bash
# Forgot sudo?
apt install package
sudo !!    # Runs: sudo apt install package
```

---

## Tab Completion

### Basic Completion

- `Tab` - Auto-complete commands, files, directories
- `Tab Tab` - Show all possible completions

**Examples:**
```bash
# Type just enough letters, then Tab
cd Doc<Tab>           # Expands to: cd Documents/
sudo apt ins<Tab>     # Expands to: sudo apt install

# If multiple options, Tab twice to see them all
cd Do<Tab><Tab>
Documents/ Downloads/
```

---

### Advanced Completion Tricks

**Command-specific completion:**
```bash
git <Tab>              # Shows git subcommands
git check<Tab>         # Completes to: git checkout
git checkout ma<Tab>   # Shows branches starting with 'ma'

ssh user@<Tab>         # Shows known hosts
sudo <Tab>             # Shows available commands

ls --<Tab>             # Shows all available flags for ls
```

**Path completion with wildcards:**
```bash
cd /u<Tab>/lo<Tab>/b<Tab>    # Expands: /usr/local/bin/
cat /var/log/syslog<Tab>      # Completes log file paths
```

**Pro tip:** Install `bash-completion` package for even better completions:
```bash
sudo apt install bash-completion
```

---

## Wildcards & Pattern Matching

### Basic Wildcards

- `*` - Matches any number of any characters
- `?` - Matches exactly one character
- `[abc]` - Matches any character in brackets
- `[!abc]` - Matches any character NOT in brackets
- `[a-z]` - Matches any character in range

**Examples:**
```bash
# All text files
ls *.txt

# All files starting with 'test'
ls test*

# Files with single character difference
ls file?.txt         # Matches: file1.txt, fileA.txt, etc.

# Files starting with uppercase letter
ls [A-Z]*

# All Python files in subdirectories
ls */*.py

# Remove all temporary and log files
rm *.{tmp,log}
```

---

### Brace Expansion

Create multiple items with patterns:

```bash
# Create multiple directories
mkdir -p project/{src,bin,docs,tests}
# Creates: project/src, project/bin, project/docs, project/tests

# Create numbered files
touch file{1..10}.txt
# Creates: file1.txt, file2.txt, ... file10.txt

# Create date-based directories
mkdir 2026-{01..12}
# Creates: 2026-01, 2026-02, ... 2026-12

# Quick backup
cp config.json{,.backup}
# Copies config.json to config.json.backup

# Multiple extensions
ls *.{jpg,jpeg,png,gif}

# Nested expansion
mkdir -p {2025,2026}/{01..12}/{reports,data}
```

---

## Pipes & Redirection

### Standard Redirection

**Output Redirection:**
- `>` - Redirect output to file (overwrite)
- `>>` - Redirect output to file (append)
- `<` - Read input from file
- `2>` - Redirect errors to file
- `&>` - Redirect both output and errors
- `2>&1` - Redirect errors to same place as output

**Examples:**
```bash
# Save command output
ls -la > file_list.txt

# Append to existing file
echo "New entry" >> log.txt

# Discard error messages
command 2> /dev/null

# Save both output and errors
./script.sh &> output.txt

# Separate output and errors
command > output.txt 2> errors.txt

# Combine streams for piping
command 2>&1 | grep "error"
```

---

### Piping

Chain commands together:

```bash
# Find large files
du -sh * | sort -hr | head -10

# Count unique IPs in log
cat access.log | cut -d' ' -f1 | sort | uniq -c | sort -rn

# Real-time log monitoring with filtering
tail -f /var/log/syslog | grep "error"

# Process list filtering
ps aux | grep python | grep -v grep

# Save output to file AND see it on screen
command | tee output.txt

# Append while viewing
command | tee -a log.txt
```

---

## Command Substitution

Capture command output to use in another command:

**Modern syntax:**
```bash
$(command)
```

**Examples:**
```bash
# Store command result in variable
current_date=$(date +%Y-%m-%d)
echo "Today is $current_date"

# Use in another command
echo "There are $(ls | wc -l) files here"

# Backup with timestamp
cp important.txt important_$(date +%Y%m%d_%H%M%S).txt

# Find and navigate
cd $(find ~ -name "project" -type d | head -1)

# Nested substitution
echo "User $(whoami) is in $(pwd) at $(date)"

# Dynamic file operations
for file in $(find . -name "*.log"); do
    echo "Processing $file"
done
```

---

## Directory Navigation

### Quick Navigation

**Essential shortcuts:**
```bash
cd          # Go to home directory
cd ~        # Go to home directory
cd -        # Go to previous directory
cd ..       # Go up one level
cd ../..    # Go up two levels
cd ~user    # Go to user's home directory
```

**Toggle between directories:**
```bash
cd /var/log
cd /etc
cd -        # Back to /var/log
cd -        # Back to /etc
```

---

### Directory Stack (pushd/popd)

Save directory locations and navigate between them:

```bash
# Save current location and go somewhere
pushd /var/log
# Now in /var/log, but / is saved

# Go somewhere else
pushd /etc
# Now in /etc, stack has / and /var/log

# View stack
dirs
/etc /var/log /

# Return to previous directory
popd
# Back to /var/log

popd
# Back to /

# Rotate through stack
pushd    # (no arguments rotates stack)
```

**Real-world use case:**
```bash
# Working on a project
cd ~/projects/my-app
pushd ~/projects/other-app    # Check something
# Do some work...
popd                          # Back to my-app

pushd /var/log                # Check logs
tail -f syslog
popd                          # Back to my-app
```

---

## Environment Variables

### Common Variables

**Essential system variables:**
```bash
$HOME       # Your home directory
$USER       # Your username
$PWD        # Current working directory
$OLDPWD     # Previous working directory
$PATH       # Where the system looks for commands
$SHELL      # Your current shell
$EDITOR     # Default text editor
$?          # Exit status of last command (0 = success)
$$          # Process ID of current shell
$!          # Process ID of last background command
```

**Using exit status:**
```bash
# Check if last command succeeded
ls /nonexistent 2>/dev/null
echo $?
# Output: 2 (error)

ls /home
echo $?
# Output: 0 (success)

# Use in conditionals
if [ $? -eq 0 ]; then
    echo "Success!"
else
    echo "Failed!"
fi

# Or more elegantly
if command; then
    echo "Success!"
fi
```

---

## Useful One-Liners

### System Information

```bash
# Disk usage, sorted by size
du -sh * | sort -hr

# Find largest files
find . -type f -exec du -h {} + | sort -hr | head -20

# Memory usage by process
ps aux --sort=-%mem | head -10

# CPU usage by process
ps aux --sort=-%cpu | head -10

# Show directory sizes
du -h --max-depth=1 | sort -hr

# Monitor log files in real-time
tail -f /var/log/syslog

# Watch command every 2 seconds
watch -n 2 df -h
```

---

### File Operations

```bash
# Find and replace in multiple files
find . -name "*.txt" -exec sed -i 's/old/new/g' {} +

# Count files by extension
find . -type f | sed 's/.*\.//' | sort | uniq -c | sort -nr

# Find duplicate files by content
find . -type f -exec md5sum {} + | sort | uniq -w32 -dD

# Make directory and cd into it
mkdir -p ~/projects/new-app && cd $_

# Quick backup of file
cp important.txt{,.bak}

# Rename files to lowercase
for f in *; do mv "$f" "$(echo $f | tr '[:upper:]' '[:lower:]')"; done

# Remove spaces from filenames
for f in *\ *; do mv "$f" "${f// /_}"; done

# Batch rename with pattern
for f in *.jpeg; do mv "$f" "${f%.jpeg}.jpg"; done
```

---

### Search & Find

```bash
# Find files modified in last 7 days
find . -type f -mtime -7

# Find large files (>100MB)
find . -type f -size +100M

# Find and delete empty files
find . -type f -empty -delete

# Find files by permission
find . -type f -perm 777

# Find world-writable files
find . -type f -perm -002

# Find and count files
find . -type f | wc -l

# Recursive grep with line numbers
grep -rn "pattern" /path/to/search

# Case-insensitive recursive grep
grep -ri "pattern" .

# Show only filenames with matches
grep -rl "pattern" .
```

---

## Quick Reference Card

**Most Important Shortcuts:**
```
Ctrl + R    Search history
Ctrl + A    Beginning of line
Ctrl + E    End of line
Ctrl + U    Delete to beginning
Ctrl + K    Delete to end
Ctrl + W    Delete word
Ctrl + L    Clear screen
Ctrl + C    Kill process
Ctrl + Z    Suspend process
Ctrl + D    Exit/EOF

!!          Last command
!$          Last argument
cd -        Previous directory
Tab         Auto-complete
```