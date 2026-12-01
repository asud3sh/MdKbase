# **Linux**

Linux is the operating-system foundation for much of modern software engineering: servers, cloud infrastructure, containers, networking, databases, embedded systems, and development environments.

This chapter moves from Linux fundamentals to professional system administration and engineering. It covers the kernel and userspace, filesystem hierarchy, processes, memory, permissions, networking, storage, shell environments, systemd, security, observability, performance, containers, and embedded Linux—with practical commands and examples.

The emphasis is on understanding Linux as both an operating system and an engineering platform, not merely memorizing terminal commands.

## **1. Linux fundamentals**

### **1.1 What is Linux?**

Strictly speaking, **Linux is the kernel**: the core software responsible for managing hardware resources and providing essential services to programs.

A complete Linux operating-system environment typically combines:

- **Linux kernel** — process scheduling, memory management, device drivers, networking, filesystems, and system calls.
- **C library** — provides standard interfaces between applications and kernel system calls, commonly glibc or musl.
- **System utilities** — commands such as `ls`, `cp`, `ps`, `ip`, `mount`, and `grep`.
- **Init and service manager** — commonly systemd, responsible for starting and supervising system services.
- **Shell** — command interpreter such as Bash, Zsh, or Fish.
- **Package manager** — installs, updates, and removes software.
- **Desktop environment** — optional graphical environment such as GNOME or KDE Plasma.
- **Applications and services** — databases, web servers, development tools, monitoring agents, and other software.

A Linux distribution packages these components into an installable and maintainable operating-system environment.

### **1.2 Linux kernel versus Linux distribution**

| Term                | Meaning                                                       |
| ------------------- | ------------------------------------------------------------- |
| Linux kernel        | Core operating-system kernel                                  |
| GNU/Linux           | Linux kernel combined with GNU and other userspace components |
| Distribution        | Integrated operating-system release                           |
| Desktop environment | Graphical user interface and desktop applications             |
| Shell               | Command interpreter                                           |
| Userspace           | Programs and services running outside kernel mode             |

Common distributions include:

- Debian.
- Ubuntu.
- Fedora.
- Red Hat Enterprise Linux.
- Arch Linux.
- openSUSE.
- Alpine Linux.
- Yocto Project.

### **1.3 Distribution families**

**Debian family**

- Debian
- Ubuntu
- Linux Mint
- Raspberry Pi OS

Typical package manager: `apt` / `dpkg`

**Red Hat family**

- Red Hat Enterprise Linux
- Fedora
- Rocky Linux
- AlmaLinux

Typical package manager: `dnf` / `rpm`

**Arch family**

- Arch Linux
- Manjaro
- EndeavourOS

Typical package manager: `pacman`

**Independent / specialized**

- Alpine Linux — `apk`
- Gentoo — `emerge`
- NixOS — Nix package manager
- OpenWrt — embedded networking systems

### **1.4 Where Linux is used**

Linux is particularly important in these engineering domains:

| Domain                 | Typical applications                                 |
| ---------------------- | ---------------------------------------------------- |
| Backend engineering    | APIs, application servers, workers                   |
| Databases              | PostgreSQL, Redis, database infrastructure           |
| Cloud computing        | Virtual machines, cloud images, Kubernetes nodes     |
| Networking             | Routers, firewalls, proxies, DNS, VPNs               |
| Embedded systems       | IoT gateways, routers, industrial controllers        |
| Security               | Firewalls, auditing, intrusion detection             |
| AI/ML                  | GPU workloads, model training, inference             |
| DevOps/SRE             | CI/CD runners, monitoring, automation                |
| Containers             | Docker, containerd, Kubernetes                       |
| Payment infrastructure | Payment switches, gateways, HSM integration services |

For a payment or IoT platform, Linux may host the API services, PostgreSQL and Redis instances, MQTT brokers, payment switch processes, observability stack, and deployment infrastructure.

### **1.5 Linux kernel versions and release channels**

Linux kernel releases are published through several channels:

| Channel             | Purpose                                                                      |
| ------------------- | ---------------------------------------------------------------------------- |
| Mainline            | New features and ongoing development                                         |
| Stable              | Bug fixes and stabilization for a released series                            |
| Longterm (LTS)      | Extended maintenance for production systems                                  |
| Distribution kernel | Kernel packaged, configured, patched, and supported by a distribution vendor |



Current upstream reference

30 November 2026



According to the official kernel archives, the latest stable release is **7.3.6**, while **7.4-rc5** is the mainline release candidate. Long-term branches include 6.18, 6.12, 6.6, 6.1, 5.15, and 5.10.

Check the kernel running on your system:

```
uname -r
uname -a
cat /proc/version
```

**Important:** Do not automatically install the newest upstream kernel on a production server. Distribution kernels may include vendor security patches, backports, hardware support, and compatibility guarantees. Choose a kernel supported by the distribution and its operational lifecycle.

## **2. Linux architecture**

### **2.1 High-level architecture**

Linux separates privileged kernel execution from ordinary application execution.

**User applications**

Payment API · PostgreSQL · Redis · MQTT · Python · Rust · Shell

Libraries · system calls · runtime interfaces

**Userspace services**

systemd · libc · shells · daemons · utilities · package managers

System call interface

**Linux kernel**

Process scheduler

Memory manager

VFS / filesystems

Network stack

Device drivers

Security / IPC

Hardware abstraction and device interfaces

**Hardware**

CPU · RAM · SSD · NIC · GPU · USB · UART · peripherals

### **2.2 Kernel space and user space**

**Kernel space** is the privileged execution environment in which the kernel operates.

It manages:

- CPU scheduling.
- Virtual memory and physical memory.
- Device access.
- Filesystem operations.
- Network packet processing.
- Inter-process communication.
- System security boundaries.

**User space** is where normal applications and services execute.

Examples:

- A Rust payment-switch process.
- A Python API service.
- PostgreSQL.
- Redis.
- Nginx.
- Mosquitto.
- A Bash script.

Applications cannot normally access arbitrary hardware or kernel memory directly. They request services through system calls.

### **2.3 System calls**

A system call is the controlled interface through which a userspace process requests a kernel operation.

Common system calls:

| System call               | Purpose                                       |
| ------------------------- | --------------------------------------------- |
| `open()`                  | Open a file                                   |
| `read()`                  | Read data                                     |
| `write()`                 | Write data                                    |
| `close()`                 | Close a file descriptor                       |
| `fork()`                  | Create a process                              |
| `execve()`                | Execute a program                             |
| `wait()`                  | Wait for a child process                      |
| `mmap()`                  | Map memory                                    |
| `socket()`                | Create a socket                               |
| `connect()`               | Connect a socket                              |
| `accept()`                | Accept a connection                           |
| `poll()` / `epoll_wait()` | Wait for I/O events                           |
| `ioctl()`                 | Device-specific or subsystem-specific control |

A simplified C example:

```c
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>

int main(void) {
    int fd = open("example.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);

    if (fd == -1) {
        perror("open");
        return 1;
    }

    const char message[] = "Hello from Linux\n";

    ssize_t written = write(fd, message, sizeof(message) - 1);

    if (written == -1) {
        perror("write");
        close(fd);
        return 1;
    }

    if (close(fd) == -1) {
        perror("close");
        return 1;
    }

    return 0;
}
```

Compile and run:

```
gcc -Wall -Wextra -O2 file.c -o file
./file
```

Observe the system calls:

```
strace ./file
strace -e openat,write,close ./file
```

`strace` is particularly useful when diagnosing unexpected file access, permissions problems, failed connections, and application startup failures.

### **2.4 Kernel modules**

Linux supports loadable kernel modules, allowing functionality such as device drivers and filesystem support to be added without rebuilding the entire kernel.

Inspect modules:

```
lsmod
modinfo e1000e
```

Load and unload a module:

```
sudo modprobe module_name
sudo modprobe -r module_name
```

Inspect kernel messages:

```
dmesg
dmesg -T | tail -n 50
journalctl -k
```

Do not load arbitrary modules on production systems. Kernel modules execute with kernel-level privileges.

## **3. Linux filesystem hierarchy**

Linux exposes a unified filesystem tree beginning at `/`.

Unlike systems that represent storage primarily through drive letters, Linux mounts different filesystems into directories within one hierarchy.

### **3.1 Filesystem structure**

**/**

Root filesystem

/bin

Essential user commands; commonly merged into /usr/bin.

/boot

Bootloader files and kernel images.

/dev

Device interfaces.

/etc

System-wide configuration.

/home

User home directories.

/lib, /lib64

Essential shared libraries; often merged into /usr.

/media, /mnt

Removable and temporary mount points.

/opt

Optional third-party software.

/proc

Virtual process and kernel information.

/root

Root user's home directory.

/run

Runtime state, sockets, and PID files.

/sbin

System administration commands; commonly merged into /usr/sbin.

/srv

Data served by system services.

/sys

Kernel device and subsystem interfaces.

/tmp

Temporary files.

/usr

Most user applications, libraries, and shared data.

/var

Variable data such as logs, databases, caches, and queues.

### **3.2 Important directories for system engineers**

| Directory    | Common contents                                 |
| ------------ | ----------------------------------------------- |
| `/etc`       | Configuration files                             |
| `/var/log`   | Logs                                            |
| `/var/lib`   | Persistent service state                        |
| `/var/cache` | Application caches                              |
| `/var/tmp`   | Temporary files that may persist across reboots |
| `/run`       | Runtime state                                   |
| `/proc`      | Process and kernel information                  |
| `/sys`       | Devices, drivers, kernel interfaces             |
| `/dev`       | Device nodes                                    |
| `/usr/local` | Locally installed software                      |
| `/opt`       | Optional application installations              |

Examples:

```
ls -lah /
ls -lah /etc
ls -lah /var/log
du -sh /var/log
find /etc -maxdepth 2 -type f
```

### **3.3 File types**

Linux treats many system resources through file-like interfaces.

Common file types:

| Type | Meaning            | Example             |
| ---- | ------------------ | ------------------- |
| `-`  | Regular file       | `/etc/hosts`        |
| `d`  | Directory          | `/var/log`          |
| `l`  | Symbolic link      | `/usr/bin/python`   |
| `c`  | Character device   | `/dev/tty`          |
| `b`  | Block device       | `/dev/sda`          |
| `p`  | Named pipe         | FIFO                |
| `s`  | Unix-domain socket | `/run/service.sock` |

Inspect a file:

```
file /etc/passwd
stat /etc/passwd
ls -l /etc/passwd
```

### **3.4 Filesystem mounting**

Linux makes storage available by mounting a filesystem at a directory.

Inspect mounted filesystems:

```
findmnt
mount
df -hT
lsblk -f
```

Mount an example filesystem:

```
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
```

Unmount it:

```
sudo umount /mnt/data
```

Persistent mount configuration is commonly defined in:

```
/etc/fstab
```

Example entry:

```
UUID=xxxx-xxxx  /mnt/data  ext4  defaults,noatime  0  2
```

Use filesystem UUIDs rather than relying on unstable device names such as `/dev/sdb1`.

Validate the configuration before rebooting:

```
sudo findmnt --verify
```

### **3.5 Common Linux filesystems**

| Filesystem | Characteristics                                                                      |
| ---------- | ------------------------------------------------------------------------------------ |
| ext4       | General-purpose journaling filesystem                                                |
| XFS        | Scalable filesystem, widely used on servers                                          |
| Btrfs      | Copy-on-write, snapshots, checksums, subvolumes                                      |
| ZFS        | Advanced storage management, checksums, snapshots, pools; external to mainline Linux |
| F2FS       | Flash-friendly filesystem                                                            |
| tmpfs      | Memory-backed temporary filesystem                                                   |
| NFS        | Network filesystem                                                                   |
| CIFS/SMB   | Network file sharing                                                                 |
| OverlayFS  | Layered filesystem, important in container environments                              |
| SquashFS   | Compressed read-only filesystem, common in embedded systems                          |

**Filesystem selection is workload-dependent.** Consider capacity, metadata operations, random versus sequential I/O, snapshot requirements, recovery, integrity, and operational support.

## **4. Linux command-line fundamentals**

### **4.1 Shell and terminal**

A terminal provides a text interface. A shell interprets commands entered into that interface.

Common shells:

- Bash.
- Zsh.
- Fish.
- Dash.
- Ksh.

Check the current shell:

```
echo "$SHELL"
ps -p $$ -o comm=
```

The shell is not the kernel. Bash, for example, is a userspace program that launches processes and interacts with the operating system.

### **4.2 Command structure**

Most commands follow a pattern:

```
command [options] [arguments]
```

Examples:

```
ls -lah /var/log
grep -R "ERROR" /var/log/myapp/
find /var/log -type f -name "*.log"
```

Useful help commands:

```
man ls
ls --help
info coreutils
```

Manual pages are divided into sections. For example:

```
man 2 open
man 2 socket
man 3 printf
man 5 fstab
man 7 capabilities
```

### **4.3 Navigation and file operations**

```
pwd
ls
ls -lah
cd /var/log
cd ..
cd ~
```

File operations:

```
touch example.txt
mkdir -p project/src
cp source.txt destination.txt
mv old.txt new.txt
rm example.txt
```

Recursive copy:

```
cp -a source/ destination/
```

Remove a directory:

```
rmdir empty-directory
rm -r directory
```

Be careful with recursive deletion. Inspect the target path before using `rm -rf`.

### **4.4 Viewing and processing files**

```
cat file.txt
less file.txt
head -n 20 file.txt
tail -n 50 file.txt
tail -f application.log
```

Search:

```
grep "ERROR" application.log
grep -in "timeout" application.log
grep -R "database" /etc/
```

Text transformation:

```
cut -d: -f1 /etc/passwd
sort names.txt
uniq names.txt
wc -l application.log
```

For structured text and JSON:

```
jq '.event' event.json
jq -r '.timestamp, .severity, .message' event.json
```

### **4.5 Redirection**

Linux processes normally have three standard file descriptors:

| FD | Name   | Purpose         |
| -- | ------ | --------------- |
| 0  | stdin  | Standard input  |
| 1  | stdout | Standard output |
| 2  | stderr | Standard error  |

Examples:

```
command > output.txt
command >> output.txt
command 2> errors.txt
command > output.txt 2>&1
command < input.txt
```

Discard output:

```
command > /dev/null 2>&1
```

### **4.6 Pipes**

A pipe connects the standard output of one process to the standard input of another.

```
ps aux | grep postgres
```

A practical log-analysis pipeline:

```
grep "ERROR" application.log \
    | awk '{print $1, $2, $5}' \
    | sort \
    | uniq -c \
    | sort -nr
```

A pipe is a composition mechanism: each command performs one transformation, and its output feeds the next.

### **4.7 Environment variables**

Inspect environment variables:

```
env
printenv
echo "$PATH"
```

Set variables:

```
export APP_ENV=production
export LOG_LEVEL=INFO
```

Use a variable in a command:

```
APP_ENV=staging ./application
```

Persistent shell configuration may be placed in:

```
~/.bashrc
~/.profile
~/.bash_profile
```

Avoid putting passwords, API secrets, private keys, or payment credentials in shell history or broadly readable environment configuration files.

### **4.8 Command chaining and exit status**

```
command1 && command2
command1 || command2
command1 ; command2
```

- `&&` runs the next command only if the previous one succeeds.
- `||` runs the next command only if the previous one fails.
- `;` runs the next command regardless of the previous result.

Inspect exit status:

```
echo $?
```

In scripts, a zero exit status generally means success; a non-zero status indicates an error or another condition.

## **5. Users, groups, permissions, and ownership**

Linux is a multiuser operating system. Access control is fundamental to system security.

### **5.1 User and group model**

Each user has a UID (user ID) and a primary group GID (group ID).

Inspect identity:

```
id
whoami
who
w
```

Important account files:

| File           | Purpose                                 |
| -------------- | --------------------------------------- |
| `/etc/passwd`  | User account information                |
| `/etc/shadow`  | Password hashes and password aging data |
| `/etc/group`   | Group information                       |
| `/etc/gshadow` | Protected group information             |

Example:

```
getent passwd postgres
getent group sudo
```

### **5.2 Creating users and groups**

Debian/Ubuntu-style examples:

```
sudo adduser application
sudo groupadd app-operators
sudo usermod -aG app-operators application
```

RHEL/Fedora-style systems commonly use:

```
sudo useradd -m application
sudo passwd application
sudo usermod -aG wheel application
```

Check group membership:

```
groups application
id application
```

### **5.3 File permissions**

Linux permissions are commonly represented by three classes:

- User (owner).
- Group.
- Others.

Each class has read, write, and execute permissions.

| Permission  | Numeric value | Regular file    | Directory             |
| ----------- | ------------- | --------------- | --------------------- |
| Read `r`    | 4             | Read contents   | List entries          |
| Write `w`   | 2             | Modify contents | Create/delete entries |
| Execute `x` | 1             | Execute file    | Traverse directory    |

Example:

```
-rwxr-xr--
```

This represents:

- Owner: read, write, execute.
- Group: read, execute.
- Others: read.

Numeric permissions:

```
chmod 755 script.sh
chmod 640 config.ini
chmod 600 private.key
```

### **5.4 Ownership**

```
sudo chown application:app-operators application.log
sudo chown -R application:app-operators /opt/myapp
```

Change permissions recursively:

```
sudo chmod -R u=rwX,g=rX,o= /opt/myapp
```

Be cautious with recursive permission changes. They can unintentionally make secrets readable or executables inaccessible.

### **5.5 Special permissions**

**Setuid**: execute a program with the file owner's effective UID.

**Setgid**: execute with the file's group identity; on directories, newly created files commonly inherit the directory group.

**Sticky bit**: restricts deletion of files in shared directories.

Examples:

```
chmod 4755 executable
chmod 2750 shared-directory
chmod 1777 shared-temp
```

The `/tmp` directory commonly uses sticky-bit permissions.

### **5.6 ACLs**

Access Control Lists allow more granular permissions than the basic owner/group/others model.

```
getfacl file.txt
setfacl -m u:developer:r file.txt
setfacl -m g:operators:rw file.txt
```

Remove an ACL:

```
setfacl -x u:developer file.txt
```

ACLs are useful when a directory must be shared between several operational roles without changing its primary owner or group.

### **5.7 Sudo and privilege separation**

`sudo` allows authorized users to execute selected commands with elevated privileges.

```
sudo systemctl restart nginx
sudo journalctl -u nginx
```

Inspect sudo privileges:

```
sudo -l
```

Edit sudo rules safely:

```
sudo visudo
```

Professional rule: do not operate application services as root unless a specific privileged operation requires it. Run services under dedicated service accounts.

For example:

```
User: payment-api
Group: payment-api
Home: /var/lib/payment-api
Application: /opt/payment-api
Configuration: /etc/payment-api
```

The application should have only the access it needs.

## **6. Process and job management**

### **6.1 What is a process?**

A process is an executing program instance with its own execution context and resources.

A process typically has:

- Process ID (PID).
- Parent process ID (PPID).
- Address space.
- Open file descriptors.
- Credentials and permissions.
- Environment variables.
- Signal dispositions.
- Scheduling attributes.

Linux exposes process information through `/proc`.

### **6.2 Inspecting processes**

```
ps aux
ps -ef
ps -u postgres
top
htop
```

Inspect one process:

```
ps -p 1234 -o pid,ppid,user,%cpu,%mem,stat,cmd
cat /proc/1234/status
ls -l /proc/1234/fd
```

Find a process:

```
pgrep -af postgres
pidof redis-server
```

### **6.3 Process states**

Common process states:

| State | Meaning                                     |
| ----- | ------------------------------------------- |
| `R`   | Running or runnable                         |
| `S`   | Interruptible sleep                         |
| `D`   | Uninterruptible sleep, often waiting on I/O |
| `T`   | Stopped or traced                           |
| `Z`   | Zombie                                      |

A zombie process has terminated but still has an entry in the process table because its parent has not collected its exit status.

A process in `D` state is not necessarily deadlocked. Investigate storage, device, or network-filesystem operations before taking action.

### **6.4 Signals**

Signals provide a mechanism to notify processes of events.

| Signal    | Number commonly used   | Meaning                              |
| --------- | ---------------------- | ------------------------------------ |
| `SIGHUP`  | 1                      | Hangup; often used to request reload |
| `SIGINT`  | 2                      | Interrupt                            |
| `SIGKILL` | 9                      | Unconditionally terminate            |
| `SIGTERM` | 15                     | Request termination                  |
| `SIGCHLD` | 17 on common x86 Linux | Child state change                   |
| `SIGSTOP` | 19 on common x86 Linux | Stop process                         |
| `SIGCONT` | 18 on common x86 Linux | Continue process                     |

Signal numbers can vary by architecture. Prefer signal names.

```
kill -TERM 1234
kill -HUP 1234
kill -KILL 1234
```

Use `SIGTERM` first where appropriate. `SIGKILL` cannot be caught or handled and prevents the process from performing its normal cleanup.

### **6.5 Foreground and background jobs**

```
./long-task
```

Run in background:

```
./long-task &
```

List shell jobs:

```
jobs
```

Bring a job to the foreground:

```
fg %1
```

Suspend a foreground job with `Ctrl+Z`, then resume it:

```
bg %1
```

For persistent remote jobs, consider `tmux`, `screen`, or a proper service manager instead of relying on a shell session.

### **6.6 Process priority**

Linux scheduling priority can be adjusted using nice values.

```
nice -n 10 ./batch-worker
renice -n 5 -p 1234
```

Higher nice values generally mean lower scheduling priority for ordinary processes.

For real-time workloads, Linux also supports real-time scheduling policies, but careless configuration can starve normal system processes. Real-time priorities require a clear latency and safety analysis.

### **6.7 File descriptors and limits**

Processes use file descriptors to access files, sockets, pipes, and other resources.

Inspect limits:

```
ulimit -a
cat /proc/1234/limits
```

Inspect open files:

```
lsof -p 1234
lsof -i
```

System-wide file handle limits and per-process limits matter for network servers that maintain many concurrent connections.

A server that reaches its file descriptor limit may start failing to accept connections even when CPU and RAM are not exhausted.

## **7. Memory management**

Linux memory management is one of the most important subjects for server engineering.

### **7.1 Virtual memory**

Each process operates within a virtual address space. The kernel and memory-management unit translate virtual addresses to physical memory through page tables.

This provides:

- Process isolation.
- Memory protection.
- Virtual memory abstraction.
- Shared memory mappings.
- Memory-mapped files.
- Demand paging.
- Copy-on-write behavior.

A process does not normally need to know the physical RAM address of its data.

### **7.2 Virtual memory areas**

A typical process address space contains:

| Region          | Purpose                                            |
| --------------- | -------------------------------------------------- |
| Text            | Executable machine instructions                    |
| Data            | Initialized global/static variables                |
| BSS             | Zero-initialized global/static variables           |
| Heap            | Dynamically allocated memory                       |
| Stack           | Function call frames and local variables           |
| Memory mappings | Shared libraries, mapped files, anonymous mappings |

Inspect process memory mappings:

```
cat /proc/1234/maps
pmap -x 1234
```

### **7.3 Pages and page faults**

Memory is managed in page-sized units.

A **page fault** occurs when a process accesses a virtual address that requires kernel intervention—for example, when a page is not currently mapped or a write triggers copy-on-write.

Page faults can be:

- Minor: resolved without storage I/O.
- Major: require fetching data from storage.

Inspect page fault counters:

```
ps -o min_flt,maj_flt -p 1234
```

### **7.4 Page cache**

Linux uses otherwise available memory to cache filesystem data.

This is why the `free` command may show less memory as "free" than expected.

```
free -h
```

Important concepts:

- Free memory.
- Available memory.
- Buffers.
- Page cache.
- Anonymous memory.
- Swap.

Do not assume that a large page cache means the system is under memory pressure. The kernel can reclaim cache pages when necessary.

### **7.5 Swap**

Swap provides backing storage for some memory pages that are not currently resident in RAM.

Inspect swap:

```
swapon --show
free -h
cat /proc/swaps
```

Create a swap file (example):

```
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Swap is not a replacement for adequate RAM. Heavy swapping can cause severe latency, especially for databases and real-time workloads.

### **7.6 Out-of-memory handling**

When memory pressure becomes critical, the kernel may invoke the OOM killer to terminate processes and recover memory.

Inspect kernel messages:

```
dmesg -T | grep -i -E 'oom|out of memory|killed process'
journalctl -k | grep -i oom
```

Common causes:

- Memory leaks.
- Oversized caches.
- Too many worker processes.
- Excessive database connections.
- Unbounded queues.
- Container memory limits.
- Poorly sized batch jobs.

For production services, establish memory limits, alert thresholds, and safe overload behavior.

### **7.7 Memory diagnostics**

```
free -h
vmstat 1
sar -r 1
cat /proc/meminfo
```

Per-process:

```
ps aux --sort=-%mem | head
```

For deeper analysis:

- `smem`
- `pmap`
- `valgrind`
- `heaptrack`
- `perf`
- Application runtime profilers

In C and embedded C, tools such as AddressSanitizer and Valgrind can help identify invalid memory access and leaks. In Rust, ownership prevents many memory-safety bugs, but leaks, excessive allocation, and resource exhaustion remain possible.

## **8. CPU scheduling and performance**

### **8.1 CPU scheduling**

The kernel scheduler decides which runnable task executes on which CPU.

Relevant concepts:

- Process and thread scheduling.
- Time slices and preemption.
- Scheduling classes.
- CPU affinity.
- NUMA locality.
- Context switching.
- Load balancing.
- CPU frequency scaling.

### **8.2 CPU utilization**

Inspect CPU activity:

```
top
htop
mpstat -P ALL 1
vmstat 1
```

Common CPU metrics:

| Metric | Meaning                            |
| ------ | ---------------------------------- |
| `us`   | Time in user space                 |
| `sy`   | Time in kernel space               |
| `id`   | Idle time                          |
| `wa`   | I/O wait                           |
| `st`   | Time stolen by hypervisor          |
| `ni`   | Time spent on niced user processes |

High CPU utilization does not automatically mean the system is unhealthy. A workload may be operating efficiently at high utilization. Evaluate throughput, latency, queueing, and saturation together.

### **8.3 Load average**

```
uptime
cat /proc/loadavg
```

Load average represents the average number of tasks in runnable or uninterruptible states over 1, 5, and 15 minutes.

It is not simply CPU utilization.

For example, high load on a machine with many CPUs may be normal, while a smaller load on a single-CPU system may indicate contention.

### **8.4 CPU affinity**

Inspect available CPUs:

```
lscpu
nproc
```

Run a process on selected CPUs:

```
taskset -c 0,1 ./worker
```

Inspect affinity:

```
taskset -cp 1234
```

Affinity can improve locality for specific workloads, but pinning should be justified by measurement. It can also prevent the scheduler from balancing load effectively.

### **8.5 Performance profiling**

Useful tools:

```
perf top
perf stat ./application
perf record -g ./application
perf report
```

Use profiling to identify:

- CPU hotspots.
- Lock contention.
- Excessive context switching.
- Cache misses.
- Branch mispredictions.
- System call overhead.

## **9. Storage and block-device management**

### **9.1 Identify storage devices**

```
lsblk
lsblk -f
blkid
fdisk -l
```

### **9.2 Disk capacity**

```
df -h
df -i
du -sh /var/log
du -xhd1 /var
```

`df -h` shows filesystem capacity. `du` estimates space consumed by files and directories.

A filesystem may have free disk capacity but run out of inodes. Check both.

### **9.3 Disk I/O performance**

```
iostat -xz 1
iotop
```

Important indicators:

- Read/write throughput.
- IOPS.
- Average request latency.
- Queue depth.
- Utilization.
- Await time.

High disk utilization alone does not establish a bottleneck. Correlate it with application latency, queueing, and storage-device characteristics.

### **9.4 SMART health**

For supported devices:

```
sudo smartctl -a /dev/sda
sudo smartctl -H /dev/sda
```

Use appropriate NVMe tools for NVMe devices:

```
sudo nvme list
sudo nvme smart-log /dev/nvme0
```

### **9.5 LVM**

Logical Volume Manager provides flexible storage abstraction.

Typical layers:

```
Physical disks
    ↓
Physical volumes (PV)
    ↓
Volume group (VG)
    ↓
Logical volumes (LV)
    ↓
Filesystem
    ↓
Mount point
```

Useful commands:

```
pvs
vgs
lvs
```

LVM is useful for expanding storage, managing logical volumes, and supporting certain snapshot workflows. Snapshots are not automatically a substitute for independent backups.

## **10. Networking fundamentals**

Linux is widely used as a network server, router, firewall, and gateway.

### **10.1 Network interfaces**

```
ip link
ip addr
ip -br addr
```

Bring an interface up or down:

```
sudo ip link set eth0 up
sudo ip link set eth0 down
```

Inspect routes:

```
ip route
ip route get 8.8.8.8
```

The `ip` command is part of the modern `iproute2` toolkit and is generally preferred over older utilities such as `ifconfig` and `route`.

### **10.2 DNS**

Inspect resolver configuration:

```
cat /etc/resolv.conf
```

Query DNS:

```
getent hosts example.com
dig example.com
dig A example.com
dig MX example.com
```

`getent` is useful because it follows the system's configured name-service resolution path.

### **10.3 Connectivity testing**

```
ping -c 4 1.1.1.1
traceroute example.com
tracepath example.com
curl -I https://example.com
```

Test TCP ports:

```
nc -vz example.com 443
```

Inspect listening sockets:

```
ss -tulpen
ss -s
```

### **10.4 Packet capture**

```
sudo tcpdump -i eth0
sudo tcpdump -i eth0 port 443
sudo tcpdump -i eth0 host 192.0.2.10
```

Save a capture:

```
sudo tcpdump -i eth0 -w capture.pcap
```

Read a capture:

```
tcpdump -r capture.pcap
```

Wireshark can inspect packet captures in detail.

**Security caution:** Packet captures may contain sensitive information, including personal data, authentication metadata, and unencrypted application content. Apply strict access control, minimize capture scope, and use appropriate retention and redaction policies.

### **10.5 Linux firewall**

Linux firewalling commonly uses the Netfilter framework.

Modern systems often use `nftables`, while some distributions provide higher-level interfaces such as `ufw` or `firewalld`.

Inspect rules:

```
sudo nft list ruleset
```

Example simple `nftables` input policy:

```
table inet filter {
    chain input {
        type filter hook input priority 0;
        policy drop;

        iifname "lo" accept
        ct state established,related accept

        tcp dport 22 accept
        tcp dport 443 accept

        ip protocol icmp accept
        ip6 nexthdr icmpv6 accept
    }
}
```

This is an illustrative ruleset, not a complete production firewall policy. Before applying a restrictive remote firewall, ensure that your management access and required network services will remain reachable.

### **10.6 Socket concepts**

Linux supports several socket types:

| Socket      | Typical use                    |
| ----------- | ------------------------------ |
| TCP         | Reliable stream communication  |
| UDP         | Datagram communication         |
| Unix domain | Local process communication    |
| Netlink     | Kernel/userspace communication |
| Raw         | Low-level network protocols    |

Inspect socket statistics:

```
ss -s
ss -tan
ss -uan
```

Unix-domain sockets are commonly used by local services such as databases and application servers. They avoid TCP/IP networking overhead and can use filesystem permissions for access control.

## **11. Linux inter-process communication**

Processes need ways to exchange data and coordinate work.

Common IPC mechanisms:

| Mechanism           | Use case                                   |
| ------------------- | ------------------------------------------ |
| Pipes               | Parent/child data streams                  |
| Named pipes (FIFO)  | Local process communication                |
| Signals             | Process notifications                      |
| Unix-domain sockets | Local request/response communication       |
| Shared memory       | High-throughput shared data                |
| Semaphores          | Coordination and synchronization           |
| Message queues      | Structured message exchange                |
| Netlink             | Kernel networking and subsystem interfaces |
| `eventfd`           | Event notification between processes       |
| `epoll`             | Scalable I/O event notification            |

### **11.1 Pipes**

```
producer | consumer
```

A pipeline is a common IPC arrangement between processes.

### **11.2 Unix-domain sockets**

Check Unix sockets:

```
ss -xlp
```

Applications such as PostgreSQL may accept local connections through Unix-domain sockets.

### **11.3 Shared memory**

POSIX shared memory typically uses:

- `shm_open()`
- `ftruncate()`
- `mmap()`
- `munmap()`
- `shm_unlink()`

Shared memory can provide efficient data exchange, but synchronization is still required. Use mutexes, semaphores, atomics, or another well-defined synchronization mechanism.

### **11.4 Event-driven I/O**

Linux provides interfaces for scalable event handling:

- `select()`
- `poll()`
- `epoll`
- `io_uring`

`epoll` is widely used in high-concurrency network servers. `io_uring` offers an asynchronous interface for various I/O operations, but its availability and security considerations depend on the kernel, runtime, and deployment environment.

Rust async runtimes such as Tokio use operating-system facilities to drive asynchronous I/O.

## **12. Boot process and system initialization**

Understanding the Linux boot sequence is essential for troubleshooting systems that fail to start, services that do not become available, or devices that fail during initialization.

### **12.1 Boot sequence**

A simplified Linux boot process:

1. **Firmware initialization**

   BIOS or UEFI initializes hardware and identifies a boot device.
2. **Bootloader**

   GRUB or another bootloader loads the kernel and initial RAM filesystem.
3. **Kernel initialization**

   The kernel initializes memory, CPU scheduling, drivers, and core subsystems.
4. **Initramfs**

   A temporary root filesystem provides drivers and tools needed to locate and mount the real root filesystem.
5. **PID 1**

   The first userspace process starts. On most modern general-purpose distributions, this is systemd.
6. **System services**

   Filesystems, networking, logging, and other services are initialized according to dependencies and targets.
7. **Login / application environment**

   The system reaches its configured operational target.

### **12.2 Bootloader**

GRUB is a common Linux bootloader.

Useful commands:

```
sudo update-grub
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

The exact commands depend on the distribution.

Inspect boot entries and kernel parameters:

```
cat /proc/cmdline
```

### **12.3 Initramfs**

The initial RAM filesystem contains tools and modules required early in the boot process.

Common utilities:

```
lsinitramfs /boot/initrd.img-$(uname -r)
```

On some distributions:

```
lsinitrd
```

Problems with storage drivers, encryption, root filesystem identification, or filesystem modules may cause boot failures at this stage.

### **12.4 systemd**

`systemd` is a system and service manager used by many Linux distributions.

It manages:

- System services.
- Startup dependencies.
- Mounts.
- Sockets.
- Timers.
- Device units.
- Logging integration.
- Resource control through cgroups.

Check PID 1:

```
ps -p 1 -o pid,comm,args
```

Check system state:

```
systemctl status
systemctl is-system-running
systemctl list-units
```

### **12.5 systemd targets**

Targets group services into operational states.

| Target              | Purpose                             |
| ------------------- | ----------------------------------- |
| `poweroff.target`   | Shut down                           |
| `rescue.target`     | Rescue mode                         |
| `multi-user.target` | Multiuser non-graphical environment |
| `graphical.target`  | Graphical environment               |
| `reboot.target`     | Reboot                              |

Inspect default target:

```
systemctl get-default
```

Change the default:

```
sudo systemctl set-default multi-user.target
```

### **12.6 Managing services**

```
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
sudo systemctl disable nginx
sudo systemctl status nginx
```

Important distinction:

- `start` starts a service now.
- `enable` configures it to start automatically at boot.
- `restart` stops and starts it.
- `reload` asks the service to reload its configuration, if supported.

### **12.7 Writing a systemd service**

Suppose a Rust application is installed at `/opt/payment-api/payment-api`.

Create:

```
sudo nano /etc/systemd/system/payment-api.service
```

Example:

```
[Unit]
Description=Payment API Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple

User=payment-api
Group=payment-api

WorkingDirectory=/opt/payment-api

ExecStart=/opt/payment-api/payment-api

Restart=on-failure
RestartSec=5

Environment=APP_ENV=production

StandardOutput=journal
StandardError=journal

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true

ReadWritePaths=/var/lib/payment-api /var/log/payment-api

[Install]
WantedBy=multi-user.target
```

Load and enable:

```
sudo systemctl daemon-reload
sudo systemctl enable --now payment-api
sudo systemctl status payment-api
```

View logs:

```
journalctl -u payment-api
journalctl -u payment-api -f
journalctl -u payment-api --since "1 hour ago"
```

This example demonstrates several useful security controls, but it is not universally drop-in compatible. Test filesystem access, device access, network requirements, and runtime dependencies before enabling restrictions in production. `systemd` supports additional sandboxing and resource controls through its unit configuration.


### **12.8 Journal logging**

`journald` collects system and service logs.

```
journalctl
journalctl -b
journalctl -b -1
journalctl -p err
journalctl -k
journalctl --disk-usage
```

Useful filters:

```
journalctl -u postgresql
journalctl -u redis-server
journalctl --since today
journalctl --since "2026-11-29 08:00" --until "2026-11-29 10:00"
```

For a production service, ensure logs are structured, timestamped, correlated using request or trace IDs, and protected from accidental exposure of sensitive data.

## **13. Package management and software installation**

A package manager maintains software installation, dependencies, updates, and removal.

### **13.1 Package management systems**

| Distribution family | Package format        | Package manager |
| ------------------- | --------------------- | --------------- |
| Debian / Ubuntu     | `.deb`                | `apt`, `dpkg`   |
| Fedora / RHEL       | `.rpm`                | `dnf`, `rpm`    |
| Arch                | `.pkg.tar.*`          | `pacman`        |
| Alpine              | `.apk`                | `apk`           |
| openSUSE            | `.rpm`                | `zypper`        |
| NixOS               | Nix store derivations | `nix`           |

### **13.2 Debian / Ubuntu**

Update package metadata:

```
sudo apt update
```

Upgrade installed packages:

```
sudo apt upgrade
```

Install software:

```
sudo apt install curl git nginx
```

Remove a package:

```
sudo apt remove nginx
```

Remove unused dependencies:

```
sudo apt autoremove
```

Inspect package details:

```
apt show nginx
apt policy nginx
dpkg -l
```

### **13.3 Fedora / RHEL**

```
sudo dnf check-update
sudo dnf upgrade
sudo dnf install nginx
sudo dnf remove nginx
dnf info nginx
rpm -qa
```

### **13.4 Package installation versus source installation**

There are several ways to install software:

1. Distribution package repositories.
2. Official vendor repositories.
3. Language-specific package managers.
4. Container images.
5. Source compilation.

For production systems, prefer reproducible and verified installation methods. Validate package signatures, repository trust, version compatibility, update policies, and provenance.

Avoid downloading arbitrary executables and running them as root.

### **13.5 Software inventory**

```
dpkg -l
rpm -qa
apt list --installed
```

For infrastructure and compliance, maintain an inventory of:

- Package name.
- Version.
- Source repository.
- Installation date.
- Vendor or maintainer.
- Security update status.
- Application dependency.
- Operational owner.

This inventory contributes to software supply-chain management and vulnerability remediation.

## **14. Linux security engineering**

Linux security is not a single feature. It is a combination of identity, permissions, kernel controls, service isolation, network security, patching, and operational monitoring.

### **14.1 Security layers**

| Layer                    | Security mechanism                       |
| ------------------------ | ---------------------------------------- |
| Identity                 | Users, groups, SSH authentication        |
| Access control           | File permissions, ACLs, sudo             |
| Privilege separation     | Dedicated service accounts               |
| Kernel                   | Capabilities, namespaces, seccomp        |
| Mandatory access control | SELinux, AppArmor                        |
| Network                  | nftables, firewall, TLS                  |
| Application              | Secure coding, input validation          |
| System integrity         | Signed packages, verified boot           |
| Monitoring               | Audit logs, journal, intrusion detection |
| Resilience               | Backups, patching, recovery procedures   |

### **14.2 SSH security**

SSH provides encrypted remote administration.

Configuration:

```
sudo nano /etc/ssh/sshd_config
```

Illustrative hardening settings:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
```

Validate the configuration before reloading:

```
sudo sshd -t
sudo systemctl reload ssh
```

The service may be called `ssh` or `sshd`, depending on the distribution.

Use SSH keys with appropriate protection:

```
ssh-keygen -t ed25519
ssh-copy-id user@server
```

Do not disable password authentication until key-based access has been tested in a separate session. Maintain a recovery path to avoid locking yourself out.

### **14.3 Linux capabilities**

Traditional Unix permissions distinguish privileged root from ordinary users. Linux capabilities divide many root-level privileges into smaller units.

Examples:

| Capability             | Purpose                                |
| ---------------------- | -------------------------------------- |
| `CAP_NET_BIND_SERVICE` | Bind to privileged ports               |
| `CAP_NET_ADMIN`        | Administer networking                  |
| `CAP_NET_RAW`          | Use raw and packet sockets             |
| `CAP_SYS_ADMIN`        | Broad set of administrative operations |
| `CAP_SYS_PTRACE`       | Trace other processes                  |
| `CAP_DAC_OVERRIDE`     | Bypass discretionary access checks     |
| `CAP_CHOWN`            | Change file ownership                  |
| `CAP_SETUID`           | Manipulate process UID                 |

Inspect capabilities:

```
getcap -r /usr/bin
getpcaps 1234
```

Assign a capability to an executable:

```
sudo setcap cap_net_bind_service=+ep /opt/myapp/server
```

This may allow a service to bind to a privileged port without running as root. Capabilities must still be assigned carefully because some grant substantial authority.


### **14.4 SELinux**

SELinux is a mandatory access control system.

It can restrict what a process is permitted to do even when ordinary Unix permissions would otherwise allow it.

Check status:

```
getenforce
sestatus
```

Common modes:

- Enforcing.
- Permissive.
- Disabled.

Inspect recent denials:

```
sudo ausearch -m AVC -ts recent
```

Avoid disabling SELinux just to make an application work. Diagnose policy denials and define the required policy.

### **14.5 AppArmor**

AppArmor provides profile-based mandatory access control.

Inspect status:

```
sudo aa-status
```

AppArmor profiles can restrict filesystem access, capabilities, network operations, and other process behaviors.

SELinux and AppArmor are alternative approaches commonly integrated by different distributions.

### **14.6 Seccomp**

Seccomp filters restrict the system calls a process can make.

A program may not need access to every system call available on the host. Restricting its system-call surface can reduce the consequences of a compromise.

Seccomp is widely used in container runtimes and application sandboxing.

### **14.7 Namespaces and containers**

Linux namespaces isolate views of system resources.

| Namespace | Isolates                            |
| --------- | ----------------------------------- |
| PID       | Process ID space                    |
| Mount     | Filesystem mount view               |
| Network   | Network interfaces, routes, sockets |
| IPC       | IPC resources                       |
| UTS       | Hostname and domain name            |
| User      | UID/GID mappings                    |
| Cgroup    | Cgroup hierarchy view               |
| Time      | Certain system clock views          |

Namespaces are one of the fundamental building blocks of Linux containers.

### **14.8 Control groups (cgroups)**

Cgroups organize processes and control resource consumption.

Common controllers include:

- CPU.
- Memory.
- I/O.
- Process count.
- CPU sets.

Inspect the cgroup hierarchy:

```
mount | grep cgroup
cat /proc/self/cgroup
```

For cgroup v2, the unified hierarchy is commonly mounted at:

```
/sys/fs/cgroup
```

Inspect available controllers:

```
cat /sys/fs/cgroup/cgroup.controllers
```

Cgroups help prevent one application from consuming all host resources. They are important for container limits, service-level resource controls, and workload isolation.


### **14.9 Host security checklist**

- Use a supported distribution and kernel.
- Apply security updates through a controlled process.
- Disable unnecessary services.
- Avoid direct root login.
- Use SSH key authentication where appropriate.
- Enforce least privilege.
- Use dedicated service accounts.
- Restrict inbound network traffic.
- Enable appropriate MAC controls.
- Protect private keys and credentials.
- Enable security-relevant logging.
- Monitor authentication failures.
- Maintain tested backups.
- Record administrative changes.
- Review installed packages and exposed services.
- Establish an incident-response and recovery process.

## **15. Shell scripting with Bash**

Bash is commonly used for Linux automation, deployment, administration, and diagnostic tooling.

### **15.1 Basic script**

Create:

```
#!/usr/bin/env bash

echo "Hello Linux"
```

Make executable and run:

```
chmod +x hello.sh
./hello.sh
```

### **15.2 Variables**

```
#!/usr/bin/env bash

APP_NAME="payment-api"
ENVIRONMENT="production"

echo "Application: $APP_NAME"
echo "Environment: $ENVIRONMENT"
```

Use quotes around variable expansions unless word splitting and glob expansion are explicitly desired.

### **15.3 Conditions**

```
#!/usr/bin/env bash

if [[ -f "/etc/hosts" ]]; then
    echo "File exists"
else
    echo "File not found"
fi
```

### **15.4 Loops**

```
for service in nginx postgresql redis-server; do
    systemctl is-active "$service"
done
```

### **15.5 Functions**

```
#!/usr/bin/env bash

log_info() {
    printf '[INFO] %s\n' "$1"
}

log_error() {
    printf '[ERROR] %s\n' "$1" >&2
}

log_info "Starting deployment"
```

### **15.6 Exit handling**

```
#!/usr/bin/env bash

set -Eeuo pipefail

if ! systemctl is-active --quiet nginx; then
    echo "nginx is not active" >&2
    exit 1
fi

echo "nginx is active"
```

Common options:

- `-e`: exit when a command fails in many contexts.
- `-u`: treat unset variables as errors.
- `-o pipefail`: propagate failures within pipelines.
- `-E`: allow an `ERR` trap to be inherited in certain contexts.

`set -e` is not a complete error-handling strategy. Its behavior has exceptions, especially inside conditions, pipelines, and functions. Handle critical commands explicitly.

### **15.7 Arguments**

```
#!/usr/bin/env bash

APP_NAME="${1:?Application name required}"
ENVIRONMENT="${2:-development}"

printf 'Application: %s\n' "$APP_NAME"
printf 'Environment: %s\n' "$ENVIRONMENT"
```

Run:

```
./deploy.sh payment-api production
```

### **15.8 Logging and cleanup**

```
#!/usr/bin/env bash

set -Eeuo pipefail

TMP_DIR="$(mktemp -d)"

cleanup() {
    rm -rf -- "$TMP_DIR"
}

trap cleanup EXIT

echo "Temporary workspace: $TMP_DIR"
```

### **15.9 Script quality practices**

- Quote variables.
- Use absolute paths for critical commands where appropriate.
- Validate user input.
- Check exit statuses.
- Avoid parsing human-readable command output when structured output exists.
- Avoid storing secrets in scripts.
- Use `mktemp` for temporary files.
- Use traps for cleanup.
- Log meaningful errors.
- Make scripts idempotent when used in deployment.
- Test scripts with ShellCheck.

Example:

```
shellcheck deploy.sh
```

## **16. Linux development environment**

Linux is a strong development platform for C, Rust, Python, web development, databases, and embedded systems.

### **16.1 Build tools**

Common development packages:

```
sudo apt install build-essential make cmake pkg-config gdb
```

Typical tools:

| Tool       | Purpose                    |
| ---------- | -------------------------- |
| GCC        | C/C++ compiler             |
| Clang      | LLVM-based compiler        |
| GDB        | Debugger                   |
| LLDB       | LLVM debugger              |
| Make       | Build automation           |
| CMake      | Build-system generator     |
| Ninja      | Fast build system          |
| pkg-config | Library compile/link flags |
| Valgrind   | Dynamic analysis           |
| strace     | System-call tracing        |
| ltrace     | Library-call tracing       |
| perf       | Performance profiling      |

### **16.2 C development**

```
gcc -std=c17 -Wall -Wextra -Wpedantic -g main.c -o app
```

Useful compiler diagnostics:

```
gcc -Wall -Wextra -Wconversion -Wshadow -Wformat=2 \
    -Wstrict-prototypes -Wmissing-prototypes \
    -std=c17 -g main.c -o app
```

Debug:

```
gdb ./app
```

Sanitizer build:

```
gcc -g -O1 -fsanitize=address,undefined \
    -fno-omit-frame-pointer main.c -o app
```

### **16.3 Rust development**

Install Rust using the official Rust toolchain manager, `rustup`, and follow the official installation instructions.

Common commands:

```
rustc --version
cargo --version
cargo new linux-service
cargo build
cargo test
cargo clippy
cargo fmt
cargo run
```

Production build:

```
cargo build --release
```

Useful Linux-related Rust crates include:

- Tokio — asynchronous runtime.
- Axum — HTTP services.
- nix — Unix and Linux interfaces.
- rustix — system interfaces.
- libc — C system interfaces.
- tracing — structured instrumentation.
- serde — serialization.
- sqlx — asynchronous SQL access.

### **16.4 Python development**

Create a virtual environment:

```
python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install requests
```

Run a service:

```
python app.py
```

Inspect processes and open files when debugging runtime issues:

```
ps aux | grep python
lsof -p "$(pgrep -n -f app.py)"
```

### **16.5 Native libraries and linking**

Linux applications commonly depend on shared libraries.

Inspect dependencies:

```
ldd ./application
```

Inspect dynamic linker configuration:

```
ldconfig -p
```

Inspect exported symbols:

```
nm -D ./application
```

Inspect runtime library loading:

```
LD_DEBUG=libs ./application
```

`ldd` should not be used casually on untrusted executables. For untrusted binaries, inspect ELF metadata with tools such as `readelf` rather than executing the binary through diagnostic mechanisms.

### **16.6 ELF binary format**

ELF (Executable and Linkable Format) is the standard binary format used by Linux on many architectures.

ELF files can be:

- Executables.
- Shared libraries.
- Relocatable object files.
- Core dumps.

Inspect:

```
file ./application
readelf -h ./application
readelf -l ./application
readelf -S ./application
objdump -d ./application
```

Understand these concepts:

- ELF header.
- Program headers.
- Section headers.
- Symbol tables.
- Relocations.
- Dynamic linking.
- Shared object loading.
- Position-independent executables.

This knowledge is valuable for debugging native applications, diagnosing library mismatches, and understanding deployment failures.

## **17. Linux containers and virtualization**

Linux provides many of the primitives used by modern container platforms.

### **17.1 Virtual machines versus containers**

| Characteristic     | Virtual machine                   | Container                                   |
| ------------------ | --------------------------------- | ------------------------------------------- |
| Isolation          | Virtualized hardware and guest OS | Kernel namespaces and other kernel controls |
| Kernel             | Typically its own guest kernel    | Shares host kernel                          |
| Startup            | Usually slower                    | Usually faster                              |
| Resource overhead  | Generally higher                  | Generally lower                             |
| OS flexibility     | Can run a different guest OS      | Requires a compatible host kernel           |
| Typical technology | KVM, VMware, Hyper-V              | Docker, Podman, containerd                  |

A container is not a lightweight virtual machine. It is an isolated process environment built from kernel features.

### **17.2 Container architecture**

**Container applications**

API · worker · database · broker

**Container runtime**

Docker Engine · Podman · containerd · OCI runtime

**Linux kernel primitives**

Namespaces · cgroups · capabilities · seccomp · OverlayFS

**Host operating system and hardware**

### **17.3 Docker basics**

Common commands:

```
docker version
docker info

docker images
docker ps
docker ps -a

docker pull nginx
docker run -d --name web -p 8080:80 nginx

docker logs web
docker exec -it web sh

docker stop web
docker rm web
```

### **17.4 Container images and layers**

An image consists of a sequence of filesystem layers and image metadata.

Important concepts:

- Base image.
- Build context.
- Dockerfile.
- Image layers.
- Registry.
- Tags and digests.
- Multi-stage builds.
- Runtime configuration.

Example Dockerfile for a compiled Rust service:

```
FROM rust:slim AS builder

WORKDIR /app

COPY Cargo.toml Cargo.lock ./
COPY src ./src

RUN cargo build --release

FROM debian:stable-slim

RUN useradd --system --no-create-home app

WORKDIR /app

COPY --from=builder /app/target/release/payment-api ./payment-api

USER app

EXPOSE 8080

ENTRYPOINT ["./payment-api"]
```

This is a starting example. A hardened production image should consider:

- A pinned and maintained base image.
- Reproducible dependency resolution.
- Runtime library compatibility.
- Vulnerability scanning.
- Image signing and provenance.
- Read-only filesystem where possible.
- Dropped Linux capabilities.
- Resource limits.
- Health checks.
- No secrets embedded in image layers.

### **17.5 Container storage**

Docker and other runtimes commonly use layered storage, often with OverlayFS on Linux.

Useful commands:

```
docker system df
docker inspect container-name
docker volume ls
docker network ls
```

Do not store important database data only in a container's writable layer. Use persistent volumes or a deliberately managed storage system.

### **17.6 Container networking**

Common networking modes:

- Bridge.
- Host.
- None.
- Macvlan.
- Overlay networking, typically in multi-host environments.

Inspect container networking:

```
docker network inspect bridge
docker inspect -f '{{json .NetworkSettings.Networks}}' web
```

A container's published port, internal port, host firewall rules, and application bind address must all be considered when diagnosing connectivity.

### **17.7 Container security**

Containers do not automatically provide strong security isolation.

Important controls:

- Run as non-root.
- Avoid privileged containers.
- Drop unnecessary capabilities.
- Apply CPU and memory limits.
- Use read-only root filesystems when possible.
- Restrict host filesystem mounts.
- Avoid exposing the Docker socket.
- Apply seccomp and MAC policies.
- Scan and sign images.
- Keep host and runtime components patched.

For sensitive payment workloads, treat the host, runtime, container images, secrets, orchestration configuration, and deployment pipeline as part of the security boundary.

## **18. Embedded Linux and IoT systems**

Linux is widely used in industrial gateways, routers, edge computers, development boards, and some payment-adjacent infrastructure.

It is important to distinguish **embedded Linux** from a conventional Linux server installation.

### **18.1 Embedded Linux architecture**

A typical embedded Linux system includes:

```
Hardware
   ↓
Boot ROM / Bootloader
   ↓
Linux Kernel
   ↓
Device Tree + Drivers
   ↓
Root Filesystem
   ↓
Init / Service Manager
   ↓
Application Services
   ↓
Device Interfaces
```

### **18.2 Bootloader**

Common embedded bootloaders include:

- U-Boot.
- Barebox.
- Platform-specific firmware bootloaders.

The bootloader initializes hardware, loads the kernel, passes boot parameters, and may load a device tree and initramfs.

### **18.3 Device tree**

A device tree describes hardware to the kernel.

It can describe:

- CPU configuration.
- Memory.
- UART interfaces.
- SPI controllers.
- I²C devices.
- GPIO controllers.
- Interrupts.
- Network interfaces.
- Storage devices.

Device tree source files use `.dts` and `.dtsi` extensions. Compiled device tree blobs use `.dtb`.

### **18.4 Cross-compilation**

Embedded devices often use a different CPU architecture from the developer's workstation.

Examples:

- x86_64 host → ARM64 target.
- x86_64 host → ARM32 target.
- ARM64 host → RISC-V target.

Inspect a binary:

```
file application
readelf -h application
```

Rust supports cross-compilation through target triples, target-specific toolchains, and linker configuration. C development commonly uses a cross-compiler such as an AArch64 GNU toolchain.

### **18.5 Embedded Linux build systems**

| Technology          | Purpose                                                 |
| ------------------- | ------------------------------------------------------- |
| Buildroot           | Build small, custom embedded Linux systems              |
| Yocto Project       | Flexible build framework for custom Linux distributions |
| OpenWrt             | Linux distribution for routers and networking devices   |
| Debian-based images | Convenient general-purpose embedded environments        |

### **18.6 Root filesystem strategies**

Common choices:

- Read-only root filesystem.
- SquashFS.
- OverlayFS.
- ext4.
- UBIFS for suitable flash storage.
- Network-mounted root filesystem.

For devices that may lose power unexpectedly, consider filesystem integrity, atomic updates, wear characteristics, rollback, and recovery.

### **18.7 Device communication**

Linux exposes common peripheral interfaces:

| Interface | Typical use                             |
| --------- | --------------------------------------- |
| UART      | Serial communication                    |
| I²C       | Low-speed peripheral communication      |
| SPI       | Synchronous peripheral communication    |
| GPIO      | Digital input/output                    |
| USB       | External devices                        |
| CAN       | Industrial and automotive communication |
| Ethernet  | Network communication                   |
| PCIe      | High-performance peripherals            |

Device access is usually exposed through kernel drivers and device nodes, such as `/dev/ttyS0`, `/dev/i2c-1`, or `/dev/spidev0.0`, where supported.

### **18.8 MQTT and IoT gateway example**

A Linux-based IoT gateway might run:

- A Rust or Python device-management agent.
- Mosquitto MQTT broker or MQTT client.
- TLS certificates and keys.
- A local message queue or cache.
- Remote management agent.
- Metrics exporter.
- Log forwarder.

Example service topology:

```
Sensors / terminals
       │
       ├── UART / USB / Ethernet
       │
       ▼
Linux device gateway
       │
       ├── Device agent
       ├── MQTT client
       ├── Local persistence
       ├── Health monitoring
       └── TLS credential store
       │
       ▼
Secure network connection
       │
       ▼
Central IoT platform
```

A production gateway should tolerate intermittent connectivity, queue messages safely, authenticate devices, validate remote commands, and support secure updates and recovery.

## **19. Linux observability and monitoring**

Operating-system monitoring should answer four questions:

1. Is the system available?
2. Is it healthy?
3. Is it meeting its performance objectives?
4. If not, what resource or dependency is responsible?

### **19.1 Core monitoring commands**

| Concern          | Commands                           |
| ---------------- | ---------------------------------- |
| CPU              | `top`, `htop`, `mpstat`, `pidstat` |
| Memory           | `free`, `vmstat`, `sar`            |
| Disk space       | `df`, `du`                         |
| Disk performance | `iostat`, `iotop`                  |
| Processes        | `ps`, `pstree`, `pidof`            |
| Network          | `ip`, `ss`, `ping`, `tcpdump`      |
| Files            | `lsof`, `find`, `stat`             |
| Logs             | `journalctl`, `dmesg`              |
| Hardware         | `lscpu`, `lsblk`, `lspci`, `lsusb` |

### **19.2 Prometheus and Grafana**

A common monitoring architecture:

```
Linux host
   │
   ├── node_exporter
   │       │
   │       ▼
   │    Prometheus
   │       │
   │       ▼
   │     Grafana
   │
   └── Application metrics
           │
           ▼
        Prometheus
```

The Prometheus Node Exporter exposes host metrics such as CPU, memory, filesystem, and network statistics.

Useful host-level metrics include:

- CPU utilization.
- Load average.
- Available memory.
- Swap activity.
- Filesystem utilization.
- Disk I/O.
- Network throughput.
- Process and system health.

### **19.3 Logs versus metrics versus traces**

| Signal  | Answers                                         |
| ------- | ----------------------------------------------- |
| Logs    | What happened?                                  |
| Metrics | How often, how much, and how long?              |
| Traces  | Where did time go across a distributed request? |

For a payment-processing system, a single transaction may pass through an API, payment switch, database, and external acquirer. A shared correlation ID or trace context helps connect events across these services.

Do not log PAN, PIN, sensitive authentication data, secrets, or other prohibited payment information. Apply data minimization and access control to logs.

### **19.4 Kernel and system logs**

```
dmesg -T
journalctl -k
journalctl -p warning
```

Investigate:

- OOM events.
- Device errors.
- Filesystem errors.
- Network driver issues.
- Hardware faults.
- Kernel warnings.
- Failed service startup.

### **19.5 OpenTelemetry**

OpenTelemetry provides instrumentation and collection conventions for traces, metrics, and logs.

It can be used with Rust, Python, and other application stacks. Linux host metrics can complement application-level telemetry to help distinguish infrastructure problems from application bottlenecks.

## **20. Troubleshooting methodology**

Professional Linux administration is less about memorizing commands and more about using a repeatable diagnostic process.

### **20.1 General diagnostic workflow**

1. **Establish the symptom**

   Identify what failed, when it started, and what changed.
2. **Check system availability**

   Confirm that the host, network, and affected service are reachable.
3. **Inspect logs**

   Review application logs, service logs, and kernel messages.
4. **Check resource saturation**

   Examine CPU, memory, disk, network, file descriptors, and process limits.
5. **Check dependencies**

   Verify DNS, database, cache, message broker, external endpoints, and certificates.
6. **Form and test a hypothesis**

   Use targeted commands and collect evidence before changing the system.
7. **Recover safely**

   Apply a controlled fix, validate it, and monitor for recurrence.
8. **Document the result**

   Record the root cause, impact, remediation, and preventive actions.

### **20.2 Common problems and first diagnostic commands**

| Symptom             | Start with                               |
| ------------------- | ---------------------------------------- |
| Server unreachable  | `ip addr`, `ip route`, `ss -tulpen`      |
| Service won't start | `systemctl status`, `journalctl -u`      |
| High CPU            | `top`, `pidstat`, `perf`                 |
| High memory         | `free`, `vmstat`, `ps aux --sort=-%mem`  |
| Disk full           | `df -h`, `du -xhd1`, `df -i`             |
| Slow storage        | `iostat -xz`, `iotop`                    |
| Port unavailable    | `ss -tulpen`, `lsof -i`                  |
| DNS failure         | `getent hosts`, `dig`                    |
| Permission denied   | `id`, `namei -l`, `getfacl`              |
| Too many open files | `ulimit -n`, `/proc/PID/limits`, `lsof`  |
| Process stuck       | `ps`, `strace -p`, `cat /proc/PID/wchan` |
| Kernel problem      | `journalctl -k`, `dmesg -T`              |

### **20.3 Example: API service is unavailable**

Assume a payment API is expected to listen on TCP port 8080.

First check the service:

```
sudo systemctl status payment-api
```

Then check logs:

```
sudo journalctl -u payment-api -n 100 --no-pager
```

Check whether the port is listening:

```
sudo ss -ltnp | grep ':8080'
```

Test locally:

```
curl -v http://127.0.0.1:8080/health
```

Check host firewall:

```
sudo nft list ruleset
```

Check dependencies:

```
getent hosts database.internal
nc -vz database.internal 5432
```

This sequence helps separate service startup problems, application failures, dependency failures, bind-address problems, and network filtering.

### **20.4 Example: PostgreSQL is slow**

Start with:

```
free -h
vmstat 1
iostat -xz 1
```

Then examine PostgreSQL:

```
sudo -u postgres psql -c "SELECT * FROM pg_stat_activity;"
```

Investigate:

- CPU saturation.
- Memory pressure and swapping.
- Disk latency.
- Connection count.
- Long-running queries.
- Lock contention.
- Autovacuum activity.
- Connection pool exhaustion.

Do not immediately increase memory limits or restart PostgreSQL. First identify the bottleneck and its impact.

## **21. Linux engineering best practices**

### **21.1 System administration**

- Prefer supported distribution packages.
- Keep the kernel and userspace security-patched.
- Use configuration management for repeatable environments.
- Avoid unnecessary manual changes to production servers.
- Maintain an accurate inventory of packages and services.
- Use `systemd` or an equivalent supervisor for long-running services.
- Establish resource limits and monitoring.
- Maintain tested backup and recovery procedures.

### **21.2 Application deployment**

- Run applications as dedicated non-root users.
- Keep executables separate from application data.
- Store configuration outside application binaries.
- Restrict configuration and secret-file permissions.
- Use explicit service dependencies and restart policies.
- Send logs to a centralized logging system.
- Use health and readiness checks.
- Support graceful shutdown.
- Make deployments repeatable and rollback-capable.

A reasonable Linux application layout:

```
/opt/payment-api/
    bin/
        payment-api
    releases/
        1.0.0/
        1.1.0/

/etc/payment-api/
    application.toml

/var/lib/payment-api/
    state/

/var/log/payment-api/
    application.log

/run/payment-api/
    application.sock
```

The exact layout depends on the distribution, deployment method, and service requirements. Avoid storing application state inside a directory that deployment automation routinely replaces.

### **21.3 Production security**

- Apply least privilege at user, group, filesystem, and process levels.
- Use SSH keys and restricted administrative access.
- Enforce firewall policies.
- Prefer TLS for remote communication.
- Use SELinux or AppArmor where supported.
- Apply appropriate systemd sandboxing.
- Protect secrets with a dedicated secret-management system.
- Audit privileged actions.
- Keep system time synchronized.
- Review access and service exposure periodically.

### **21.4 Reliability and resilience**

- Use redundant infrastructure for critical services.
- Monitor storage health and capacity.
- Define recovery point objective (RPO) and recovery time objective (RTO).
- Test restoration, not merely backup creation.
- Use graceful service termination.
- Plan for disk-full and memory-pressure scenarios.
- Monitor certificate and key expiration.
- Establish incident-response procedures.
- Test kernel and package updates before production rollout.

## **22. Linux in a fintech and payment-processing environment**

Linux is a natural platform for the backend infrastructure of a payment organization. The important part is to treat the operating system as a controlled component of the payment environment.

### **22.1 Example infrastructure layout**

**External systems**

Bank systems · POS terminals · Acquirers · IoT devices

**Linux network and security layer**

Firewall · Reverse proxy · TLS termination · Network segmentation

**Application layer**

**Payment switch**

Rust / C

**API services**

Python / Rust

**MQTT broker**

Mosquitto

**Background workers**

Python / Rust

**Data layer**

**PostgreSQL**

Persistent transactional data

**Redis**

Cache and ephemeral state

**Operations and security**

Prometheus · Grafana · Centralized logs · Audit · Backup · Security monitoring

### **22.2 Operating-system responsibilities**

| Area                  | Linux engineering responsibility                  |
| --------------------- | ------------------------------------------------- |
| Host security         | Hardening, patching, access control               |
| Network               | Segmentation, firewall, routing, TLS              |
| Application execution | Service accounts, process management              |
| Data protection       | Storage permissions, encryption, backup           |
| Cryptography          | Secure key handling and HSM connectivity          |
| Observability         | Logs, metrics, traces, audit                      |
| Availability          | Failover, monitoring, recovery                    |
| Change management     | Approved updates and configuration changes        |
| Supply chain          | Package provenance, vulnerability tracking        |
| Incident response     | Evidence preservation, investigation, remediation |

### **22.3 Important payment-system considerations**

1\. **Sensitive-data protection:** prevent sensitive payment data and authentication information from appearing in shell history, process arguments, logs, temporary files, crash dumps, or diagnostic captures.

2\. **HSM integration:** protect HSM credentials and key-management interfaces. Use controlled access, secure channels, and the HSM's approved key-management mechanisms.

3\. **System time:** maintain reliable time synchronization because timestamps support transaction correlation, audit trails, reconciliation, and incident investigation.

4\. **Network isolation:** separate management, application, database, and external connectivity according to the security architecture.

5\. **Service identity:** use dedicated service accounts and narrowly scoped filesystem and network access.

6\. **Evidence and auditability:** retain appropriate system, authentication, configuration-change, and security events with controlled access and retention.

7\. **Change control:** test operating-system updates and configuration changes in a representative environment before deployment.

Linux hardening is one component of compliance. It does not by itself establish PCI DSS compliance; the complete environment, its people, processes, applications, and technical controls must be assessed against applicable requirements.

## **23. Essential Linux command reference**

A compact reference for everyday engineering work.

| Task                     | Command                    |
| ------------------------ | -------------------------- |
| Kernel version           | `uname -r`                 |
| Distribution information | `cat /etc/os-release`      |
| Current user             | `whoami`                   |
| User identity            | `id`                       |
| Current directory        | `pwd`                      |
| List files               | `ls -lah`                  |
| Disk capacity            | `df -hT`                   |
| Directory size           | `du -sh PATH`              |
| Block devices            | `lsblk -f`                 |
| Memory                   | `free -h`                  |
| CPU information          | `lscpu`                    |
| Processes                | `ps aux`                   |
| Process tree             | `pstree -p`                |
| CPU monitoring           | `top`                      |
| Network interfaces       | `ip addr`                  |
| Routing table            | `ip route`                 |
| Listening ports          | `ss -tulpen`               |
| DNS lookup               | `getent hosts DOMAIN`      |
| TCP test                 | `nc -vz HOST PORT`         |
| Open files               | `lsof -p PID`              |
| Kernel messages          | `dmesg -T`                 |
| Service status           | `systemctl status SERVICE` |
| Service logs             | `journalctl -u SERVICE`    |
| Current boot logs        | `journalctl -b`            |
| Firewall rules           | `nft list ruleset`         |
| File permissions         | `stat FILE`                |
| File ACL                 | `getfacl FILE`             |
| System limits            | `ulimit -a`                |
| System calls             | `strace COMMAND`           |
| Disk I/O                 | `iostat -xz 1`             |
| CPU profiling            | `perf top`                 |
| Scheduled jobs           | `systemctl list-timers`    |
| Mounts                   | `findmnt`                  |

### **23.1 Essential configuration files**

| File                   | Purpose                        |
| ---------------------- | ------------------------------ |
| `/etc/os-release`      | Distribution identity          |
| `/etc/fstab`           | Persistent filesystem mounts   |
| `/etc/hosts`           | Static hostname mappings       |
| `/etc/hostname`        | System hostname                |
| `/etc/resolv.conf`     | Resolver configuration         |
| `/etc/passwd`          | User accounts                  |
| `/etc/group`           | Groups                         |
| `/etc/shadow`          | Password hashes and aging      |
| `/etc/sudoers`         | Sudo policy                    |
| `/etc/ssh/sshd_config` | SSH server configuration       |
| `/etc/sysctl.conf`     | Kernel parameter configuration |
| `/etc/systemd/`        | Systemd configuration          |
| `/etc/cron*`           | Cron configuration, where used |
| `/var/log/`            | System and application logs    |
| `/proc/`               | Process and kernel information |
| `/sys/`                | Kernel and device interfaces   |

## **24. Linux learning roadmap**

The following sequence builds practical competence progressively.

## **Linux mastery progression**

1. **Foundation**

   Essential
   - Linux architecture and distributions
   - Terminal, shell, and filesystem
   - Navigation and text processing
   - Users, groups, permissions
   - Package management
2. **System administration**
   - Processes and signals
   - Memory and CPU
   - Storage and filesystems
   - Networking and firewall
   - systemd and logging
3. **Software engineering**
   - GCC, Clang, GDB, Make, CMake
   - Rust and Python development
   - System calls and ELF
   - Shell automation
   - Debugging and profiling
4. **Infrastructure engineering**
   - SSH and host hardening
   - DNS and network troubleshooting
   - Services and deployment
   - Monitoring and alerting
   - Backup and recovery
5. **Advanced Linux**
   - Namespaces and cgroups
   - Kernel configuration and modules
   - eBPF and performance analysis
   - Containers and isolation
   - Advanced networking and storage
6. **Specialized engineering**
   - Embedded Linux
   - Cross-compilation
   - Yocto / Buildroot
   - Device drivers and hardware interfaces
   - Real-time and low-latency Linux

## **25. Practical projects**

These exercises will help turn Linux knowledge into engineering capability.

| Project                    | What you learn                                  |
| -------------------------- | ----------------------------------------------- |
| 1. Linux workstation setup | Packages, users, directories, development tools |
| 2. Rust service deployment | systemd, service users, logs, restart policy    |
| 3. Python API deployment   | Virtual environments, Nginx, networking         |
| 4. PostgreSQL server setup | Storage, access control, backups                |
| 5. Redis server hardening  | Network security, service isolation             |
| 6. MQTT IoT gateway        | Networking, TLS, service management             |
| 7. Host monitoring         | Node Exporter, Prometheus, Grafana              |
| 8. Container deployment    | Docker, namespaces, cgroups, volumes            |
| 9. Firewall configuration  | nftables, network segmentation                  |
| 10. Embedded Linux image   | Buildroot or Yocto, cross-compilation           |

### **Project 1 — Deploy a production-style Rust service**

Your target architecture:

```
Client
  │
  ▼
Nginx
  │
  ▼
Rust API service
  │
  ├── PostgreSQL
  ├── Redis
  └── Structured logs
```

Requirements:

- Dedicated Linux service user.
- Rust release binary.
- systemd unit.
- Nginx reverse proxy.
- TLS configuration.
- Firewall rules.
- Health endpoint.
- Structured logging.
- Resource limits.
- Restart policy.
- Centralized monitoring.
- Documented deployment and rollback procedure.

### **Project 2 — Build a Linux diagnostics toolkit**

Create a Bash utility that reports:

- Kernel version.
- Distribution version.
- CPU information.
- Memory usage.
- Disk utilization.
- Filesystem inode usage.
- Listening network ports.
- Failed systemd services.
- Recent kernel errors.
- System uptime.

The output should be suitable for an operations engineer to attach to an incident report.

### **Project 3 — Build a Linux-based IoT gateway**

Use a Linux machine or development board to:

- Connect to a device through serial or Ethernet.
- Collect device telemetry.
- Publish data over MQTT/TLS.
- Persist messages during connectivity loss.
- Reconnect safely.
- Monitor CPU, memory, and disk.
- Run the agent as a systemd service.
- Support remote updates and recovery.

## **26. Knowledge assessment**

Use these questions to check whether you understand the material.

**Linux fundamentals quiz**

0/8 answered

**1. What is Linux, strictly speaking?**

A complete desktop environment

The operating-system kernel

A package manager

A shell

**2. Which directory normally contains system-wide configuration?**

/etc

/proc

/tmp

/dev

**3. Which command displays listening TCP and UDP sockets?**

df -h

ss -tulpen

free -h

lsblk

**4. What does systemctl enable generally do?**

Immediately terminate a service

Configure a service to start automatically

Display service logs

Compile the service

**5. What is the purpose of Linux cgroups?**

Manage source code

Control and account for process resource usage

Resolve DNS

Encrypt filesystems

**6. Which command inspects systemd service logs?**

journalctl -u SERVICE

chmod SERVICE

mount SERVICE

lscpu SERVICE

**7. Which feature helps isolate process ID views?**

PID namespace

Filesystem inode

Swap partition

Shell alias

**8. What should generally be used before SIGKILL?**

SIGTERM

SIGSTOP

SIGCONT

SIGCHLD

Check answers

## **27. Recommended references and documentation**

Prefer official documentation and primary technical references.

1. Linux Kernel Documentation — [Official kernel documentation](https://docs.kernel.org/?utm_source=chatgpt.com). Kernel architecture, memory, filesystems, networking, drivers, and security.

2. The Linux Kernel Archives — [Kernel releases and source](https://www.kernel.org/?utm_source=chatgpt.com). Stable, mainline, and long-term kernel releases.


3. Linux man-pages project — [Linux system call and library documentation](https://www.kernel.org/doc/man-pages/?utm_source=chatgpt.com).

4. systemd — [systemd manual pages](https://www.freedesktop.org/software/systemd/man/latest/?utm_source=chatgpt.com). Service management, units, execution controls, and logging.


5. GNU Bash — [Bash reference manual](https://www.gnu.org/software/bash/manual/?utm_source=chatgpt.com).

6. GNU Coreutils — [Core utilities manual](https://www.gnu.org/software/coreutils/manual/?utm_source=chatgpt.com).

7. Linux Security Modules — [Kernel security framework documentation](https://docs.kernel.org/admin-guide/LSM/?utm_source=chatgpt.com).

8. The Yocto Project — [Embedded Linux build documentation](https://docs.yoctoproject.org/?utm_source=chatgpt.com).

9. Buildroot — [Buildroot documentation](https://buildroot.org/docs.html?utm_source=chatgpt.com).

10. Docker — [Container documentation](https://docs.docker.com/?utm_source=chatgpt.com).

### **Suggested books**

- *The Linux Programming Interface* — Michael Kerrisk.
- *Linux Kernel Development* — Robert Love.
- *How Linux Works* — Brian Ward.
- *UNIX and Linux System Administration Handbook* — Evi Nemeth et al.
- *Linux Device Drivers* — Jonathan Corbet, Alessandro Rubini, and Greg Kroah-Hartman (older edition; use alongside current kernel documentation).

