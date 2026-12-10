# Process Management and System Monitoring ⚙️

A process is an instance of one or more related tasks (called threads) executing on your computer. It is important to understand that a process is not the exact same thing as a program or a command: a single command can actually launch several processes at once. Some run independently of one another; others are related and work closely together.

Processes consume system resources: memory, CPU cycles, and peripheral devices (network cards, hard drives, displays). The operating system—specifically the kernel at its core—manages these resources, ensuring each process gets a fair share while keeping the system running smoothly.

---

## Process Fundamentals

### Process Types
Processes come in a few different types depending on the job they do. A terminal window is itself a process (one kind of command shell) that runs interactively, but programs can also be detached to run in the background.

| Process Type | Description | Examples |
| :--- | :--- | :--- |
| **Interactive** | Started by a user, either at the command line or through a graphical interface like an icon or menu. | `bash`, `firefox`, `top`, `Slack`, `LibreOffice` |
| **Batch** | Automatic processes scheduled to run and then disconnected from the terminal. They are queued and handled on a first-in, first-out (FIFO) basis. | `updatedb`, `ldconfig`, log rotation scripts |
| **Daemons** | Background server processes that run continuously. Many launch at system startup and wait quietly until their service is needed. | `httpd`, `sshd`, `libvirtd`, `cupsd`, `systemd-resolved` |
| **Threads** | Lightweight processes that run under the umbrella of a main process, sharing its memory and resources but scheduled individually. A thread can end without ending the whole process, and a process can spawn new threads at any time. | `dconf-service`, `gnome-terminal-server` |
| **Kernel Threads** | Kernel tasks that users don't start, stop, or control directly. They handle low-level work like moving a task between CPUs or completing disk I/O. | `kthreadd`, `migration`, `ksoftirqd` |

### Process Identifiers (IDs)
At any given moment, multiple processes are running, and the operating system keeps track of them all by assigning unique identifiers. PIDs are usually handed out in ascending order as processes are created.

| ID Type | Description |
| :--- | :--- |
| **Process ID (PID)** | The process's unique ID number. |
| **Parent Process ID (PPID)** | The process that started this one. If the parent exits before the child, the orphaned child is "adopted"—normally by PID 1 (`init/systemd`), so its PPID becomes `1`. *(Note: Certain supervisor programs can register to adopt their own orphaned descendants instead, but PID 1 is the default.)* |
| **Thread ID (TID)** | The thread's ID number. For a single-threaded process, this is the same as the PID. In a multi-threaded process, every thread shares the same PID but has its own unique TID. |

### Process Scheduling and States
A critical kernel function called the **scheduler** constantly shifts processes on and off the CPU, sharing time according to each process's priority, how much time it needs, and how much it has already had.

![Process Scheduling](../assets/process-scheduling.png)

* **Running / Runnable (`R`):** The process is actively executing on a CPU or ready and waiting its turn on a run queue.
* **Sleeping (`S` / `D`):** The process is waiting for something to happen (like user input or disk data) before it can continue. It sits in a wait queue.
* **Zombie (`Z`):** Occasionally, a child process finishes, but its parent hasn't yet checked on it to collect its exit status. It is not truly alive, but still appears in the process list until the parent cleans it up.

**Viewing Process States:**
```bash
$ ps -eo pid,ppid,stat,comm
```

**Sample Output:**

```Plaintext
  PID  PPID STAT COMMAND
    1     0 Ss   systemd
  842     1 Ss   sshd
 1290  1187 R+   ps
 1305  1187 S    sleep
```
*(Note: The extra lowercase letters and symbols in the `STAT` column provide more detail. For example, `s` means it is a session leader, and `+` means it is running in the foreground.)*

### Terminating a Process (`kill`)
Sooner or later, an application will stop responding. To get rid of it, you use the `kill` command. The name `kill` is historical and slightly misleading: the command actually sends signals to a process, not just a termination order.

![Process Terminating](../assets/process-terminating.png)

#### Step 1: Find the PID
Use `pgrep` to search for the process by name:

```Bash
$ pgrep firefox
4820
```

#### Step 2: Send the Kill Signal
To forcefully stop the process immediately without waiting for it to clean up, send signal `9` (`SIGKILL`). Both commands below do the exact same thing:

```Bash
$ kill -9 4820
$ kill -SIGKILL 4820
```
>💡 **SysAdmin Pro-Tip: `SIGTERM` vs. `SIGKILL`**
> Force-killing a process with `-9` (`SIGKILL`) can cause data corruption because the program is instantly destroyed without a chance to save files.

> Always try standard termination first by running `kill 4820` (which defaults to `-15` or `SIGTERM`). This politely asks the process to save its data and shut down. Only use `-9` if the process completely refuses to close.

--- 

## Process Ownership (RUID vs. EUID)
Multiple people can use a Linux system at the same time, and each can run multiple processes. The operating system uses internal ID numbers to track ownership and access rights.

![UID and GID](../assets/user-id-and-user-group-id.png)

### User ID
* **Real User ID (RUID):** Identifies the actual, logged-in user who started the process.
* **Effective User ID (EUID):** Determines the actual access rights and permissions the process has while it is running (this may or may not match the RUID).

> **Example: The `passwd` Command -**
> When an ordinary (unprivileged) user runs `passwd` to change their password, the process still uses their RUID to record who ran it. However, it runs with an EUID of `root` (`0`). This temporary privilege escalation is required so the command can write to the protected `/etc/shadow` file where passwords are stored.

> **Takeaway:** The RUID identifies who you are, while the EUID determines what the process is allowed to do.

### Group IDs (GID)
Users can also be organized into groups. Each group has a **Real Group ID (RGID)**, and the group's access rights are determined by the **Effective Group ID (EGID)**. A user can belong to one or more groups.

### Checking Your IDs (`id`)
Most of the time, we just talk about the User ID (UID) and Group ID (GID). Check your own IDs and group memberships with `id`:

```Bash
$ id
uid=1000(student) gid=1000(student) groups=1000(student),27(sudo),4(adm)
```

---

## Process Priorities and "Niceness"
At any moment, many processes may be ready to run, but each CPU core (or hardware thread) can only execute one task at a time. Linux lets you adjust a process's scheduling priority to give critical tasks preferential access to CPU time.

Standard process priority is set using a value called **niceness**:

* Niceness ranges from **-20 (highest priority)** to **+19 (lowest priority)**.
* A process with a high nice value (e.g., `+15`) is "nice"—it steps aside and gladly yields CPU cycles to other programs.
* A process with a negative nice value (e.g., `-10`) is "selfish"—it demands higher access to CPU time.

> **The Rule of Thumb:**
> Lower numerical niceness = Higher CPU priority. (The "nicer" the process, the lower its priority.)

### Starting a Process with `nice`
By default, new processes start with a niceness of `0`. You can launch a process with a specific priority using `nice`. Regular users can only increase niceness (lower priority); setting a negative value requires `sudo`.
```Bash
# Launch a heavy background backup as a "nice" process (low priority)
$ nice -n 15 tar -zcvf backup.tar.gz /home/student/

# Launch a critical task with high CPU priority (requires sudo)
$ sudo nice -n -5 ./important-job
```

### Modifying Running Processes with `renice`
While `nice` is used when starting a command, `renice` changes the priority of a program that is **already running**.

```Bash
# General Syntax
$ renice <new_nice_value> -p <PID>
```

**Practical Examples:**
```Bash
# Lower the priority of a running script (PID 4820)
$ renice +10 -p 4820
4820 (process ID) old priority 0, new priority 10

# Boost the priority of a critical database (PID 1105)
$ sudo renice -10 -p 1105
1105 (process ID) old priority 0, new priority -10

# Change priority for every process owned by a specific user
$ sudo renice +5 -u student
```

### Real-Time Priorities
For highly time-sensitive background tasks (such as live audio processing or high-speed data capture), Linux supports real-time priorities. Real-time tasks take absolute precedence over all standard processes, regardless of their niceness values.

*(Note: Standard Linux distributions use "soft" real-time priorities, which differ from "hard" real-time systems used in pacemakers or avionics that mathematically guarantee strict, non-negotiable deadlines.)*

### Graphical Process Management (`gnome-system-monitor`)
On a graphical desktop (like Ubuntu's GNOME), you can use GNOME System Monitor—the graphical equivalent of Windows Task Manager:

```Bash
$ gnome-system-monitor &
```
* **Visual Tracking:** Sort running processes by CPU, Memory, or PID.
* **Right-Click to Kill:** Right-click any unresponsive app and select End (`SIGTERM`) or Kill (`SIGKILL`).
* **Change Priority Visually:** Right-click a process and choose **Change Priority** to adjust niceness with a simple menu.

---

## System Load Averages
System load measures how many tasks are actively using the CPU or waiting in line for their turn. More precisely, Linux load counts processes in three states:

* **Running:** Actively executing on a CPU core right now.
* **Runnable:** Ready to execute, waiting in the run queue for a CPU core.
* **Uninterruptible Sleep (`D` state):** Waiting for hardware resources (typically disk I/O or network storage) that cannot be safely interrupted.

The load average samples this score over the **last 1, 5, and 15 minutes**, letting you see whether activity is spiking right now or settling down.

### Viewing Load Averages

![Load Avg](../assets/load-average.png)

You can check load averages with `uptime`, `w`, or `top`:

```Bash
$ uptime
 20:43:10 up 10 days,  4:22,  2 users,  load average: 0.45, 0.17, 0.12
```
* **`0.45`:** Average load over the last **1 minute**.
* **`0.17`:** Average load over the last **5 minutes**.
* **`0.12`:** Average load over the last **15 minutes**.

![top](../assets/top.png)

### The Grocery Store Analogy (Single-Core System)
Think of a single CPU core as one checkout lane at a grocery store:

* **Load of `1.0` (Perfect Capacity):** The lane is 100% busy—one customer is being served, with nobody waiting.
* **Load under `1.0` (e.g., `0.5`):** The cashier is idle 50% of the time.
* **Load over `1.0` (e.g., `2.5`):** A line is forming—1 customer is being served, and 1.5 customers are stuck waiting. The CPU is overloaded.

### Multi-Core Math
Multiple CPU cores are like multiple checkout lanes. **To calculate true utilization, divide the load average by the number of CPU cores**.

* **Quad-Core Example:** On a 4-core CPU, a load of `4.00` means all 4 lanes are full (`4.00 ÷ 4 = 1.0`, or 100% utilization).
* **Overload Example:** A load of `6.00` on 4 cores means all 4 cores are busy and 2 processes are waiting in line (`6.00 ÷ 4 = 1.5`).

> **💡 SysAdmin Tip: Checking Core Count**
> Before panicking about a load average of `8.0`, run `nproc` to check your core count. If `nproc` returns 16, a load of `8.0` means the server is only at 50% capacity!

### The "Linux Quirk" (Disk I/O Wait)
Unlike many other UNIX systems, Linux includes uninterruptible sleepers (`D` state) in its load average. Because of this, a Linux server bogged down by heavy disk I/O (like a failing drive or massive database write) can show a huge load average (e.g., `20.0`) even when CPU usage is only 5%. The CPUs aren't busy, but the "checkout line" is backed up waiting on the slow disk.

---

## Job Control (Foreground & Background)

### Process vs. Job
* **Process:** Any running program on your entire Linux system (managed by the **Kernel**).
* **Job:** A command you started inside your current terminal window (managed by your **Shell**, like Bash).

| Feature | Process ⚙️ | Job 📋 |
| :--- | :--- | :--- |
| **Who manages it?** | The Linux Kernel | Your Shell (Bash/Zsh) |
| **ID number** | "PID (e.g., `4821`)" | "Job ID (e.g., `[1]`, `[2]`)" |
| **Scope** | Entire computer (all users & terminals) | Only your current terminal window |
| **Command to view** | `ps` or `top` | jobs |

*Note: One job can contain multiple processes! For example, `cat notes.txt | grep "linux" &` is 1 Job (`[1]`) to your shell, but 2 Processes (`cat and grep`) to the kernel.*

### Foreground Processes
When you run a foreground command, it takes total control of your terminal until it finishes:

* Your prompt (`$`) disappears—you cannot type another command.
* It owns your keyboard (`Ctrl+C` or `Ctrl+Z` goes directly to it).
* Once it finishes (or is killed), your prompt returns.

```Bash
$ sleep 5             # Freezes your terminal for 5 seconds
$ ping google.com     # Runs forever until you press Ctrl+C (kill) or Ctrl+Z (pause)
```

### Background Processes (`&`)
Appending `&` detaches a command from the shell so it runs quietly behind the scenes while your prompt stays free:

```Bash
$ updatedb &
[1] 4820
```
* `[1]` — The **Job ID** assigned by the shell.
* `4820` — The system-wide **PID**.

**More Background Examples:**

```Bash
# Run sleep in the background while keeping your prompt free
$ sleep 10 &
[1] 5432
$ ls

# Ping in the background and redirect output so it doesn't spam your screen
$ ping google.com > ping.log &
[2] 5499
```

> **Note on Priority:**
> Using `&` only detaches the job from the shell; it does not lower its CPU priority. To keep a heavy background job out of the way, combine it with `nice`:
> ```Bash
> $ nice updatedb &
> ```

### Controlling Active Jobs (`Ctrl+Z`, `Ctrl+C`, `bg`, `fg`)
| Shortcut / Command | Action |
| :--- | :--- |
| `Ctrl+Z` | Suspends (pauses) the job in memory. Stops CPU usage without terminating it. |
| `Ctrl+C` | Terminates (kills) the foreground job outright. |
| `bg` | Resumes a suspended job in the background. |
| `fg` | Brings a background or suspended job back to the foreground. |

**Complete Workflow Example:**

```Bash
$ sleep 500
^Z                        # Ctrl+Z suspends it
[1]+  Stopped                 sleep 500
$ bg %1                   # Resume job 1 in the background
[1]+ sleep 500 &
$ fg %1                   # Bring job 1 back to the foreground
sleep 500
```
*(Tip: If you only have one job, you can just type `bg` or `fg` without %1—it automatically targets the default job marked with `+`.)*

### Managing Jobs (`jobs`) & Session Dependency (`nohup`)
Use `jobs` to list active/suspended jobs in your current terminal, or `jobs -l` to include their PIDs:

```Bash
$ jobs -l
[1]- 4820 Running                 updatedb &
[2]+ 4855 Stopped                 sleep 500
```
Background jobs are strictly tied to the terminal session that started them—closing the terminal usually sends a hangup signal (`SIGHUP`) that terminates them.

> **🛡️ SysAdmin Pro-Tip (`nohup`):**
> To make a long-running job on a remote server survive even after you close your terminal or disconnect from SSH, launch it with nohup (no hangup):
> ```Bash
> $ nohup ./long-backup-script.sh &
> ```

---

## Listing Processes: `ps` and `pstree`
`ps` (Process Status) takes a **one-time snapshot** of running processes at the exact moment you run it. Because of UNIX history, `ps` supports two option styles:

* **System V Style:** Uses leading dashes (e.g., `ps -ef`).
* **BSD Style:** Uses no leading dashes (e.g., `ps aux`).

### System V Style (With Dashes)
Running `ps` alone shows only processes in your current shell:

```Bash
$ ps
  PID TTY          TIME CMD
 4102 pts/0    00:00:00 bash
 4231 pts/0    00:00:00 ps
```
* `ps -u <username>` — Shows all processes belonging to a specific user.
* `ps -ef` — Shows every process on the system in full-format detail.
* `ps -eLf` — Shows one line per thread (`-L`).

```Bash
$ ps -ef
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 09:14 ?        00:00:02 /sbin/init
root         842       1  0 09:14 ?        00:00:00 /usr/sbin/sshd -D
student     4102    4098  0 10:05 pts/0    00:00:00 bash
student     4231    4102  0 10:07 pts/0    00:00:00 ps -ef
```

| Column | Meaning |
| :--- | :--- |
| `UID` | Username/owner who started the process. |
| `PID `| Unique Process ID. |
| `PPID` | Parent Process ID. |
| `C` | Rough CPU utilization percentage. |
| `STIME` | Start time (or date) of the process. |
| `TTY` | Controlling terminal (? means a background daemon with no terminal). |
| `TIME` | Cumulative CPU time consumed so far. |
| `CMD` | Command and arguments that launched the process. |

### BSD Style (Without Dashes)
The most famous BSD-style command lists every process for every user with CPU and memory usage:

```Bash
$ ps aux
```

* `a`: Processes for all users.
* `u`: User/owner and resource usage (`%CPU`, `%MEM`, `VSZ`, `RSS`).
* `x`: Include processes not attached to a terminal (daemons).

*(Tip: Avoid typing `ps -aux` with a dash—that mixes System V and BSD styles. Use `ps aux` or `ps -ef` cleanly.)*

#### Custom Columns (`ps axo`):
```Bash
$ ps axo pid,ni,user,comm
```

### Real-World SysAdmin `ps` Tricks
```Bash
# 1. Find a specific running service
$ ps aux | grep sshd

# 2. Top 5 memory-hogging processes (header + 5 rows)
$ ps aux --sort=-%mem | head -n 6

# 3. Top 5 CPU-hogging processes
$ ps aux --sort=-%cpu | head -n 6
```
### The Process Tree (`pstree`)
While `ps` outputs a flat list, `pstree` displays processes as a visual tree showing parent-child relationships:

```Plaintext
systemd─┬─ModemManager───2*[{ModemManager}]
        ├─gnome-shell───{gnome-shell}
        ├─sshd───sshd───bash───pstree
        └─systemd───(sd-pam)
```
* `2*[...]`: Identical sibling processes collapsed together.
* `{...}`: Sub-threads running inside a parent process.

| Command | Description |
| :--- | :--- |
| `pstree -p` | Shows the PID next to every process name. |
| `pstree -u` | Highlights user transitions between parent and child. |
| `pstree <username>` | Shows only the process tree for a specific user. |
| `pstree -a` | Includes full command-line arguments. |

---

## Real-Time Monitoring: `top` and Modern Alternatives
`top` is the terminal equivalent of Task Manager or Activity Monitor—a live, sortable dashboard pre-installed on virtually every Linux server.

### Reading the Summary Area (Top 5 Lines)
```Plaintext
top - 14:32:07 up 3 days,  2:15,  2 users,  load average: 0.45, 0.17, 0.12
Tasks: 215 total,   1 running, 214 sleeping,   0 stopped,   0 zombie
%Cpu(s):  2.3 us,  0.7 sy,  0.0 ni, 96.8 id,  0.2 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   7842.5 total,   3120.8 free,   2450.1 used,   2271.6 buff/cache
MiB Swap:   2048.0 total,   2048.0 free,      0.0 used.   5045.9 avail Mem
```
* **Line 1 (Uptime & Load):** Current time, uptime, logged-in users, and 1-, 5-, and 15-minute load averages.
* **Line 2 (Tasks):** Total processes broken down by state (`running`, `sleeping`, `stopped`, `zombie`).
* **Line 3 (`%Cpu(s)`):**
  * **`us` (User):** User (non-kernel) processes.
  * **`sy` (System):** Kernel tasks.
  * **`ni` (Nice):** Processes running at a modified `nice` priority.
  * **`id` (Idle):** Idle CPU time.
  * **`wa` (I/O Wait):** Waiting on disk or network I/O (high `wa` = storage/network bottleneck).
  * **`hi` / `si`:** Hardware (`hi`) and software (`si`) interrupts.
  * **`st` (Steal):** Time "stolen" by the host hypervisor on a cloud VM.
* **Lines 4 & 5 (`MiB Mem` & `MiB Swap`):** Physical RAM and Swap usage. *(Warning: Heavy swapping drags down performance because disk is far slower than RAM.)*

### Reading the Process List
```Plaintext
    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   1892 student   20   0  982340 145820  78200 S   4.7   1.8   1:12.44 firefox
    842 root      20   0   72180   6420   5210 S   0.3   0.1   0:02.18 sshd
   4231 student   20   0   11260   3980   3120 R   0.3   0.0   0:00.05 top
```

| Column | Meaning |
| :--- | :--- |
| `PID` / `USER` | Process ID and owner. |
| PR` / `NI` | Priority and nice value. |
| `VIRT` / `RES` / SHR | "Virtual, physical (resident), and shared memory." |
| `S` | "Process state (`R`, `S`, `D`, `Z`)." |
| `%CPU` / %MEM | Percentage of CPU and memory used. |
| `TIME+ `| Total CPU time consumed. |
| `COMMAND` | Command that started the process. |

### Interactive Keys Inside `top` (Case-Sensitive)
| Key | Action |
| :--- | :--- |
| `h` or `?` | Display the help screen. |
| `P` | Sort by **CPU** usage (default). |
| `M` | Sort by **Memory** usage. |
| `T` | Sort by cumulative CPU time. |
| `1` | Toggle between overall CPU stats and per-core stats. |
| `t` / `m` | Show or hide the CPU/task (`t`) or memory (`m`) summary lines. |
| `d` | Change the refresh interval (in seconds). |
| `r` | Renice (change priority of) a process. |
| `k` | Kill (send a signal to) a process. | 
| `q` | **Quit** `top`. |

> **💡 Tip:** Memorize `P` (CPU) and `M` (Memory) first—they answer the two most common troubleshooting questions instantly.

### Useful `top` Launch Flags
```Bash
$ top -u student                  # Monitor only processes owned by student
$ top -d 1                        # Refresh every 1 second
$ top -p 1892,842                 # Monitor only specific PIDs
$ top -b -n 1 > snapshot.txt      # Batch mode: save 1 static snapshot to a file
```

### Modern Alternatives (`htop`, `atop`, `btop`)
These offer colorful interfaces, mouse support, and graphs. Install them via your package manager:

```Bash
$ sudo apt install htop        # Ubuntu / Debian
$ sudo dnf install htop        # Fedora / RHEL / CentOS Stream
$ sudo zypper install htop     # openSUSE
```

![htop](../assets/htop.png)

**`htop` Quick Tricks:**
* **`F5`:** Toggle Tree View (like `pstree`).
* **`F6`:** Choose sort column (`CPU%`, `MEM%`, `PID`).
* **`F9`:** Send a kill signal to the highlighted process.
* **`/`:** Search for a process by name.

![atop](../assets/atop.png)

**`atop` Quick Tricks:**
* **`d`:** Switch to Disk I/O view.
* **`m`:** Switch to Memory view.
* **`c`:** Show full command lines.
* **`g`:** Return to the default generic view.

![btop](../assets/btop.png)

**`btop` Quick Tricks:**
* **`Esc` → Options:** Swap color themes (Dracula, Gruvbox, Nord).
* **`p`:** Cycle through layout presets.
* **`f`:** Filter processes live as you type.
* **`t`:** Toggle tree view.

> **Why `top` Still Matters:** Despite how awesome `htop` and `btop` are, `top` is always pre-installed on virtually every Linux server and minimal container with zero setup required.
