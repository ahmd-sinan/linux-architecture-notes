# File Permissions and Ownership 🔐

In Linux and other UNIX-based operating systems, every file and directory is protected by strict ownership and permission rules. Understanding how to read and modify these rules is essential for keeping servers secure and preventing unauthorized access.

---

## File Ownership Overview

Every file and directory is associated with three distinct entities:
- **User (Owner):** The individual account that owns the file.
- **Group:** A collection of users who share access rights to the file.
- **Others (World):** Everyone else on the system who is neither the owner nor a member of the file's group.

### Core Ownership & Permission Utilities
| Command | Usage |
| :--- | :--- |
| **`chown`** | Changes **user** ownership of a file or directory (and optionally the group too). |
| **`chgrp`** | Changes **group** ownership only. |
| **`chmod`** | Changes **permissions** (`r`, `w`, `x`) separately for owner, group, and others. |

---

## File Permission Modes & `chmod`

Every file and directory has three basic permission types. Notice that they behave slightly differently for **files** versus **directories**:

| Permission | On a Regular File | On a Directory |
| :--- | :--- | :--- |
| **`r` (Read)** | View or read the file's contents. | List the filenames inside the directory (`ls`). |
| **`w` (Write)** | Modify or edit the file's contents. | Create, rename, or delete files inside the directory. |
| **`x` (Execute)** | Run the file as a program or script. | Enter (`cd` into) the directory and access files inside it. |

These three permissions are arranged into **three groups of three** (9 bits total):

```text
  rwx   :   rwx   :   rwx
   u         g         o
(owner)   (group)   (others)
```

*(Note: In `ls -l` output, the very first character before these 9 bits shows the file type: `-` for a regular file, `d` for a directory, and `l` for a symbolic link.)*

### How to Read Permission Strings (`1 + 3 + 3 + 3`)
In `ls -l` output, there are **zero spaces** between the file type and the three permission groups. To read any 10-character permission string easily, mentally slice it into **`1 + 3 + 3 + 3`**:

```text
  -   |  rwx  |  r--  |  r-x
type  |   u   |   g   |   o
```

**Examples:**
- **`-rw-r--r--`** → Slice as `- | rw- | r-- | r--` → `rw` for user, `r` for group, `r` for others.
- **`-rwxr--r-x`** → Slice as `- | rwx | r-- | r-x` → `rwx` for user, `r` for group, `rx` for others. *(It only looks like `rwxr` at first glance because the 4th character—the second `r`—actually starts the group slot right next to the user's `x` with no gap!)*

**Why Some Parts Have Two Dashes (`--`):**
Each of the 3 blocks (`u`, `g`, `o`) always reserves **3 fixed slots** in the exact order `r w x`. If a permission is **OFF**, Linux prints `-` as a placeholder so the columns stay aligned:
- **`r--`** → Read ON, Write OFF, Execute OFF *(that is why two dashes `--` appear together)*
- **`rw-`** → Read ON, Write ON, Execute OFF
- **`r-x`** → Read ON, Write OFF, Execute ON
- **`---`** → None allowed (all 3 OFF)

### Method 1: Symbolic Notation (`u`, `g`, `o`, `a`)
You can add (`+`), remove (`-`), or set exact (`=`) permissions using letters:
- `u` = user (owner)
- `g` = group
- `o` = other (world)
- `a` = all (`u`, `g`, and `o` combined)

**Example: Give owner & others execute (`+x`), and remove group write (`-w`):**
```bash
$ ls -l somefile
-rw-rw-r-- 1 student student 1601 Mar 9 15:04 somefile

$ chmod uo+x,g-w somefile

$ ls -l somefile
-rwxr--r-x 1 student student 1601 Mar 9 15:04 somefile
```

### Method 2: Numeric (Octal) Shorthand
Symbolic syntax can be tedious when setting all permissions at once. SysAdmins commonly use **octal (numeric) notation**, where a single digit represents all three bits for an entity by adding:
- `4` = Read (`r`)
- `2` = Write (`w`)
- `1` = Execute (`x`)
- `0` = No permission (`-`)

| Digit | Math | Permissions | Meaning |
| :--- | :--- | :--- | :--- |
| `7` | `4 + 2 + 1` | `rwx` | Read, Write, Execute |
| `6` | `4 + 2 + 0` | `rw-` | Read, Write |
| `5` | `4 + 0 + 1` | `r-x` | Read, Execute |
| `4` | `4 + 0 + 0` | `r--` | Read only |
| `0` | `0 + 0 + 0` | `---` | No access |

You pass **three digits** to `chmod` (one each for `u`, `g`, and `o`):

![chmod](../assets/chmod.png)

**Reading Every `ls -l somefile` Line in Slices (`1 | 3 | 3 | 3`):**

| Command Run | Raw Output | Type | User (`u`) | Group (`g`) | Others (`o`) | Octal |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `touch somefile` | `-rw-r--r--` | `-` (file) | `rw-` | `r--` | `r--` | `644` |
| `chmod uo+x,g-w somefile` | `-rwxr--r-x` | `-` (file) | `rwx` | `r--` | `r-x` | `745` |
| `chmod 755 somefile` | `-rwxr-xr-x` | `-` (file) | `rwx` | `r-x` | `r-x` | `755` |

### Common Industry Permission Presets
| Mode | Symbolic | Common Use Case |
| :--- | :--- | :--- |
| `755` | `rwxr-xr-x` | Standard for **directories** and **executable scripts** (owner can edit/run; everyone else can read/run). |
| `644` | `rw-r--r--` | Standard for **regular text/config files** (owner can edit; everyone else can read). |
| `700` | `rwx------` | Private directories or personal scripts (owner only). |
| `600` | `rw-------` | Highly sensitive files like **SSH private keys** (`~/.ssh/id_rsa`) or `.env` secrets. |
| `777` | `rwxrwxrwx` | **Avoid in production!** Gives every user on the system full read, write, and execute access. |

---

## Changing File Ownership (`chown`)
Only the superuser (`sudo/root`) can transfer file ownership to another user. You can change just the owner (`chown user file`), or change **both owner and group at the same time** using a colon (`chown user:group file`).

### Practical `chown` Walkthrough
![chown](../assets/chown.png)

```bash
# 1. Create two empty files (owned by current user 'coop' and group 'coop')
$ touch file1 file2
$ ls -l file?
-rw-rw-r-- 1 coop coop 0 Jan  5 11:48 file1
-rw-rw-r-- 1 coop coop 0 Jan  5 11:48 file2

# 2. Change ONLY the user owner of file2 to root (requires sudo)
$ sudo chown root file2
$ ls -l file?
-rw-rw-r-- 1 coop coop 0 Jan  5 11:48 file1
-rw-rw-r-- 1 root coop 0 Jan  5 11:48 file2

# 3. Change BOTH owner and group of file1 & file2 to root:root
$ sudo chown root:root file?
$ ls -l file?
-rw-rw-r-- 1 root root 0 Jan  5 11:48 file1
-rw-rw-r-- 1 root root 0 Jan  5 11:48 file2

# 4. Attempt to delete as normal user (fails — only root can remove them now!)
$ rm file?
rm: remove write-protected regular empty file 'file1'? y
rm: cannot remove 'file1': Operation not permitted
rm: remove write-protected regular empty file 'file2'? y
rm: cannot remove 'file2': Operation not permitted

# 5. Delete using sudo
$ sudo rm file?
```

---

## Changing Group Ownership (`chgrp`)
Use `chgrp` when you only want to change the **group** associated with a file or directory, leaving the user owner untouched.

### Practical `chgrp` Walkthrough
![chgrp](../assets/chgrp.png)

```bash
# 1. Create file1 (owned by user 'coop', group 'coop')
$ touch file1
$ ls -l file1
-rw-rw-r-- 1 coop coop 0 Jan  5 12:00 file1

# 2. Change the group ownership to 'bin'
$ sudo chgrp bin file1
$ ls -l file1
-rw-rw-r-- 1 coop bin 0 Jan  5 12:00 file1

# 3. Remove file1 (succeeds without sudo because 'coop' is still the file owner!)
$ rm file1
rm: remove regular empty file 'file1'? y
```

---

## Default Permissions (`umask`) & SysAdmin Pro-Tips 
### Default Permissions with `umask`
When you create a new file or directory, Linux uses your `umask` (User File-Creation Mode Mask) to automatically subtract permissions from the system base (`666` for files, `777` for directories).

- A standard `umask` of `022` subtracts write permission from group and others:
  - New files get `666 - 022 = 644` (`rw-r--r--`)
  - New directories get `777 - 022 = 755` (`rwxr-xr-x`)
```bash
# View your current umask
$ umask
0022
```

#### Everyday SysAdmin Shortcuts
- **Recursive Changes (`-R`):** Apply permission or ownership changes to an entire directory and every file and subfolder inside it:
```bash
# Change owner and group of an entire web directory
$ sudo chown -R www-data:www-data /var/www/myapp/

# Give a group read/write access to a shared project folder
$ chmod -R g+rw /srv/shared_project/
```

- **Quickly Make a Script Executable:** Instead of calculating octal numbers, just run:
```bash
$ chmod +x backup.sh
```