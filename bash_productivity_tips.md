## Bash CLI Tips & Shortcuts

### Keyboard Shortcuts for Navigation

**Cursor Movement:**
- `Ctrl + A` - Move cursor to beginning of line
- `Ctrl + E` - Move cursor to end of line
- `Ctrl + B` - Move cursor back one character (same as left arrow)
- `Ctrl + F` - Move cursor forward one character (same as right arrow)
- `Alt + B` - Move cursor back one word
- `Alt + F` - Move cursor forward one word
- `Ctrl + XX` - Toggle between current cursor position and beginning of line

**Editing:**
- `Ctrl + U` - Cut from cursor to beginning of line
- `Ctrl + K` - Cut from cursor to end of line
- `Ctrl + W` - Cut the word before cursor
- `Alt + D` - Cut the word after cursor
- `Ctrl + Y` - Paste (yank) what was cut
- `Ctrl + T` - Swap the last two characters before cursor
- `Alt + T` - Swap the last two words before cursor
- `Ctrl + _` - Undo last edit (yes, underscore)

**Deletion:**
- `Ctrl + D` - Delete character under cursor (or exit if line is empty)
- `Ctrl + H` - Delete character before cursor (same as backspace)
- `Alt + Backspace` - Delete word before cursor (respects word boundaries better than Ctrl+W)

**Process Control:**
- `Ctrl + C` - Kill current process/command
- `Ctrl + Z` - Suspend current process (can resume with `fg` or `bg`)
- `Ctrl + D` - Exit current shell (logout) or signal EOF

**Screen Control:**
- `Ctrl + L` - Clear screen (same as `clear` command)
- `Ctrl + S` - Freeze terminal output (stop scrolling)
- `Ctrl + Q` - Resume terminal output (after Ctrl+S)

---

### Command History Shortcuts

**Navigation:**
- `Up Arrow` / `Down Arrow` - Navigate through command history
- `Ctrl + P` - Previous command (same as up arrow)
- `Ctrl + N` - Next command (same as down arrow)
- `Ctrl + R` - Reverse search through history (interactive)
  - Type to search, press `Ctrl + R` again for next match
  - Press `Enter` to execute, `Ctrl + G` to cancel
- `Ctrl + G` - Escape from reverse search
- `Ctrl + O` - Execute current command and bring up next command from history

**History Expansion:**
- `!!` - Repeat last command
- `!$` - Last argument of previous command
- `!^` - First argument of previous command
- `!*` - All arguments of previous command
- `!n` - Execute command number n from history
- `!-n` - Execute command n lines back
- `!string` - Execute most recent command starting with "string"
- `^old^new` - Replace "old" with "new" in last command and execute

**Examples:**
```bash
# Run last command with sudo
sudo !!

# Create directory and immediately cd into it
mkdir my_project
cd !$

# Fix typo in previous command
cat /etc/paswd
^paswd^passwd
# Executes: cat /etc/passwd
```

---

### Tab Completion Tricks

**Basic:**
- `Tab` - Auto-complete commands, filenames, directories
- `Tab Tab` - Show all possible completions if multiple options exist

**Advanced:**
- `cd ~/<Tab>` - Shows subdirectories in home folder
- `cd ../<Tab>` - Shows directories in parent folder
- `command --<Tab>` - Shows available options/flags for command
- `git <Tab>` - Shows git subcommands
- `ssh user@<Tab>` - Shows known hosts from ~/.ssh/known_hosts

**File/Directory Navigation:**
- `cd /v<Tab>ar/<Tab>l<Tab>` - Expands to `cd /var/log/`
- `ls Doc<Tab>` - Expands to `ls Documents/`

---

### Command Line Editing Modes

Bash supports two editing modes (default is Emacs):

**Check current mode:**
```bash
echo $EDITOR
set -o | grep -E "(emacs|vi)"
```

**Switch modes:**
```bash
# Switch to vi mode
set -o vi

# Switch back to emacs mode (default)
set -o emacs
```

**Vi mode basics** (after `set -o vi`):
- `Esc` - Enter command mode
- `i` - Enter insert mode
- `k` - Previous command
- `j` - Next command
- `/` - Search history
- `0` - Beginning of line
- `$` - End of line
- `dw` - Delete word
- `dd` - Delete line

---

### Wildcards & Pattern Matching

**Basic Wildcards:**
- `*` - Matches any characters
- `?` - Matches single character
- `[abc]` - Matches any character in brackets
- `[!abc]` - Matches any character NOT in brackets
- `[a-z]` - Matches any character in range

**Examples:**
```bash
# List all .txt files
ls *.txt

# List files starting with 'test'
ls test*

# List files with single character difference
ls file?.txt  # matches file1.txt, fileA.txt, etc.

# Remove all .tmp and .log files
rm *.{tmp,log}

# Copy all .jpg and .png files
cp *.{jpg,png} /destination/

# List files starting with uppercase letter
ls [A-Z]*
```

**Brace Expansion:**
```bash
# Create multiple directories at once
mkdir -p project/{src,bin,docs,tests}

# Create numbered files
touch file{1..10}.txt  # Creates file1.txt through file10.txt

# Backup with timestamp variations
cp config.json{,.backup}  # Copies config.json to config.json.backup

# Create year-month directories
mkdir 202{3,4}/{01..12}
```

---

### Pipes & Redirection

**Standard Redirection:**
- `>` - Redirect output to file (overwrite)
- `>>` - Redirect output to file (append)
- `<` - Read input from file
- `2>` - Redirect errors to file
- `&>` - Redirect both output and errors
- `2>&1` - Redirect errors to same place as output

**Examples:**
```bash
# Save command output to file
ls -la > file_list.txt

# Append to file
echo "New line" >> log.txt

# Discard errors
command 2> /dev/null

# Save both output and errors
command &> output.txt

# Save output to file and errors separately
command > output.txt 2> errors.txt

# Redirect errors to output stream
command 2>&1 | less
```

**Pipe Tricks:**
```bash
# Chain multiple commands
cat file.txt | grep "error" | sort | uniq | wc -l

# Pipe to multiple commands with tee
ls -la | tee list.txt | grep "^d"

# Show output AND save to file
command | tee output.txt

# Append to file while viewing
command | tee -a log.txt
```

---

### Command Substitution

**Capture command output:**
- `$(command)` - Modern syntax (preferred)
- `` `command` `` - Legacy syntax (backticks)

**Examples:**
```bash
# Store command output in variable
current_date=$(date +%Y-%m-%d)
echo "Today is $current_date"

# Use in another command
echo "There are $(ls | wc -l) files in this directory"

# Nested substitution
echo "My home has $(ls $(echo $HOME) | wc -l) items"

# Create backup with timestamp
cp config.json config.$(date +%Y%m%d).json

# Find and act on result
cd $(find ~ -name "my_project" -type d)
```

---

### Background & Job Control

**Job Control:**
- `command &` - Run command in background
- `Ctrl + Z` - Suspend current foreground process
- `jobs` - List background jobs
- `fg` - Bring most recent background job to foreground
- `fg %n` - Bring job number n to foreground
- `bg` - Resume suspended job in background
- `bg %n` - Resume job number n in background
- `kill %n` - Kill job number n
- `disown` - Remove job from job table (keeps running after logout)

**Examples:**
```bash
# Run long process in background
./long_script.sh &

# Suspend current process
# (Press Ctrl+Z)

# List jobs
jobs
# Output:
# [1]- Running  ./script1.sh &
# [2]+ Stopped  ./script2.sh

# Resume in background
bg %2

# Bring to foreground
fg %1

# Run command immune to hangup
nohup ./long_script.sh &

# Or use screen/tmux for persistent sessions
```

---

### Quick Directory Navigation

**Directory Stack:**
- `pushd <dir>` - Change to directory and add to stack
- `popd` - Return to previous directory from stack
- `dirs` - Show directory stack

**Examples:**
```bash
# Save current location and go to another
pushd /var/log

# Do some work...

# Return to previous location
popd

# Navigate between two directories
pushd /etc
pushd /var/log
# Now use 'popd' to toggle between them
```

**Special Directory Shortcuts:**
- `cd -` - Go to previous directory
- `cd ~` or `cd` - Go to home directory
- `cd ~username` - Go to another user's home
- `cd ..` - Go up one level
- `cd ../..` - Go up two levels
- `cd` - No argument goes to home

---

### Useful Environment Variables

**Common Variables:**
```bash
$HOME       # Home directory
$USER       # Current username
$PWD        # Current working directory
$OLDPWD     # Previous working directory
$PATH       # Executable search path
$SHELL      # Current shell
$EDITOR     # Default editor
$TERM       # Terminal type
$?          # Exit status of last command (0 = success)
$$          # Process ID of current shell
$!          # Process ID of last background command
```

**Examples:**
```bash
# Check last command success
ls /nonexistent
echo $?  # Shows non-zero value (error)

# Use in scripts
if [ $? -eq 0 ]; then
    echo "Success!"
fi

# Quick navigation
cd $OLDPWD  # Same as: cd -

# View your PATH
echo $PATH | tr ':' '\n'
```

---

### Useful One-Liners

**System Information:**
```bash
# Check disk usage sorted by size
du -sh * | sort -hr

# Find largest files in directory
find . -type f -exec du -h {} + | sort -hr | head -10

# Check who's hogging memory
ps aux --sort=-%mem | head -10

# Check who's hogging CPU
ps aux --sort=-%cpu | head -10

# Monitor log file in real-time
tail -f /var/log/syslog

# Watch command output every 2 seconds
watch -n 2 df -h
```

**File Operations:**
```bash
# Find and replace in multiple files
find . -name "*.txt" -exec sed -i 's/old/new/g' {} +

# Count files by extension
find . -type f | sed 's/.*\.//' | sort | uniq -c | sort -nr

# Find duplicate files
find . -type f -exec md5sum {} + | sort | uniq -w32 -dD

# Make directory and cd into it
mkdir -p ~/new/project && cd $_

# Quick backup of file
cp file.txt{,.bak}
```

**Network:**
```bash
# Check if port is open
nc -zv hostname 80

# Download and execute script
curl -fsSL https://example.com/script.sh | bash

# Quick HTTP server (Python 3)
python3 -m http.server 8000

# Check public IP
curl ifconfig.me
```

**Text Processing:**
```bash
# Remove duplicate lines
sort file.txt | uniq

# Number lines in file
nl file.txt

# Show line 5-10 of file
sed -n '5,10p' file.txt

# Replace spaces with underscores in filenames
for f in *\ *; do mv "$f" "${f// /_}"; done

# Convert all filenames to lowercase
for f in *; do mv "$f" "$(echo $f | tr '[:upper:]' '[:lower:]')"; done
```

---

### Efficiency Tips

**1. Use `!!` Effectively:**
```bash
# Forgot sudo?
apt install package
sudo !!  # Runs: sudo apt install package
```

**2. Quick File Edits:**
```bash
# Open last edited file
nano $(ls -t | head -1)
```

**3. Create Command Aliases:**
Add to `~/.bashrc`:
```bash
alias ll='ls -lah'
alias ..='cd ..'
alias ...='cd ../..'
alias grep='grep --color=auto'
alias update='sudo apt update && sudo apt upgrade'
```

**4. Use `fc` to Edit Last Command:**
```bash
fc  # Opens last command in $EDITOR
```

**5. Repeat Commands:**
```bash
# Run command 5 times
for i in {1..5}; do echo "Iteration $i"; done

# Repeat until it succeeds
until ping -c1 google.com &>/dev/null; do sleep 1; done
```

**6. Quick Calculations:**
```bash
# Calculator
bc <<< "5.5 * 3"

# Quick math
echo $((5 + 3))
```

---

### Safety Tips

**1. Use `-i` for Destructive Operations:**
```bash
rm -i important_file.txt  # Prompts before deletion
cp -i file.txt existing.txt  # Prompts before overwrite
mv -i old.txt new.txt  # Prompts before overwrite
```

**2. Test Commands First:**
```bash
# Dry run with rsync
rsync -avn source/ dest/

# Test find before deleting
find . -name "*.tmp"  # Check what will be deleted
find . -name "*.tmp" -delete  # Then delete
```

**3. Always Double-Check:**
```bash
# Bad: rm -rf /tmp /something
# Space matters! Could delete /tmp then /

# Good: Use quotes and check PWD
rm -rf "/tmp/something"
echo "Deleting from: $(pwd)"
```

---