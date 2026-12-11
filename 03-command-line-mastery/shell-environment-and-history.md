# Shell Environment, Aliases, and Command History 🖥️⚡

Customizing your shell environment and mastering command history are two of the fastest ways to level up your Linux productivity. This guide covers how Bash initializes your session, how aliases and environment variables work under the hood, and how to recall or edit commands rapidly from the keyboard.

---

## User Startup Files

When you start a Bash session, it reads one or more startup files to configure your environment before handing you the prompt:
* **Global Settings (`/etc`):** Files like `/etc/profile` and `/etc/bash.bashrc` define system-wide defaults for **all** users.
* **User Settings (`~/`):** Hidden initialization files in your home directory override or extend those global settings just for your account.

**What Startup Files Configure:**
* Customizing the terminal prompt (`PS1`)
* Defining command-line shortcuts (`alias`)
* Setting the default text editor (`$EDITOR`, `$VISUAL`)
* Updating `$PATH` so Linux knows where to find your scripts and tools

### Order of Startup Files (Login vs. Non-Login Shells)
![Startup Files](../assets/order-of-startup-files.png)

Which files Bash reads depends on whether you are performing a **full system login** or simply opening a **new terminal window/tab**.

**A. Login Shell (First System Login / SSH):**
Bash reads `/etc/profile` first, then searches your home directory (`~/`) for these files **in this exact order**:
1. `~/.bash_profile`
2. `~/.bash_login`
3. `~/.profile`

> ⚠️ **First-Match Rule:**
> Bash evaluates **whichever file it finds first and completely ignores the rest**. For example, if `~/.bash_profile` exists, `~/.bash_login` and `~/.profile` are skipped. *(Modern Ubuntu/Debian systems typically use only `~/.profile` by default.)*

**B. Interactive Non-Login Shell (New Terminal Window / Tab):**
Opening a new terminal window inside your desktop does **not** trigger a full login. Instead, Bash only reads:
* **`~/.bashrc`**

*(Note: Most distributions include a small snippet inside `~/.profile` that automatically loads `~/.bashrc` so your settings stay consistent in both login and non-login shells.)*

| File | When It Runs | Best Used For |
| :--- | :--- | :--- |
| **`~/.profile`** (or `~/.bash_profile`) | Runs **only once** when you first log into your system/desktop. | Environment variables (`PATH`, `EDITOR`), one-time login tasks. |
| **`~/.bashrc`** | Runs **every single time** you open a new terminal window or tab. | Aliases, custom prompt colors, shell functions, auto-running tools like `fastfetch`. |

---

## Aliases (`alias` & `unalias`)
![Aliases](../assets/aliases.png)

Aliases let you create short nicknames for long commands or change the default flags of existing commands.

### Under the Hood: How `~/.bashrc` Remembers Aliases
Think of `~/.bashrc` as a **setup checklist** that Bash reads once when the terminal opens:
1. When Bash sees `alias ll='ls -alF'`, it stores the mapping `ll → ls -alF` inside **Bash's internal lookup table in RAM**.
2. Later, when you type `ll`, Bash checks its in-memory lookup table first, swaps `ll` for `ls -alF`, and runs it—without re-reading `~/.bashrc`.
3. When you close the terminal, that `bash` process exits and its RAM is cleared. That is why temporary aliases typed directly in the terminal disappear when you close the tab.

### Syntax Rules & Practical Examples
* **No spaces around `=`:** Write `alias name='command'`, never `name = 'command'`.
* **Wrap commands with spaces in quotes:** Use single (`'...'`) or double (`"..."`) quotes.

```bash
# Create temporary aliases (live in RAM until terminal closes)
$ alias update='sudo apt update && sudo apt upgrade'
$ alias ll='ls -alF'
$ alias gs='git status'

# List all aliases currently loaded in RAM
$ alias

# Check how Bash translates a command before running it
$ type ll
ll is aliased to `ls -alF'

# Remove an alias from the current session
$ unalias update
```

### Making Aliases Permanent & Reloading
Add your aliases to `~/.bashrc`, then reload the file into your current terminal's RAM using `source` (or `.`):

```Bash
$ nano ~/.bashrc
$ source ~/.bashrc
# Shorthand equivalent: $ . ~/.bashrc
```

> **💡 SysAdmin Pro-Tip: Bypassing an Alias Once**
> 
> If you have an alias like `alias rm='rm -i'` or `alias ls='ls --color=auto'` and want to run the original, un-aliased command just once, put a backslash (`\`) in front of it:
> ```Bash
> $ \ls
> ```

---

## Environment Variables
Environment variables are named strings that store configuration values used by your shell, utilities, and applications.

### Viewing Environment Variables
* **`env` (or `printenv`):** Lists all **exported** environment variables available to child processes.
* **`export` (or `export -p`):** Lists all exported variables in reusable shell format.
* **`set`:** Lists everything—environment variables, local shell variables, and shell functions.

### Setting, Exporting, and Deleting Variables
By default, a variable created in your terminal is local to that shell. Child processes (sub-shells) will not inherit it unless you `export` it.
| Task | Command |
| :--- | :--- |
| Print a variable's value |` echo $SHELL` |
| Export a variable for this session | `export VARIABLE=value` |
| Make a variable permanent | Add `export VARIABLE=value` to `~/.bashrc`, then run source `~/.bashrc`. |
| Delete a variable | `unset VARIABLE` |

#### One-Shot Environment Variables:
Pass temporary variables to just **one command** without affecting the rest of your shell:
```Bash
$ SDIRS="s_0*" KROOT=/lib/modules/$(uname -r)/build make modules_install
```

## Key Built-In Variables
### `HOME`

Stores the full path to your home directory. `cd`, `cd ~`, and `cd $HOME` are all equivalent.

```Bash
$ echo $HOME
/home/student
$ cd /usr/bin
$ pwd
/usr/bin
$ cd $HOME
$ pwd
/home/student
```
![HOME](../assets/HOME-variable-commands.png)

### `PATH`

An ordered, colon-separated (`:`) list of directories Linux scans from left to right whenever you type a command.

```Bash
# Add your personal scripts folder to the front of PATH
$ export PATH="$HOME/bin:$PATH"
$ echo $PATH
/home/student/bin:/usr/local/bin:/usr/bin:/bin

# Check which directory in PATH a command is pulled from
$ which ls
/usr/bin/ls
```
![PATH](../assets/PATH-variable.png)

> **⚠️ Security Warning (Null Entries in `PATH`):**
> An empty entry (`:path1` or `path1::path2`) or `.` in PATH means the current working directory. Avoid this (especially for `root`)—if you `cd`into `/tmp` and type `ls`, Linux could accidentally run a malicious script named `ls` sitting in `/tmp` instead of `/usr/bin/ls`.

### `SHELL`

Stores the full path to your default command shell:

```Bash
$ echo $SHELL
/bin/bash
```

### `PS1` (Customizing Your Prompt)

**PS1 (Prompt Statement 1)** controls how your command-line prompt looks. Always wrap escape codes in single quotes (`'...'`) so Bash evaluates them dynamically on every new prompt.

| Escape Code | Meaning |
| :--- | :--- |
| `\u` | Current username |
| `\h` | Hostname (up to the first `.`) |
| `\w` | Current working directory (`~` for `$HOME`) |
| `\!` | History number of the current command |
| `\d` | Current date (e.g., `Sun Dec 06`) |

```Bash
# 1. Always back up your original prompt first
$ OLD_PS1=$PS1

# 2. Test a new prompt format
$ export PS1='[\d] \u@\h:\w (\!)$ '

# 3. Restore your original prompt anytime
$ PS1=$OLD_PS1
```
![PS1](../assets/PS1-variable.png)

---

## Command History `(history`)
Bash tracks previously entered commands in a history buffer and saves them to `~/.bash_history` when your terminal session closes.

```Bash
$ history        # Show full numbered history
$ history 10     # Show only the last 10 commands
```
![History](../assets/previous-commands.png)

> **📝 Multi-Terminal Note:**
> 
> If you have multiple terminal windows open, each session keeps its history in RAM and only writes it to `~/.bash_history` when that session exits.

### History Environment Variables
| Variable | Description |
| :--- | :--- |
| `HISTFILE` | File path where history is saved (default: `~/.bash_history`). |
| `HISTFILESIZE` | Max lines saved on disk in `~/.bash_history`. |
| `HISTSIZE` | Max commands kept in memory for the current session. |
| `HISTCONTROL` | Controls storage: `ignoredups` (skip consecutive duplicates), `ignorespac`e (skip commands starting with a space), or `ignoreboth`. |
| `HISTIGNORE` | Colon-separated list of commands to never save to history. |

![History Variables](../assets/history-environment-variables.png)

#### Recommended `~/.bashrc` History Config:
```Bash
export HISTSIZE=5000
export HISTFILESIZE=10000
export HISTCONTROL=ignoreboth
export HISTIGNORE="ls:pwd:clear:exit"
```
*(With `ignorespace` enabled, typing a single space before a command—like  `export API_KEY=secret—keeps` it out of your history.)*

### Searching & Re-Running Previous Commands
Reverse Intelligent Search (`CTRL-R`)
Press `CTRL-R` and start typing any part of a previous command to search backward live:

```Bash
$ ^R
(reverse-i-search)`s': sleep 1000
```
* Press `CTRL-R` again to cycle to older matches.
* Press `Enter` to run immediately, or Right Arrow / `Esc` to edit it first.
* Press `CTRL-G` (or `CTRL-C`) to cancel.

### History Substitutions (`!`)
| Syntax | Action |
| :--- | :--- |
| `!!` | Re-run the exact previous command (""bang-bang""). |
| `!$` | Insert the last argument of the previous command. | 
| `!n` | Run command number n from `history`. |
| `!string` | Run the most recent command starting with `string`. |

```Bash
# 1. Re-run command #1 or the last command starting with "sl"
$ !1
$ !sl

# 2. Reuse the last argument of the previous command
$ ls -l /bin /etc /var
$cd !$                   # Expands to: cd /var

# 3. The classic Linux lifesaver: forgot sudo?
$ apt update
E: Could not open lock file - open (13: Permission denied)
$ sudo !!                 # Expands to: sudo apt update
```

---

## Essential Terminal Keyboard Shortcuts ⌨
These shortcuts work across Bash and most CLI tools (**case does not matter**):
| Shortcut | Action |
| :--- | :--- |
| `CTRL-A` / `CTRL-E` | Jump to the beginning (`A`) or end (`E`) of the line. |
| `CTRL-W` | Delete the word before the cursor. |
| `CTRL-U` | Delete everything from the beginning of the line to the cursor. |
| `CTRL-L` | Clear the screen (like `clear`, but keeps your current typed line). |
| `CTRL-S` / `CTRL-Q` | Freeze (`S`) or unfreeze (`Q`) terminal output. |
| `CTRL-C` / `CTRL-Z` | Kill (`C`) or suspend (`Z`) the current foreground process. |
| `CTRL-D` | Exit the current shell (sends End-of-File / EOF). |
| `CTRL-H` | Acts as Backspace. |
| `Tab` | Auto-complete files, directories, and commands. |

> **🛡️ SysAdmin Pro-Tip (The "Frozen Terminal" Rescue):**
> 
> If your terminal ever suddenly freezes and stops showing what you type, you probably hit `CTRL-S` by mistake. Press `CTRL-Q` to unfreeze it instantly!
