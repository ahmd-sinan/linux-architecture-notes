# Process Management and System Monitoring ⚙️

A process is an instance of one or more related tasks (called threads) executing on your computer. It is important to understand that a process is not the exact same thing as a program or a command: a single command can actually launch several processes at once. Some run independently of one another; others are related and work closely together.

Processes consume system resources: memory, CPU cycles, and peripheral devices (network cards, hard drives, displays). The operating system—specifically the kernel at its core—manages these resources, ensuring each process gets a fair share while keeping the system running smoothly.

---

## 1. Process Fundamentals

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
| **Parent Process ID (PPID)** | The process that started this one. If the parent exits before the child, the orphaned child is "adopted"—normally by PID 1 (`init`/`systemd`), so its PPID becomes `1`. *(Note: Certain supervisor programs can register to adopt their own orphaned descendants instead, but PID 1 is the default.)* |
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

#### Terminating a Process (`kill`)
Sooner or later, an application will stop responding. To get rid of it, you use the `kill` command. The name `kill` is historical and slightly misleading: the command actually sends signals to a process, not just a termination order.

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

## 2. User and Group IDs (UID & GID)
Multiple people can use a Linux system at the same time, and each can run multiple processes. The operating system uses internal ID numbers to track ownership and access rights.

* **Real User ID (RUID):** Identifies the actual, logged-in user who started the process.
* **Effective User ID (EUID):** Determines the actual access rights and permissions the process has while it is running (this may or may not match the RUID).

> **Example: The `passwd` Command**
> When an ordinary (unprivileged) user runs `passwd` to change their password, the process still uses their RUID to record who ran it. However, it runs with an EUID of `root` (`0`). This temporary privilege escalation is required so the command can write to the protected `/etc/shadow` file where passwords are stored.

> **Takeaway:** The RUID identifies who you are, while the EUID determines what the process is allowed to do.

* **Group IDs (GID):** Users can also be organized into groups. Each group has a Real Group ID (RGID), and the group's access rights are determined by the Effective Group ID (EGID). A user can belong to one or more groups.

### Checking Your IDs (`id`)
Most of the time, we just talk about the User ID (UID) and Group ID (GID). Check your own IDs and group memberships with `id`:

```Bash
$ id
uid=1000(student) gid=1000(student) groups=1000(student),27(sudo),4(adm)
```

## 3. Process Priorities and "Niceness"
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
* **Right-Click to Kill:** Right-click any unresponsive app and select End (**SIGTERM**) or Kill (**SIGKILL**).
* **Change Priority Visually:** Right-click a process and choose **Change Priority** to adjust niceness with a simple menu.

## 4. System Load Averages
System load measures how many tasks are actively using the CPU or waiting in line for their turn. More precisely, Linux load counts processes in three states:

* **Running:** Actively executing on a CPU core right now.
* **Runnable:** Ready to execute, waiting in the run queue for a CPU core.
* **Uninterruptible Sleep (`D` state):** Waiting for hardware resources (typically disk I/O or network storage) that cannot be safely interrupted.

The load average samples this score over the **last 1, 5, and 15 minutes**, letting you see whether activity is spiking right now or settling down.

### Viewing Load Averages
You can check load averages with `uptime`, `w`, or `top`:

```Bash
$ uptime
 20:43:10 up 10 days,  4:22,  2 users,  load average: 0.45, 0.17, 0.12
```
* **`0.45`:** Average load over the last **1 minute**.
* **`0.17`:** Average load over the last **5 minutes**.
* **`0.12`:** Average load over the last **15 minutes**.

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