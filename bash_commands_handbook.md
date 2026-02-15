# Bash Commands Handbook 

## Introduction

This handbook is a curated collection of essential bash commands for navigating and working efficiently in the command line. Whether you're a beginner learning the basics or an experienced user looking for a quick reference, this guide provides clear explanations and syntax for commonly used bash commands.

Bash (Bourne Again Shell) is a powerful command-line interface and scripting language available on Linux, macOS, and Windows (via WSL or Git Bash). Mastering these commands will significantly improve your productivity and comfort when working in terminal environments.

<div align="center">
    <em>-- Salhi Aymane - 2026 --</em>
</div>

## How to Use This Handbook

- **Command Syntax**: Each entry shows the basic syntax with common options and flags
- **Description**: A brief explanation of what the command does
- **Examples**: Practical examples demonstrating common use cases
- **Quick Reference**: Use Ctrl+F (or Cmd+F on Mac) to quickly search for specific commands

---

## Commands

### ssh

**Syntax:** `ssh [user@]hostname [options]`

**Description:** Secure Shell - establishes a secure, encrypted connection to a remote server or machine. Used to log into remote systems and execute commands.

**Common Options:**
- `-p <port>` - Specify a custom port (default is 22)
- `-i <keyfile>` - Use a specific identity/key file for authentication
- `-v` - Verbose mode (useful for debugging connection issues)

**Examples:**
```bash
# Connect to a remote server
ssh user@example.com

# Connect using a specific port
ssh -p 2222 user@example.com

# Connect using a private key
ssh -i ~/.ssh/my_key.pem user@example.com
```

---

### ls

**Syntax:** `ls [options] [directory]`

**Description:** Lists files and directories in the current or specified directory.

**Common Options:**
- `-l` - Long format (detailed view with permissions, owner, size, date)
- `-a` - Show all files, including hidden files (those starting with `.`)
- `-h` - Human-readable file sizes (e.g., 1K, 234M, 2G)
- `-t` - Sort by modification time, newest first
- `-r` - Reverse order
- `-R` - Recursive listing (show subdirectories)

**Examples:**
```bash
# List files in current directory
ls

# Detailed listing with human-readable sizes
ls -lh

# Show all files including hidden ones
ls -la

# List contents of a specific directory
ls /home/user/documents
```

---

### pwd

**Syntax:** `pwd [options]`

**Description:** Print Working Directory - displays the full path of the current directory you're in.

**Common Options:**
- `-L` - Print the logical path (follows symbolic links, default behavior)
- `-P` - Print the physical path (resolves symbolic links)

**Examples:**
```bash
# Show current directory
pwd
# Output: /home/user/documents

# Show physical path (resolving symlinks)
pwd -P
```

---

### cd

**Syntax:** `cd [directory]`

**Description:** Change Directory - navigates to a different directory in the filesystem.

**Common Usage:**
- `cd /path/to/directory` - Go to a specific directory
- `cd ..` - Go up one directory level
- `cd ~` or `cd` - Go to home directory
- `cd -` - Go to the previous directory
- `cd ../..` - Go up two directory levels

**Examples:**
```bash
# Navigate to a specific directory
cd /var/log

# Go to home directory
cd ~

# Go up one level
cd ..

# Return to previous directory
cd -
```

---

### touch

**Syntax:** `touch [options] filename`

**Description:** Creates an empty file or updates the access and modification timestamps of an existing file.

**Common Options:**
- `-a` - Change only the access time
- `-m` - Change only the modification time
- `-c` - Do not create file if it doesn't exist
- `-t` - Use a specific timestamp

**Examples:**
```bash
# Create a new empty file
touch newfile.txt

# Create multiple files at once
touch file1.txt file2.txt file3.txt

# Update timestamp of existing file
touch existingfile.txt

# Create a file with a specific path
touch /home/user/documents/notes.txt
```

---

### echo

**Syntax:** `echo [options] [string]`

**Description:** Displays text or variables to the terminal output. Commonly used for printing messages, displaying variable values, or writing to files.

**Common Options:**
- `-n` - Do not output a trailing newline
- `-e` - Enable interpretation of backslash escapes (e.g., `\n`, `\t`)
- `-E` - Disable interpretation of backslash escapes (default)

**Examples:**
```bash
# Print a simple message
echo "Hello, World!"

# Print without a newline
echo -n "No newline"

# Print with escape characters
echo -e "Line 1\nLine 2\nLine 3"

# Display a variable
echo $HOME

# Redirect output to a file
echo "Some text" > file.txt

# Append output to a file
echo "More text" >> file.txt
```

---

### nano

**Syntax:** `nano [options] [filename]`

**Description:** A simple, user-friendly command-line text editor. Opens files for editing with keyboard shortcuts displayed at the bottom of the screen.

**Common Options:**
- `-l` - Show line numbers
- `-m` - Enable mouse support
- `-i` - Automatically indent new lines
- `-w` - Disable line wrapping

**Common Keyboard Shortcuts:**
- `Ctrl + O` - Save (write Out)
- `Ctrl + X` - Exit
- `Ctrl + K` - Cut line
- `Ctrl + U` - Paste (uncut)
- `Ctrl + W` - Search
- `Ctrl + \` - Search and replace
- `Ctrl + G` - Help

**Examples:**
```bash
# Open or create a file
nano myfile.txt

# Open file with line numbers
nano -l script.sh

# Open at a specific line number
nano +25 file.txt
```

---

### cat

**Syntax:** `cat [options] [file(s)]`

**Description:** Concatenate - displays the contents of one or more files to the terminal. Also used to combine multiple files or create new files.

**Common Options:**
- `-n` - Number all output lines
- `-b` - Number non-empty output lines only
- `-s` - Squeeze multiple blank lines into one
- `-A` - Show all characters including non-printing ones

**Examples:**
```bash
# Display contents of a file
cat file.txt

# Display multiple files
cat file1.txt file2.txt

# Number all lines
cat -n file.txt

# Concatenate files and save to a new file
cat file1.txt file2.txt > combined.txt

# Append a file to another
cat file2.txt >> file1.txt

# Create a new file (Ctrl+D to save)
cat > newfile.txt
```

---

### mkdir

**Syntax:** `mkdir [options] directory_name`

**Description:** Make Directory - creates new directories (folders) in the filesystem.

**Common Options:**
- `-p` - Create parent directories as needed (no error if directory exists)
- `-v` - Verbose mode (print a message for each created directory)
- `-m` - Set permissions for the directory

**Examples:**
```bash
# Create a single directory
mkdir my_folder

# Create multiple directories
mkdir folder1 folder2 folder3

# Create nested directories (parent and child)
mkdir -p parent/child/grandchild

# Create directory with specific permissions
mkdir -m 755 secure_folder

# Create with verbose output
mkdir -pv project/src/components
```

---

### cp

**Syntax:** `cp [options] source destination`

**Description:** Copy - copies files or directories from one location to another.

**Common Options:**
- `-r` or `-R` - Copy directories recursively
- `-i` - Interactive mode (prompt before overwrite)
- `-v` - Verbose mode (show files being copied)
- `-u` - Copy only when source is newer than destination
- `-p` - Preserve file attributes (permissions, timestamps)
- `-a` - Archive mode (recursive + preserve attributes)

**Examples:**
```bash
# Copy a file
cp file.txt backup.txt

# Copy a file to another directory
cp file.txt /home/user/documents/

# Copy multiple files to a directory
cp file1.txt file2.txt file3.txt /destination/

# Copy a directory recursively
cp -r source_folder/ destination_folder/

# Copy with confirmation before overwrite
cp -i file.txt existing_file.txt

# Copy preserving all attributes
cp -a original/ backup/
```

---

### mv

**Syntax:** `mv [options] source destination`

**Description:** Move - moves or renames files and directories. Unlike `cp`, this does not create a copy but relocates the original file.

**Common Options:**
- `-i` - Interactive mode (prompt before overwrite)
- `-v` - Verbose mode (show files being moved)
- `-u` - Move only when source is newer than destination
- `-n` - Do not overwrite existing files
- `-f` - Force move without prompting

**Examples:**
```bash
# Rename a file
mv oldname.txt newname.txt

# Move a file to another directory
mv file.txt /home/user/documents/

# Move multiple files to a directory
mv file1.txt file2.txt file3.txt /destination/

# Move a directory
mv old_folder/ new_folder/

# Move with confirmation before overwrite
mv -i file.txt existing_file.txt

# Rename with verbose output
mv -v old_project/ new_project/
```

---

### rm

**Syntax:** `rm [options] file(s)`

**Description:** Remove - deletes files or directories. **Warning:** This is permanent and cannot be undone easily.

**Common Options:**
- `-r` or `-R` - Remove directories and their contents recursively
- `-i` - Interactive mode (prompt before each removal)
- `-f` - Force removal without prompts (ignore non-existent files)
- `-v` - Verbose mode (show files being removed)
- `-d` - Remove empty directories

**Examples:**
```bash
# Remove a single file
rm file.txt

# Remove multiple files
rm file1.txt file2.txt file3.txt

# Remove a directory and all its contents
rm -r folder/

# Remove with confirmation prompts
rm -i important_file.txt

# Force remove without prompts
rm -rf folder/

# Remove with verbose output
rm -v file.txt
```

**⚠️ Caution:** Be extremely careful with `rm -rf` as it will permanently delete files and directories without confirmation!

---

### clear

**Syntax:** `clear`

**Description:** Clears the terminal screen, removing all previous output and placing the cursor at the top. Does not delete command history.

**Keyboard Shortcut:**
- `Ctrl + L` - Same effect as typing `clear`

**Examples:**
```bash
# Clear the terminal screen
clear

# Alternative: use keyboard shortcut
# Press Ctrl + L
```

**Note:** This only clears the visible screen output. Your command history is still preserved and accessible with the up/down arrow keys.

---

### whoami

**Syntax:** `whoami`

**Description:** Displays the username of the current user logged into the terminal session.

**Examples:**
```bash
# Show current username
whoami
# Output: john

# Use in scripts to check current user
if [ $(whoami) == "root" ]; then
    echo "Running as root"
fi
```

**Related Commands:**
- `who` - Show who is logged on
- `id` - Display user and group IDs
- `logname` - Print the login name

---

### sudo

**Syntax:** `sudo [options] command`

**Description:** SuperUser DO - executes a command with superuser (root) privileges. Used for administrative tasks that require elevated permissions.

**Common Options:**
- `-u <user>` - Run command as a specified user instead of root
- `-i` - Simulate initial login (run login shell)
- `-s` - Run the shell specified by $SHELL
- `-k` - Invalidate the user's cached credentials
- `-v` - Validate credentials without running a command

**Examples:**
```bash
# Run a command as root
sudo apt update

# Edit a system file with elevated privileges
sudo nano /etc/hosts

# Run a command as another user
sudo -u username command

# Switch to root shell
sudo -i

# Install software (example)
sudo apt install package-name

# Clear sudo credentials cache
sudo -k
```

**Note:** You'll be prompted for your password the first time you use `sudo` in a session. The credentials are typically cached for 15 minutes.

---

### apt

**Syntax:** `apt [options] command`

**Description:** Advanced Package Tool - package management system for Debian-based distributions (Ubuntu, Zorin, etc.). Used to install, update, and remove software packages. Requires `sudo` for most operations.

**Common Commands:**
- `apt update` - Update package list from repositories
- `apt upgrade` - Upgrade all installed packages
- `apt install <package>` - Install a package
- `apt remove <package>` - Remove a package
- `apt purge <package>` - Remove package and its configuration files
- `apt autoremove` - Remove unnecessary packages
- `apt search <term>` - Search for packages
- `apt show <package>` - Show package details

**Examples:**
```bash
# Update package list
sudo apt update

# Upgrade all packages
sudo apt upgrade

# Install a package
sudo apt install git

# Install multiple packages
sudo apt install curl wget vim

# Remove a package
sudo apt remove package-name

# Search for a package
apt search python3

# Show package information
apt show nginx

# Clean up unused packages
sudo apt autoremove
```

---

### man

**Syntax:** `man [options] command`

**Description:** Manual - displays the manual pages (documentation) for commands, programs, and system calls. Essential for learning how to use any command.

**Common Options:**
- `-k <keyword>` - Search manual page names and descriptions
- `-f <command>` - Display a short description of a command
- `<section> <command>` - View a specific manual section

**Manual Sections:**
- `1` - User commands
- `5` - File formats
- `8` - System administration commands

**Navigation:**
- `Space` or `Page Down` - Scroll down one page
- `b` or `Page Up` - Scroll up one page
- `/search_term` - Search forward
- `n` - Next search result
- `q` - Quit manual

**Examples:**
```bash
# View manual for a command
man ls

# Search for commands related to a keyword
man -k network

# View a specific manual section
man 5 passwd

# Get a brief description (whatis)
man -f cp   # equivalent to: whatis cp
```

---

### which

**Syntax:** `which [options] command`

**Description:** Locates the executable file associated with a command by searching through the directories in your `$PATH` environment variable. Shows which version of a command will be executed.

**Common Options:**
- `-a` - Show all matching executables in PATH, not just the first one

**Examples:**
```bash
# Find location of a command
which python
# Output: /usr/bin/python

# Find all instances of a command
which -a python

# Check multiple commands
which bash git nano
```

---

### whereis

**Syntax:** `whereis [options] command`

**Description:** Locates the binary, source code, and manual page files for a command. More comprehensive than `which` as it searches standard locations beyond just `$PATH`.

**Common Options:**
- `-b` - Search only for binaries
- `-m` - Search only for manual pages
- `-s` - Search only for source files

**Examples:**
```bash
# Find binary, source, and manual locations
whereis ls
# Output: ls: /bin/ls /usr/share/man/man1/ls.1.gz

# Find only the binary
whereis -b python

# Find only the manual page
whereis -m bash
```

---

### curl

**Syntax:** `curl [options] URL`

**Description:** Client URL - transfers data from or to a server using various protocols (HTTP, HTTPS, FTP, etc.). Commonly used for downloading files, testing APIs, and web scraping.

**Common Options:**
- `-o <file>` - Save output to a file
- `-O` - Save with the same filename as the URL
- `-L` - Follow redirects
- `-I` - Fetch headers only
- `-X <method>` - Specify HTTP method (GET, POST, PUT, DELETE)
- `-H <header>` - Add a custom header
- `-d <data>` - Send data in a POST request
- `-u <user:pass>` - Authentication credentials
- `-s` - Silent mode (no progress bar)
- `-v` - Verbose mode (show detailed information)

**Examples:**
```bash
# Download a file and display in terminal
curl https://example.com

# Download and save to a file
curl -o myfile.html https://example.com

# Download with original filename
curl -O https://example.com/file.zip

# Follow redirects
curl -L https://bit.ly/shortlink

# Fetch only headers
curl -I https://example.com

# Make a POST request with data
curl -X POST -d "name=John&age=30" https://api.example.com

# API request with JSON data
curl -X POST -H "Content-Type: application/json" -d '{"key":"value"}' https://api.example.com
```

---

### wget

**Syntax:** `wget [options] URL`

**Description:** Network downloader that retrieves files from the web via HTTP, HTTPS, and FTP. More feature-rich than curl for downloading, especially for recursive downloads.

**Common Options:**
- `-O <file>` - Save with specific filename
- `-c` - Continue partially downloaded file
- `-b` - Run in background
- `-q` - Quiet mode
- `-r` - Recursive download
- `-np` - No parent (don't ascend to parent directory)
- `-l <depth>` - Maximum recursion depth
- `--limit-rate=<rate>` - Limit download speed

**Examples:**
```bash
# Download a file
wget https://example.com/file.zip

# Download with custom filename
wget -O myfile.zip https://example.com/file.zip

# Continue interrupted download
wget -c https://example.com/largefile.iso

# Download in background
wget -b https://example.com/file.zip

# Download multiple files from a list
wget -i urls.txt

# Recursive download of a website
wget -r -np -k https://example.com/docs/

# Limit download speed
wget --limit-rate=500k https://example.com/file.zip

# Download with authentication
wget --user=username --password=password https://example.com/file.zip
```

---

### zip

**Syntax:** `zip [options] archive.zip file(s)`

**Description:** Compresses files and directories into a `.zip` archive. Useful for reducing file size and bundling multiple files together.

**Common Options:**
- `-r` - Recursively zip a directory and its contents
- `-e` - Encrypt the archive with a password
- `-v` - Verbose mode (show files being compressed)
- `-9` - Maximum compression level (0-9, where 9 is best)
- `-u` - Update existing archive
- `-d` - Delete files from archive

**Examples:**
```bash
# Zip a single file
zip archive.zip file.txt

# Zip multiple files
zip archive.zip file1.txt file2.txt file3.txt

# Zip a directory recursively
zip -r archive.zip folder/

# Zip with maximum compression
zip -9 archive.zip file.txt

# Create password-protected zip
zip -e secure.zip sensitive_file.txt
```

---

### unzip

**Syntax:** `unzip [options] archive.zip`

**Description:** Extracts files from a `.zip` archive.

**Common Options:**
- `-l` - List contents without extracting
- `-d <directory>` - Extract to a specific directory
- `-o` - Overwrite files without prompting
- `-n` - Never overwrite existing files
- `-q` - Quiet mode (suppress output)
- `-v` - Verbose mode (detailed listing)

**Examples:**
```bash
# Extract a zip file to current directory
unzip archive.zip

# List contents without extracting
unzip -l archive.zip

# Extract to a specific directory
unzip archive.zip -d /path/to/destination/

# Extract and overwrite existing files
unzip -o archive.zip

# Extract password-protected zip
unzip -P password secure.zip
```

---

### less

**Syntax:** `less [options] file`

**Description:** A pager program that displays file contents one screen at a time, allowing both forward and backward navigation.

**Common Options:**
- `-N` - Show line numbers
- `-S` - Disable line wrapping (chop long lines)
- `-i` - Ignore case in searches
- `+F` - Follow mode (like `tail -f`)

**Navigation:**
- `Space` or `Page Down` - Scroll down one page
- `b` or `Page Up` - Scroll up one page
- `g` - Go to beginning of file
- `G` - Go to end of file
- `/pattern` - Search forward
- `?pattern` - Search backward
- `n` - Next search result
- `N` - Previous search result
- `q` - Quit

**Examples:**
```bash
# View a file
less file.txt

# View with line numbers
less -N file.txt

# View command output
ps aux | less
```

---

### head

**Syntax:** `head [options] file`

**Description:** Displays the first few lines of a file (default is 10 lines). Useful for previewing file contents.

**Common Options:**
- `-n <number>` - Display specified number of lines
- `-c <bytes>` - Display specified number of bytes
- `-q` - Quiet mode (suppress headers when multiple files)
- `-v` - Verbose mode (always show headers)

**Examples:**
```bash
# Display first 10 lines (default)
head file.txt

# Display first 20 lines
head -n 20 file.txt

# Display first 5 lines
head -5 file.txt

# Display first 100 bytes
head -c 100 file.txt

# View first lines of multiple files
head file1.txt file2.txt
```

---

### tail

**Syntax:** `tail [options] file`

**Description:** Displays the last few lines of a file (default is 10 lines). Commonly used for viewing log files and monitoring file changes in real-time.

**Common Options:**
- `-n <number>` - Display specified number of lines
- `-c <bytes>` - Display specified number of bytes
- `-f` - Follow mode (continuously display new lines as they're added)
- `-F` - Follow with retry (keep trying to open file if it doesn't exist)
- `-q` - Quiet mode (suppress headers when multiple files)

**Examples:**
```bash
# Display last 10 lines (default)
tail file.txt

# Display last 20 lines
tail -n 20 file.txt

# Display last 5 lines
tail -5 file.txt

# Follow a log file in real-time (Ctrl+C to exit)
tail -f /var/log/syslog

# Follow from the beginning of the file
tail -f -n +1 file.txt

# Display last 100 bytes
tail -c 100 file.txt
```

---

### find

**Syntax:** `find [path] [options] [expression]`

**Description:** Searches for files and directories in a directory hierarchy based on various criteria such as name, type, size, permissions, and modification time.

**Common Options:**
- `-name <pattern>` - Search by filename (case-sensitive)
- `-iname <pattern>` - Search by filename (case-insensitive)
- `-type <type>` - Filter by type (`f` = file, `d` = directory, `l` = symlink)
- `-size <size>` - Filter by size (e.g., `+100M`, `-1G`)
- `-mtime <days>` - Filter by modification time (e.g., `-7` = last 7 days)
- `-user <username>` - Filter by owner
- `-perm <permissions>` - Filter by permissions
- `-exec <command> {} \;` - Execute command on each result
- `-delete` - Delete found files
- `-maxdepth <n>` - Limit search depth

**Examples:**
```bash
# Find all .txt files in current directory and subdirectories
find . -name "*.txt"

# Find files case-insensitively
find /home -iname "readme.md"

# Find only directories
find . -type d

# Find only files
find . -type f

# Find files larger than 100MB
find . -type f -size +100M

# Find files modified in the last 7 days
find . -type f -mtime -7

# Find and delete files
find . -name "*.tmp" -delete

# Find files and execute a command on them
find . -name "*.log" -exec rm {} \;

# Find with limited depth
find . -maxdepth 2 -name "*.py"

# Find empty files
find . -type f -empty
```

---

### chmod

**Syntax:** `chmod [options] mode file(s)`

**Description:** Change Mode - modifies file or directory permissions (read, write, execute) for the owner, group, and others.

**Permission Types:**
- `r` (read) = 4
- `w` (write) = 2
- `x` (execute) = 1

**User Categories:**
- `u` - Owner (user)
- `g` - Group
- `o` - Others
- `a` - All (owner, group, and others)

**Common Options:**
- `-R` - Recursive (apply to directories and their contents)
- `-v` - Verbose (show files being processed)
- `-c` - Report only when changes are made

**Numeric Mode (Octal):**
Calculate by adding values: `rwx` = 4+2+1 = 7, `rw-` = 4+2 = 6, `r-x` = 4+1 = 5

**Examples:**
```bash
# Give full permissions to owner, read+execute to group and others
chmod 755 script.sh

# Give read+write to owner, read-only to group and others
chmod 644 file.txt

# Give full permissions to everyone
chmod 777 file.txt

# Add execute permission for owner
chmod u+x script.sh

# Remove write permission for group
chmod g-w file.txt

# Add read permission for all users
chmod a+r file.txt

# Set exact permissions (read+write for owner, nothing for others)
chmod u=rw,go= file.txt

# Apply permissions recursively to a directory
chmod -R 755 /path/to/directory/
```

**Common Permission Patterns:**
- `755` - Standard for executable files/directories (rwxr-xr-x)
- `644` - Standard for regular files (rw-r--r--)
- `600` - Private file (rw-------)
- `700` - Private directory (rwx------)

---

### grep

**Syntax:** `grep [options] pattern [file(s)]`

**Description:** Global Regular Expression Print - searches for patterns in files or input and prints matching lines. One of the most essential text-searching tools.

**Common Options:**
- `-i` - Case-insensitive search
- `-v` - Invert match (show lines that don't match)
- `-r` or `-R` - Recursive search through directories
- `-n` - Show line numbers
- `-c` - Count matching lines
- `-l` - Show only filenames with matches
- `-w` - Match whole words only
- `-A <n>` - Show n lines after match
- `-B <n>` - Show n lines before match
- `-C <n>` - Show n lines before and after match
- `-E` - Use extended regular expressions
- `--color` - Highlight matches

**Examples:**
```bash
# Search for a pattern in a file
grep "error" logfile.txt

# Case-insensitive search
grep -i "warning" logfile.txt

# Search recursively in a directory
grep -r "TODO" /project/

# Show line numbers
grep -n "function" script.py

# Count occurrences
grep -c "error" logfile.txt

# Search for whole words only
grep -w "test" file.txt

# Show lines that don't match
grep -v "debug" logfile.txt

# Show context around matches
grep -C 3 "exception" error.log

# Search multiple files
grep "pattern" file1.txt file2.txt

# Use with pipes
ps aux | grep "python"
```

---

### awk

**Syntax:** `awk [options] 'pattern {action}' file(s)`

**Description:** A powerful text-processing language used for pattern scanning, data extraction, and reporting. Processes files line by line and performs actions on fields.

**Built-in Variables:**
- `$0` - Entire line
- `$1, $2, $3...` - First, second, third field, etc.
- `NF` - Number of fields in current line
- `NR` - Current line number
- `FS` - Field separator (default is whitespace)
- `OFS` - Output field separator

**Common Options:**
- `-F <delimiter>` - Specify field separator
- `-v var=value` - Set a variable

**Examples:**
```bash
# Print specific columns (fields)
awk '{print $1, $3}' file.txt

# Print first column with custom separator
awk -F: '{print $1}' /etc/passwd

# Print lines matching a pattern
awk '/error/ {print}' logfile.txt

# Print line numbers with content
awk '{print NR, $0}' file.txt

# Sum values in a column
awk '{sum += $1} END {print sum}' numbers.txt

# Print lines where column 3 > 100
awk '$3 > 100 {print $0}' data.txt

# Format output with custom separator
awk -F: '{print $1 " - " $3}' /etc/passwd

# Print last field
awk '{print $NF}' file.txt

# Count lines
awk 'END {print NR}' file.txt

# Use with pipes
ps aux | awk '{print $1, $11}'
```

---

### neofetch

**Syntax:** `neofetch [options]`

**Description:** A command-line system information tool that displays system details (OS, kernel, CPU, GPU, memory, etc.) alongside an ASCII art logo of your operating system or distribution. Popular for screenshots and showing off system configurations.

**Common Options:**
- `--off` - Turn off a specific information line
- `--ascii_distro <distro>` - Use a specific distro's ASCII art
- `--source <path>` - Use a custom image instead of ASCII art
- `--config <file>` - Use a custom config file
- `--colors <colors>` - Set color scheme
- `--stdout` - Print information without formatting (useful for scripts)

**Displayed Information:**
- OS and distribution
- Kernel version
- Uptime
- Shell
- Window Manager / Desktop Environment
- CPU and GPU
- Memory usage
- And more...

**Examples:**
```bash
# Display system information
neofetch

# Use a different distro ASCII art
neofetch --ascii_distro ubuntu

# Hide specific information (e.g., GPU)
neofetch --off gpu

# Print as plain text
neofetch --stdout

# Show help
neofetch --help
```

**Note:** You may need to install neofetch first:
```bash
# On Debian/Ubuntu
sudo apt install neofetch

# On macOS with Homebrew
brew install neofetch
```

---

### free

**Syntax:** `free [options]`

**Description:** Displays the amount of free and used memory (RAM and swap) in the system.

**Common Options:**
- `-h` - Human-readable format (KB, MB, GB)
- `-m` - Display in megabytes
- `-g` - Display in gigabytes
- `-b` - Display in bytes
- `-k` - Display in kilobytes (default)
- `-t` - Show total memory (RAM + swap)
- `-s <seconds>` - Continuously display every n seconds
- `-c <count>` - Display n times and exit (use with `-s`)

**Output Columns:**
- `total` - Total installed memory
- `used` - Used memory
- `free` - Unused memory
- `shared` - Memory used by tmpfs
- `buff/cache` - Memory used by buffers and cache
- `available` - Memory available for starting new applications

**Examples:**
```bash
# Display memory in human-readable format
free -h

# Display in megabytes
free -m

# Show total with human-readable format
free -ht

# Update every 2 seconds
free -h -s 2

# Update 5 times, every 3 seconds
free -h -s 3 -c 5
```

---

### df

**Syntax:** `df [options] [filesystem]`

**Description:** Disk Free - reports file system disk space usage for all mounted filesystems or a specific filesystem.

**Common Options:**
- `-h` - Human-readable format (KB, MB, GB, TB)
- `-H` - Human-readable in powers of 1000 (not 1024)
- `-T` - Show filesystem type
- `-i` - Show inode information instead of block usage
- `-t <type>` - Limit listing to filesystems of a specific type
- `-x <type>` - Exclude filesystems of a specific type
- `--total` - Show grand total at the end

**Output Columns:**
- `Filesystem` - The filesystem name
- `Size` - Total size
- `Used` - Used space
- `Avail` - Available space
- `Use%` - Percentage used
- `Mounted on` - Mount point

**Examples:**
```bash
# Display disk usage in human-readable format
df -h

# Show filesystem types
df -hT

# Show only specific filesystem
df -h /dev/sda1

# Show inode usage
df -hi

# Display total summary
df -h --total

# Exclude specific filesystem types
df -h -x tmpfs -x devtmpfs
```

---

### ps

**Syntax:** `ps [options]`

**Description:** Process Status - displays information about currently running processes. Shows snapshots of active processes with details like PID, CPU usage, memory usage, and command.

**Common Options:**
- `aux` - Show all processes for all users with detailed information
- `aux --sort=-%mem` - Sort by memory usage (descending)
- `aux --sort=-%cpu` - Sort by CPU usage (descending)
- `-e` or `-A` - Show all processes
- `-f` - Full format listing
- `-u <user>` - Show processes for a specific user
- `-p <PID>` - Show specific process by PID
- `--forest` - Show process tree (parent-child relationships)

**Common Column Headers:**
- `PID` - Process ID
- `USER` - Process owner
- `%CPU` - CPU usage percentage
- `%MEM` - Memory usage percentage
- `VSZ` - Virtual memory size (KB)
- `RSS` - Resident set size (physical memory in KB)
- `STAT` - Process state (R=running, S=sleeping, Z=zombie)
- `TIME` - CPU time used
- `COMMAND` - Command that started the process

**Examples:**
```bash
# Show all processes with detailed info
ps aux

# Show processes in a tree structure
ps aux --forest

# Show processes for current user
ps -u $USER

# Show specific process
ps -p 1234

# Sort by memory usage
ps aux --sort=-%mem | head -10

# Sort by CPU usage
ps aux --sort=-%cpu | head -10

# Find specific processes
ps aux | grep python
```

---

### htop

**Syntax:** `htop [options]`

**Description:** An interactive, real-time process viewer and system monitor. More user-friendly and feature-rich than `top`, with color-coded display and mouse support.

**Common Options:**
- `-u <user>` - Show processes for a specific user
- `-d <delay>` - Set update delay in tenths of seconds
- `-C` - Use monochrome color scheme
- `-t` - Show process tree view by default

**Interactive Keys:**
- `F1` or `h` - Help
- `F2` or `S` - Setup/Settings
- `F3` or `/` - Search for process
- `F4` or `\` - Filter processes
- `F5` or `t` - Tree view
- `F6` or `>` - Sort by column
- `F9` or `k` - Kill process
- `F10` or `q` - Quit
- `Space` - Tag process
- `u` - Show processes for specific user
- `P` - Sort by CPU usage
- `M` - Sort by memory usage
- `T` - Sort by time
- `+` / `-` - Expand/collapse tree
- `Arrow keys` - Navigate processes

**Display Information:**
- CPU usage per core
- Memory and swap usage
- Load average
- Uptime
- Tasks count
- Process list with PID, user, CPU%, MEM%, command

**Examples:**
```bash
# Launch htop
htop

# Show processes for specific user
htop -u username

# Start in tree view
htop -t

# Set update delay to 5 seconds
htop -d 50
```

**Note:** You may need to install htop first:
```bash
# On Debian/Ubuntu
sudo apt install htop

# On macOS with Homebrew
brew install htop
```

---

### kill

**Syntax:** `kill [options] <PID>`

**Description:** Sends a signal to a process, typically to terminate it. By default, sends the TERM (terminate) signal. Requires the Process ID (PID) of the target process.

**Common Signals:**
- `SIGTERM (15)` - Graceful termination (default)
- `SIGKILL (9)` - Force kill (cannot be caught or ignored)
- `SIGHUP (1)` - Hang up (reload configuration)
- `SIGINT (2)` - Interrupt (like Ctrl+C)
- `SIGSTOP (19)` - Pause process
- `SIGCONT (18)` - Resume paused process

**Common Options:**
- `-l` - List all available signals
- `-9` - Send SIGKILL (force kill)
- `-15` - Send SIGTERM (graceful termination, default)
- `-s <signal>` - Specify signal by name

**Examples:**
```bash
# Gracefully terminate a process
kill 1234

# Force kill a process
kill -9 1234

# Send specific signal
kill -SIGTERM 1234

# Send hang up signal (reload config)
kill -1 1234

# List all signals
kill -l

# Kill multiple processes
kill 1234 5678 9012
```

**Workflow:** First find the PID using `ps aux | grep process_name` or `pidof process_name`, then use kill.

---

### pkill

**Syntax:** `pkill [options] pattern`

**Description:** Kills processes by name or other attributes instead of PID. More convenient than `kill` when you don't know the PID or want to kill multiple processes matching a pattern.

**Common Options:**
- `-9` - Send SIGKILL (force kill)
- `-15` - Send SIGTERM (default)
- `-f` - Match against full command line
- `-u <user>` - Kill processes owned by specific user
- `-x` - Only match exact process names
- `-i` - Interactive mode (prompt before killing)
- `-e` - Echo what was killed
- `-o` - Kill oldest matching process
- `-n` - Kill newest matching process

**Examples:**
```bash
# Kill process by name
pkill firefox

# Force kill by name
pkill -9 chrome

# Kill all processes for a user
pkill -u username

# Kill by full command line match
pkill -f "python script.py"

# Kill exact match only
pkill -x nginx

# Kill with confirmation
pkill -e firefox

# Kill oldest process matching pattern
pkill -o python

# Kill all processes matching pattern for specific user
pkill -u www-data nginx
```

**Related Command:**
- `pgrep` - Same syntax as pkill but shows PIDs instead of killing

**Example workflow:**
```bash
# First check which processes will be affected
pgrep -a firefox

# Then kill them
pkill firefox
```

---

### kill

**Syntax:** `kill [options] <PID>`

**Description:** Sends a signal to a process, typically to terminate it. By default, sends the TERM (terminate) signal. Requires the Process ID (PID) of the target process.

**Common Signals:**
- `SIGTERM (15)` - Graceful termination (default)
- `SIGKILL (9)` - Force kill (cannot be caught or ignored)
- `SIGHUP (1)` - Hang up (reload configuration)
- `SIGINT (2)` - Interrupt (like Ctrl+C)
- `SIGSTOP (19)` - Pause process
- `SIGCONT (18)` - Resume paused process

**Common Options:**
- `-l` - List all available signals
- `-9` - Send SIGKILL (force kill)
- `-15` - Send SIGTERM (graceful termination, default)
- `-s <signal>` - Specify signal by name

**Examples:**
```bash
# Gracefully terminate a process
kill 1234

# Force kill a process
kill -9 1234

# Send specific signal
kill -SIGTERM 1234

# Send hang up signal (reload config)
kill -1 1234

# List all signals
kill -l

# Kill multiple processes
kill 1234 5678 9012
```

**Workflow:** First find the PID using `ps aux | grep process_name` or `pidof process_name`, then use kill.

---

### pkill

**Syntax:** `pkill [options] pattern`

**Description:** Kills processes by name or other attributes instead of PID. More convenient than `kill` when you don't know the PID or want to kill multiple processes matching a pattern.

**Common Options:**
- `-9` - Send SIGKILL (force kill)
- `-15` - Send SIGTERM (default)
- `-f` - Match against full command line
- `-u <user>` - Kill processes owned by specific user
- `-x` - Only match exact process names
- `-i` - Interactive mode (prompt before killing)
- `-e` - Echo what was killed
- `-o` - Kill oldest matching process
- `-n` - Kill newest matching process

**Examples:**
```bash
# Kill process by name
pkill firefox

# Force kill by name
pkill -9 chrome

# Kill all processes for a user
pkill -u username

# Kill by full command line match
pkill -f "python script.py"

# Kill exact match only
pkill -x nginx

# Kill with confirmation
pkill -e firefox

# Kill oldest process matching pattern
pkill -o python

# Kill all processes matching pattern for specific user
pkill -u www-data nginx
```

**Related Command:**
- `pgrep` - Same syntax as pkill but shows PIDs instead of killing

**Example workflow:**
```bash
# First check which processes will be affected
pgrep -a firefox

# Then kill them
pkill firefox
```

---

### history

**Syntax:** `history [options] [n]`

**Description:** Displays the command history list with line numbers, showing previously executed commands in the current shell session. Allows you to recall and re-execute past commands.

**Common Options:**
- `n` - Display the last n commands
- `-c` - Clear the history list
- `-d <offset>` - Delete history entry at position offset
- `-a` - Append new history lines to history file
- `-w` - Write current history to history file
- `-r` - Read history file and append to history list

**Command Recall:**
- `!n` - Execute command number n from history
- `!!` - Execute the last command
- `!-n` - Execute the nth command from the end
- `!string` - Execute most recent command starting with "string"
- `!?string` - Execute most recent command containing "string"
- `Ctrl + R` - Reverse search through history (interactive)

**Examples:**
```bash
# Display all history
history

# Display last 20 commands
history 20

# Clear all history
history -c

# Delete specific entry (e.g., entry 42)
history -d 42

# Execute command 150 from history
!150

# Execute last command
!!

# Re-run last command with sudo
sudo !!

# Execute most recent 'git' command
!git

# Search and execute command containing 'docker'
!?docker
```

**Useful Combinations:**
```bash
# Search history for a pattern
history | grep "ssh"

# Save command to a file
history | tail -50 > my_commands.txt
```

**History File:** Commands are stored in `~/.bash_history` (for bash) or `~/.zsh_history` (for zsh).

---

### reboot

**Syntax:** `reboot [options]`

**Description:** Restarts the system. Requires superuser (root) privileges, so typically used with `sudo`.

**Common Options:**
- `-f` - Force reboot without shutdown procedure
- `--halt` - Halt the system instead of rebooting
- `--poweroff` - Power off instead of rebooting

**Examples:**
```bash
# Reboot the system
sudo reboot

# Force immediate reboot
sudo reboot -f

# Reboot with systemctl (alternative method)
sudo systemctl reboot
```

**Note:** Always save your work before rebooting!

---

### shutdown

**Syntax:** `shutdown [options] [time] [message]`

**Description:** Safely powers off or reboots the system at a specified time. Allows scheduled shutdowns and sends warning messages to logged-in users. Requires superuser privileges.

**Common Options:**
- `-h` - Halt/power off the system (can be omitted, it's default)
- `-r` - Reboot the system
- `-c` - Cancel a scheduled shutdown
- `now` - Shutdown immediately
- `+m` - Shutdown in m minutes
- `hh:mm` - Shutdown at specific time

**Examples:**
```bash
# Shutdown immediately
sudo shutdown now

# Shutdown in 10 minutes
sudo shutdown +10

# Shutdown at specific time (24-hour format)
sudo shutdown 23:30

# Reboot immediately
sudo shutdown -r now

# Reboot in 5 minutes with a message
sudo shutdown -r +5 "System will reboot for updates"

# Cancel scheduled shutdown
sudo shutdown -c

# Shutdown in 1 minute (default if no time given)
sudo shutdown

# Power off with systemctl (alternative)
sudo systemctl poweroff
```

**Time Formats:**
- `now` - Immediate
- `+m` - In m minutes (e.g., `+10`)
- `hh:mm` - At specific time (e.g., `14:30`)

**Broadcast Message:** Any text after the time argument is sent as a message to all logged-in users warning them about the shutdown.

---

### alias

**Syntax:** `alias [name[=value]]`

**Description:** Creates shortcuts for commands. Aliases persist only for the current shell session unless added to shell configuration files (~/.bashrc, ~/.zshrc).

**Examples:**
```bash
# Create simple alias
alias ll='ls -lah'

# Create alias for common git command
alias gs='git status'

# Create alias with multiple commands
alias update='sudo apt update && sudo apt upgrade'

# Create alias for navigating to a directory
alias proj='cd ~/projects'

# List all current aliases
alias

# Remove an alias
unalias ll

# Create alias that accepts arguments (use function instead)
gco() { git checkout "$@"; }
```

**Permanent Aliases:** Add to ~/.bashrc or ~/.zshrc:
```bash
# Edit bash config
nano ~/.bashrc

# Add aliases
alias gs='git status'
alias gc='git commit'
alias gp='git push'

# Reload config
source ~/.bashrc
```

---

### source

**Syntax:** `source filename` or `. filename`

**Description:** Executes commands from a file in the current shell environment. Unlike running a script normally, changes affect the current shell (useful for loading environment variables or aliases).

**Examples:**
```bash
# Reload bash configuration
source ~/.bashrc

# Alternative syntax (dot command)
. ~/.bashrc

# Load environment variables from file
source .env

# Activate Python virtual environment
source venv/bin/activate

# Load custom aliases
source ~/my_aliases.sh
```

**Use Cases:**
- Applying configuration changes without restarting terminal
- Loading environment variables
- Activating virtual environments

---

## Related Resources

Want to work faster in bash? Check out the companion guide:

**📚 [Bash Productivity Tips & Shortcuts](bash_productivity_tips.md)**

---