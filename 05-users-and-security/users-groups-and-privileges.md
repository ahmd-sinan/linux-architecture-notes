# Users, Groups, and Privileges 👥🛡️

Linux is a multi-user operating system, meaning multiple people and background services can operate on the same machine simultaneously (locally or over SSH). Managing user accounts, group memberships, and administrative privileges securely is one of the most important responsibilities of a Linux system administrator.

---

## Identifying Active Users (`whoami`, `who`, `id`)

Before making changes on a multi-user server, you often need to check who you are logged in as and who else is currently on the machine.

![identify user](../assets/identify-user.png)

* **`whoami`**: Prints the exact username of the current active user.
* **`who`**: Lists all users currently logged into the system, along with their terminal (`TTY`) and login time.
* **`who -a`**: Displays detailed session info, including system boot time, runlevel, and dead processes.
* **`id`**: Prints your numeric User ID (`UID`), primary Group ID (`GID`), and all group memberships.

### Practical Examples
```bash
$ whoami
student

$ who
student  tty2         2026-12-03 09:15 (tty2)
admin    pts/0        2026-12-03 10:02 (192.168.1.45)

$ who -a
           system boot  2026-12-03 09:14
           run-level 5  2026-12-03 09:14
student  + tty2         2026-12-03 09:15 01:12        1420 (tty2)
admin    + pts/0        2026-12-03 10:02   .          3891 (192.168.1.45)

# Check your own UID/GID and groups (or pass a username like 'id john')
$ id
uid=1002(bjmoose) gid=1002(bjmoose) groups=106(fuse),1002(bjmoose)
```

---

## Basics of Users and Groups
Internally, the Linux kernel does not track usernames—it tracks unique integer **User IDs (`UID`)** and **Group IDs (`GID`)**:
| UID Range | Account Type | Examples |
| :--- | :--- | :--- |
| `0 `| Superuser (root) | "Full, unrestricted system control." | 
| `1 – 999` | System / Service Accounts | "Background daemons like www-data, sshd, systemd-network." |
| `1000+` | Standard Human Users | Regular login accounts created for people. |

**Groups** are collections of accounts with shared permissions, allowing admins to grant access to files, directories, and devices to multiple users at once:
* **Primary (Default) Group:** Every user belongs to one primary group (usually matching their username and UID).
* **Supplementary (Secondary) Groups:** Users can belong to additional groups (such as `sudo`, `docker`, or `adm`) to gain extra permissions.

### Where Account Info Lives
Numeric IDs are mapped to human-readable names in three core system files:

* **`/etc/passwd` (User Account Metadata — Readable by all users)**
```Plaintext
john:x:1002:1002:John Garfield:/home/john:/bin/bash
```

| Field | Value | Meaning |
| :--- | :--- | :--- |
| 1. Username | `john` | Login name |
| 2. Password | `x` | Placeholder (actual encrypted password hash lives in `/etc/shadow`) |
| 3. UID | `1002` | Unique User ID |
| 4. GID | `1002` | Primary Group ID |
| 5. GECOS | `John Garfield` | Full name / comment |
| 6. Home Dir | `/home/john` | Path to user's home directory |
| 7. Shell | `/bin/bash` | Default login shell |

* **`/etc/shadow` (Encrypted Passwords — Readable by root only)**

Stores the actual hashed passwords and password expiration policies securely, away from regular users.

* **`/etc/group` (Group Memberships)**
```Plaintext
john:x:1002:
developers:x:1005:john,sarah
```
*(Format: `group_name : password_placeholder : GID : comma_separated_members`)*

![Groups](../assets/basics-of-groups.png)


---

## Managing User Accounts (`useradd`, `passwd`, `userdel`)
Only `root` (or a user with `sudo`) can add, modify, or remove user accounts.

### Adding a New User (`useradd`)
```Bash
$ sudo useradd bjmoose
```
By default, this sets the home directory to `/home/bjmoose`, populates it with starter template files copied from `/etc/skel` (like `.bashrc` and `.profile`), sets the default shell, and appends a new entry to `/etc/passwd`.

> **💡 SysAdmin Pro-Tip (Ubuntu/Debian & Passwords):**
>
> On Ubuntu/Debian, `useradd` does not always create the home directory unless you pass `-m`, and the new account remains locked until you assign a password with `passwd`:
> ```Bash
> $ sudo useradd -m -s /bin/bash bjmoose
> $ sudo passwd bjmoose
> ```

### Removing a User (`userdel`)
```Bash
# 1. Remove the account, but KEEP /home/bjmoose (useful for temporary inactivation or archiving files)
$ sudo userdel bjmoose

# 2. Completely remove the account AND delete their home directory and mail spool (-r)
$ sudo userdel -r bjmoose
```

---

## Managing Groups (`groupadd`,` usermod`, `groupmod`, `gpasswd`)
Group management commands directly update `/etc/group`.

### Creating & Deleting Groups
```Bash
# Create a new group
$ sudo groupadd anewgroup

# Delete an existing group
$ sudo groupdel anewgroup
```

### Adding a User to a Group (`usermod -aG`)
![Add Groups](../assets/add-and-remove-groups.png)

First, check which groups the user currently belongs to, then append the new group using `-a `(append) and `-G` (supplementary groups):
```Bash
$ groups rjsquirrel
rjsquirrel : rjsquirrel

$ sudo usermod -aG anewgroup rjsquirrel

$ groups rjsquirrel
rjsquirrel : rjsquirrel anewgroup
```

> **⚠️ CRITICAL WARNING: Never Forget `-a`!**
>
> If you run `usermod -G anewgroup rjsquirrel` without `-a`, Linux will overwrite the user's supplementary group list—removing them from every other group they belonged to (including `sudo`!). Always use `-aG` when adding a user to a group.

![Add user to Groups](../assets/adding-users-to-group.png)

### Modifying Group Properties (`groupmod`)
```Bash
# Rename 'anewgroup' to 'devops'
$ sudo groupmod -n devops anewgroup

# Change the numeric GID of 'devops' to 2000
$ sudo groupmod -g 2000 devops
```

### Removing a User from a Group
Using `usermod -G` requires retyping every group you want the user to keep (omitting the one to remove):

```Bash
$ sudo usermod -G rjsquirrel rjsquirrel
```

> **💡 Safer Alternative (`gpasswd -d`):**
>
> Cleanly remove a user from a single group without touching their other memberships:
> ```Bash
> $ sudo gpasswd -d rjsquirrel anewgroup
> ```

---

## The `root` Account & Privilege Escalation (`su` vs. `sudo`)
![root Account](../assets/root-account.png)

The `root` account (the **superuser**) has unrestricted, total control over the entire system.

* Granting full `root` access is rarely justified—external attackers constantly try to escalate privileges to `root`.
* Instead of sharing the `root` password, use `sudo` to grant limited administrative privileges temporarily and only for specific commands.

![root and sudo](../assets/elevating-to-root-account.png)

### `su` vs. `sudo` Comparison
| Feature | `su` (Switch / Substitute User) | `sudo` (Superuser Do) |
| :--- | :--- | :--- |
| How it works | Launches a brand-new shell running as another user (defaults to `root`) until you `exit`. | "Runs just one command with elevated privileges, then immediately drops back to your normal user." |
| Password needed | "The target user's password (e.g., the `root` password)." | Your own user password. |
| Security & Risk | High risk — easy to forget you are `root` and break the system; requires sharing the root password. | "Preferred & Safer — granular permissions |  logged in system logs, no need to share the `root` password." |
| Default Setup | Available if a `root` password is set. | Must be enabled per-user (Ubuntu enables it by default for the initial user). |

#### Practical Examples
```Bash
# Switch to a root shell (prompts for the root password)
$ su
# Use 'su -' to also load root's environment variables and home directory

# Run a single command as root (prompts for YOUR password)
$ sudo apt update

# Start an interactive root login shell using your own sudo privileges
$ sudo -i

# Switch to another standard user
$ su - john
```

### Where `sudo` Configuration Lives
* `/etc/sudoers` — The main `sudo` rules file.
* `/etc/sudoers.d/` — Directory for modular drop-in rule files.

> **🛡️ SysAdmin Golden Rule (`visudo`):**
> 
> Never edit `/etc/sudoers` directly with `nano` or `vim`. A single syntax typo can break `sudo` for everyone and lock you out of administrative access. Always run `sudo visudo`, which validates your syntax before saving.
