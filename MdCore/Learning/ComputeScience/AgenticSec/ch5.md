# **Volume VI — Agentic Security Engineering, Advanced OffSec & Autonomous Cyber Defense**

## **Part II — Technical Foundations for Offensive and Defensive Operations**

# **Chapter 05 — Linux, Windows and Operating System Internals**

## **5.1. Introduction**

Operating systems form the foundation of almost every cybersecurity assessment.

Applications, databases, containers, identity services, security agents, and network services ultimately depend on operating-system mechanisms for process execution, memory management, access control, networking, storage, and resource isolation.

Understanding operating-system internals is essential for:

- Penetration testing and privilege-escalation assessment.
- Malware analysis and reverse engineering.
- Digital forensics and incident response.
- Endpoint detection and response.
- Secure system administration.
- Kernel and driver security.
- Container and cloud security.
- Exploit research and vulnerability analysis.
- Threat hunting and detection engineering.

This chapter studies Linux and Windows from both offensive and defensive perspectives, with emphasis on how operating systems enforce security boundaries and how those boundaries can fail.

### **Learning objectives**

By the end of this chapter, you should be able to:

1. Explain operating-system architecture and kernel responsibilities.
2. Understand processes, threads, memory, and system calls.
3. Explain privilege levels and user/kernel boundaries.
4. Understand Linux users, groups, permissions, capabilities, and namespaces.
5. Understand Windows security architecture, tokens, SIDs, and access control.
6. Analyze Linux and Windows processes and services.
7. Understand persistence mechanisms and startup execution paths.
8. Interpret operating-system security logs.
9. Recognize common operating-system vulnerabilities.
10. Connect operating-system internals to offensive security, defensive engineering, and digital forensics.

## **5.2. Operating-system architecture**

An operating system manages the interaction between applications and hardware.

Its major responsibilities include:

- Process and thread management.
- Memory allocation and protection.
- Device management.
- File-system management.
- Networking.
- User and group management.
- Security enforcement.
- Scheduling and resource allocation.
- Inter-process communication.
- System logging and auditing.

### **5.2.1. High-level architecture**

```
+------------------------------------------------+
|                USER APPLICATIONS               |
|                                                |
| Browser | API Server | Database | Security Tool |
+------------------------+-----------------------+
                         |
                         v
+------------------------------------------------+
|              USER-SPACE LIBRARIES              |
|                                                |
| libc | Win32 API | Runtime Libraries | SDKs    |
+------------------------+-----------------------+
                         |
                         v
+------------------------------------------------+
|                SYSTEM CALL INTERFACE           |
+------------------------+-----------------------+
                         |
                         v
+------------------------------------------------+
|                    KERNEL                      |
|                                                |
| Process Management | Memory Management         |
| File Systems       | Networking                |
| Device Drivers     | Security Enforcement      |
| Scheduling         | IPC                       |
+------------------------+-----------------------+
                         |
                         v
+------------------------------------------------+
|                    HARDWARE                    |
|                                                |
| CPU | RAM | Storage | Network | Peripheral      |
+------------------------------------------------+
```

### **5.2.2. Kernel responsibilities**

The kernel is the central privileged component of an operating system.

It manages:

**CPU scheduling**

Determines which processes or threads receive CPU time.

**Memory management**

Controls virtual memory, physical memory allocation, page tables, and memory protection.

**Process management**

Creates, terminates, and manages processes.

**Device management**

Provides controlled interaction with hardware through device drivers.

**File-system operations**

Manages access to files, directories, storage devices, and metadata.

**Network stack**

Processes network packets and implements transport and network-layer functionality.

**Security enforcement**

Enforces permissions, isolation, access checks, and other security mechanisms.

A compromise of the kernel can undermine many protections that operate above it. Kernel vulnerabilities therefore deserve particular attention.

## **5.3. Kernel architecture models**

### **5.3.1. Monolithic kernels**

A monolithic kernel implements many operating-system services within kernel space.

Examples include Linux and traditional Unix-like kernels.

Advantages:

- Efficient communication between kernel components.
- Direct access to kernel services.
- Mature driver and subsystem ecosystem.

Challenges:

- Kernel bugs can affect the whole system.
- Large privileged codebase.
- Driver vulnerabilities can become serious security issues.

### **5.3.2. Microkernels**

A microkernel keeps the core kernel relatively small and moves more services into user space.

Typical responsibilities retained by the kernel include:

- Scheduling.
- Basic memory management.
- Inter-process communication.
- Fundamental hardware abstractions.

Advantages:

- Smaller privileged codebase.
- Potentially stronger fault isolation.
- Reduced kernel attack surface.

Challenges:

- More complex communication architecture.
- Potential performance and engineering trade-offs.

### **5.3.3. Hybrid kernels**

Hybrid architectures combine characteristics of monolithic and microkernel designs.

Windows NT uses a hybrid architecture.

The distinction between these models is useful when evaluating trusted computing boundaries, driver exposure, and failure isolation.

## **5.4. User mode and kernel mode**

Modern processors provide privilege levels to separate ordinary application execution from privileged system operations.

On common x86 architectures, this is associated with CPU privilege rings.

```
         HIGHER PRIVILEGE
                |
                v
        +---------------+
        |   Ring 0      |
        | Kernel Mode   |
        +---------------+
                |
         Controlled Transition
                |
                v
        +---------------+
        |   Ring 3      |
        | User Mode     |
        +---------------+
                |
                v
         LOWER PRIVILEGE
```

Applications normally execute in user mode. Kernel code executes with greater privilege.

### **5.4.1. Why user/kernel separation matters**

An ordinary application should not be able to:

- Read arbitrary kernel memory.
- Directly modify protected kernel data structures.
- Control hardware without authorization.
- Bypass operating-system access checks.
- Modify other processes' protected memory arbitrarily.

The operating system mediates access to privileged resources.

### **5.4.2. System calls**

A system call is a controlled mechanism through which a user-space application requests a kernel service.

Examples in Linux include:

- `openat()`
- `read()`
- `write()`
- `close()`
- `fork()`
- `execve()`
- `mmap()`
- `socket()`
- `connect()`

Windows exposes system services through documented APIs and lower-level native interfaces.

A simplified execution path:

```
Application
    |
    v
Library Function
    |
    v
System Call
    |
    v
Kernel Validates Request
    |
    v
Kernel Performs Operation
    |
    v
Result Returned to Application
```

### **5.4.3. Security significance**

System calls are important because they represent transitions between application-controlled data and privileged operating-system functionality.

Potential problems include:

- Incorrect input validation.
- Improper authorization checks.
- Memory corruption.
- Race conditions.
- Resource exhaustion.
- Unsafe driver interfaces.

System-call monitoring can also provide useful telemetry for endpoint detection and incident investigation.

## **5.5. Processes and threads**

### **5.5.1. Process**

A process is an executing program instance with its own execution context and resource ownership.

A process may contain:

- Virtual address space.
- Executable code.
- Data sections.
- Heap.
- Stack.
- Open file descriptors or handles.
- Environment variables.
- Security credentials.
- One or more threads.

### **5.5.2. Thread**

A thread is an execution unit within a process.

Threads in the same process typically share:

- Address space.
- Process-level resources.
- Open file descriptors or handles, subject to platform behavior.

Each thread maintains its own execution state, including a stack and register context.

### **5.5.3. Process versus thread**

| Property           | Process                      | Thread                                    |
| ------------------ | ---------------------------- | ----------------------------------------- |
| Execution unit     | Independent program instance | Execution path within a process           |
| Address space      | Normally separate            | Shared within process                     |
| Resource ownership | Process-level resources      | Uses process resources                    |
| Communication      | IPC mechanisms               | Shared memory and synchronization         |
| Failure impact     | Often limited to process     | May affect the whole process              |
| Security boundary  | Stronger default separation  | Not normally a separate security boundary |

### **5.5.4. Process lifecycle**

```
          Process Creation
                 |
                 v
              Ready
                 |
                 v
              Running
                 |
        +--------+--------+
        |                 |
        v                 v
      Waiting           Running
        |                 |
        +--------+--------+
                 |
                 v
              Finished
                 |
                 v
             Terminated
```

The precise states and scheduling transitions differ between operating systems.

### **5.5.5. Process security implications**

An attacker or malicious program may attempt to:

- Execute unauthorized processes.
- Abuse inherited permissions.
- Manipulate other processes.
- Access process memory.
- Inject code into another process.
- Establish persistence through services or startup mechanisms.
- Hide suspicious process activity.

Defensive monitoring should establish what process executed, under which identity, with what command line, from which parent process, and with which relevant network or file activity.

## **5.6. Memory management and process address spaces**

Memory management is central to both system reliability and security.

### **5.6.1. Virtual memory**

Modern operating systems provide each process with a virtual address space.

The operating system and hardware memory-management unit translate virtual addresses into physical memory locations.

```
             PROCESS A
        Virtual Address Space
                 |
                 v
        +-------------------+
        | Code              |
        +-------------------+
        | Read-only Data    |
        +-------------------+
        | Data              |
        +-------------------+
        | Heap              |
        |                   |
        |       ...         |
        |                   |
        | Stack             |
        +-------------------+
                 |
                 v
           Page Tables
                 |
                 v
           Physical RAM
```

The exact memory layout differs by architecture, operating system, compiler, executable format, and runtime.

### **5.6.2. Important memory regions**

| Region                | Purpose                                            |
| --------------------- | -------------------------------------------------- |
| Text/code             | Executable instructions                            |
| Read-only data        | Constants and immutable data                       |
| Initialized data      | Initialized global/static variables                |
| BSS                   | Zero-initialized global/static variables           |
| Heap                  | Dynamic memory allocation                          |
| Stack                 | Function calls, local variables, return state      |
| Memory-mapped regions | Shared libraries, mapped files, anonymous mappings |

### **5.6.3. Memory protection**

Modern systems implement protections such as:

**ASLR — Address Space Layout Randomization**

Randomizes relevant memory locations to make memory addresses less predictable.

**DEP / NX — Data Execution Prevention / No Execute**

Prevents execution from memory pages that are not marked executable.

**Stack canaries**

Detect certain forms of stack corruption before sensitive control flow completes.

**W^X**

A memory-protection principle that discourages memory from being writable and executable simultaneously.

**Control-flow protection**

Mechanisms that constrain certain classes of unintended control-flow changes.

### **5.6.4. Memory vulnerabilities**

Common memory-related weaknesses include:

- Buffer overflow.
- Stack overflow.
- Heap overflow.
- Use-after-free.
- Double free.
- Out-of-bounds read.
- Out-of-bounds write.
- Integer overflow.
- Type confusion.
- Race conditions involving memory.

These weaknesses are especially relevant when assessing native applications, embedded software, operating-system components, drivers, and security tools written in C or C++.

### **5.6.5. Defensive memory engineering**

Recommended practices include:

- Use memory-safe languages where practical.
- Validate buffer sizes and boundaries.
- Apply safe allocation and deallocation practices.
- Enable compiler hardening.
- Use sanitizers during testing.
- Fuzz parsers and protocol handlers.
- Enable operating-system exploit mitigations.
- Keep kernels, libraries, and drivers patched.

Useful technologies include AddressSanitizer, UndefinedBehaviorSanitizer, Valgrind, AFL++, and libFuzzer.

## **5.7. Linux operating-system internals**

Linux is a widely used operating system in servers, cloud infrastructure, embedded systems, containers, networking appliances, and security platforms.

A security engineer should understand Linux not merely as a command-line environment, but as a system of kernel interfaces, processes, credentials, permissions, namespaces, capabilities, services, and security modules.

### **5.7.1. Linux architecture**

```
+--------------------------------------------------+
|                 USER APPLICATIONS                |
|                                                  |
| Shell | Web Server | Database | Security Agents  |
+---------------------------+----------------------+
                            |
                            v
+--------------------------------------------------+
|              USER-SPACE LIBRARIES                |
|                                                  |
| glibc | OpenSSL | systemd libraries | runtimes   |
+---------------------------+----------------------+
                            |
                            v
+--------------------------------------------------+
|                LINUX SYSTEM CALLS                |
+---------------------------+----------------------+
                            |
                            v
+--------------------------------------------------+
|                  LINUX KERNEL                    |
|                                                  |
| Scheduler | Memory | VFS | Network Stack        |
| Drivers   | IPC    | Namespaces | Security       |
+---------------------------+----------------------+
                            |
                            v
+--------------------------------------------------+
|                    HARDWARE                      |
+--------------------------------------------------+
```

### **5.7.2. Linux filesystem hierarchy**

The Linux filesystem hierarchy organizes system files, configuration, executable programs, logs, and runtime information.

| Directory  | Purpose                                               | Security relevance              |
| ---------- | ----------------------------------------------------- | ------------------------------- |
| `/`        | Root filesystem                                       | Overall filesystem structure    |
| `/bin`     | Essential user commands on traditional layouts        | Executable integrity            |
| `/sbin`    | System administration commands on traditional layouts | Privileged administration       |
| `/etc`     | System configuration                                  | Sensitive configuration         |
| `/home`    | User home directories                                 | User data and permissions       |
| `/root`    | Root user's home                                      | Privileged user data            |
| `/var`     | Variable data                                         | Logs, queues, application state |
| `/var/log` | System and application logs                           | Investigation and audit         |
| `/tmp`     | Temporary files                                       | Temporary-file security         |
| `/var/tmp` | Temporary files with longer persistence expectations  | File lifecycle                  |
| `/usr`     | Userland applications and shared resources            | Software integrity              |
| `/opt`     | Optional third-party software                         | Application installation        |
| `/dev`     | Device interfaces                                     | Hardware access                 |
| `/proc`    | Process and kernel information                        | Runtime visibility              |
| `/sys`     | Kernel and device information                         | Kernel and hardware interfaces  |
| `/run`     | Volatile runtime data                                 | Runtime services and sockets    |
| `/boot`    | Boot-related files                                    | Boot integrity                  |

Modern Linux distributions may merge traditional directories such as `/bin` and `/sbin` into `/usr`. Do not assume every distribution uses an identical layout.

### **5.7.3. Linux users and groups**

Linux uses user and group identities to control access to resources.

Important identities include:

- Root user.
- System users.
- Service accounts.
- Regular human users.
- Supplementary groups.

Every process executes with credentials that influence which operations it can perform.

Useful commands:

```
id
whoami
getent passwd
getent group
groups
```

Important account-related files:

```
/etc/passwd
/etc/shadow
/etc/group
/etc/gshadow
```

`/etc/passwd` contains account information, while password hashes and related password-aging information are generally maintained in `/etc/shadow`.

Do not treat the presence of a user in `/etc/passwd` as evidence that the account is active or usable. Account status, shells, authentication configuration, and other controls must also be evaluated.

### **5.7.4. Linux file permissions**

Linux traditionally represents file permissions using three classes:

- Owner.
- Group.
- Others.

Each class has three principal permission bits:

- Read (`r`).
- Write (`w`).
- Execute (`x`).

Example:

```
-rwxr-x---
```

Interpretation:

| Class  | Permissions          |
| ------ | -------------------- |
| Owner  | Read, write, execute |
| Group  | Read, execute        |
| Others | No access            |

Numeric representation:

| Permission             | Value |
| ---------------------- | ----- |
| Read                   | 4     |
| Write                  | 2     |
| Execute                | 1     |
| Read + Write           | 6     |
| Read + Execute         | 5     |
| Read + Write + Execute | 7     |

Example:

```
chmod 750 application.sh
```

This grants:

- Owner: full permissions.
- Group: read and execute.
- Others: no permissions.

### **5.7.5. Special permission bits**

Three important special permission mechanisms are:

**SUID — Set User ID**

An executable with the SUID bit may execute with the effective user identity of its owner.

**SGID — Set Group ID**

On executables, SGID can provide the effective group identity of the file owner. On directories, it commonly causes newly created entries to inherit the directory's group.

**Sticky bit**

On shared directories, it restricts who can remove or rename entries.

Example:

```
ls -l /usr/bin/passwd
```

An executable may display an `s` in its owner permission position.

Security assessment should identify unusual SUID/SGID executables and evaluate whether they are necessary, securely maintained, and correctly configured.

### **5.7.6. Linux capabilities**

Traditional Unix privilege handling often relies on root and non-root identities.

Linux capabilities divide privileged operations into more granular permissions.

Examples include:

- `CAP_NET_ADMIN`
- `CAP_NET_RAW`
- `CAP_SYS_ADMIN`
- `CAP_CHOWN`
- `CAP_DAC_OVERRIDE`
- `CAP_SETUID`
- `CAP_SYS_PTRACE`

Capabilities are relevant to:

- Container security.
- Service hardening.
- Privilege reduction.
- Network administration.
- Process inspection.
- Privilege-escalation assessment.

Inspect capabilities using:

```
getcap -r /usr/bin /usr/sbin 2>/dev/null
```

Inspect the current process capability state through:

```
grep '^Cap' /proc/self/status
```

`CAP_SYS_ADMIN` is particularly broad and should not be granted casually.

### **5.7.7. Linux process inspection**

Important commands:

```
ps aux
ps -ef
top
htop
pstree
pgrep
pidof
```

Process details can also be examined under:

```
/proc/<PID>/
```

Useful entries include:

| Entry     | Information                    |
| --------- | ------------------------------ |
| `cmdline` | Process command line           |
| `status`  | Process status and credentials |
| `maps`    | Memory mappings                |
| `fd/`     | Open file descriptors          |
| `exe`     | Executable reference           |
| `cwd`     | Working directory              |
| `environ` | Process environment            |

Access to some entries is restricted by permissions, mount options, and kernel security settings.

**Defensive application:** Process ancestry, executable paths, command lines, open network sockets, and file descriptors can help investigators identify suspicious activity.

### **5.7.8. Linux process creation**

Linux commonly uses process-creation and execution mechanisms such as:

- `fork()`
- `clone()`
- `execve()`
- `wait()`
- `exit()`

A simplified process execution flow:

```
Parent Process
      |
      v
  fork()/clone()
      |
      v
 Child Process
      |
      v
   execve()
      |
      v
 New Program Image
      |
      v
 Program Execution
```

Modern Linux threading and process creation involve `clone()` and related mechanisms. The exact behavior depends on the flags and runtime.

This process model matters for investigating parent-child process relationships, service execution, shell activity, and suspicious command execution.

### **5.7.9. Linux services and systemd**

Many Linux distributions use systemd to manage system services and initialization.

Useful commands:

```
systemctl status ssh
systemctl list-units --type=service
systemctl list-unit-files
systemctl is-enabled ssh
journalctl -u ssh
```

A systemd unit can define:

- Service execution.
- User identity.
- Environment variables.
- Dependencies.
- Restart behavior.
- Resource restrictions.
- Security hardening options.

Security assessment should inspect:

- Services enabled at boot.
- Unnecessary listening services.
- Privileged service identities.
- Writable service executables and configuration.
- Service environment files.
- Restart and failure behavior.
- Service-specific sandboxing options.

A service running as root deserves particular scrutiny. Where possible, use dedicated service accounts and systemd restrictions such as filesystem protections and capability restrictions.

### **5.7.10. Linux networking**

Important Linux networking commands:

```
ip addr
ip route
ip link
ss -tulpn
ss -antp
ip neigh
```

Useful files and interfaces:

```
/etc/hosts
/etc/resolv.conf
/etc/hostname
/proc/net/
/sys/class/net/
```

Understand:

- Network interfaces.
- Routing tables.
- Neighbor discovery.
- DNS resolution.
- Listening sockets.
- Firewall rules.
- Network namespaces.
- Packet filtering.

Linux firewall technologies include nftables and, on some systems, compatibility interfaces such as iptables.

### **5.7.11. Linux security modules**

Linux Security Modules (LSM) provide a framework for additional security controls.

Important implementations include:

- SELinux.
- AppArmor.
- Landlock.
- Smack.

**SELinux** uses mandatory access-control policies and security labels to constrain processes and resources.

**AppArmor** applies application-oriented security profiles to restrict program behavior.

**Landlock** provides an unprivileged application sandboxing mechanism for restricting filesystem and other supported access.

These controls can reduce the damage caused by compromised services.

### **5.7.12. Linux audit and logging**

Important logging components include:

- systemd journal.
- Traditional syslog facilities.
- auditd.
- Application logs.
- Authentication logs.
- Kernel logs.

Useful commands:

```
journalctl
journalctl -k
journalctl -p warning
dmesg
last
lastb
```

Common log locations include:

```
/var/log/auth.log
/var/log/secure
/var/log/syslog
/var/log/messages
/var/log/audit/audit.log
```

The exact files vary by distribution and logging configuration.

For advanced investigation, Linux Audit can capture security-relevant events such as selected system calls, identity changes, and file access activity.

## **5.8. Windows operating-system internals**

Windows is widely deployed in enterprise endpoints, servers, identity infrastructure, and business applications.

Security professionals must understand its object security model, access tokens, authentication subsystems, services, registry, event logging, and system protection mechanisms.

### **5.8.1. Windows architecture**

```
+--------------------------------------------------+
|                 USER APPLICATIONS                |
|                                                  |
| Browser | Office | Database | Enterprise Apps   |
+---------------------------+----------------------+
                            |
                            v
+--------------------------------------------------+
|                 USER MODE                       |
|                                                  |
| Win32 Applications | Runtime Libraries          |
| Windows Subsystems | Services                    |
+---------------------------+----------------------+
                            |
                            v
+--------------------------------------------------+
|                 SYSTEM SERVICES                 |
|                                                  |
| Security Reference Monitor | Object Manager      |
| I/O Manager | Memory Manager | Process Manager  |
+---------------------------+----------------------+
                            |
                            v
+--------------------------------------------------+
|                  KERNEL MODE                     |
|                                                  |
| NT Kernel | HAL | Device Drivers                 |
+---------------------------+----------------------+
                            |
                            v
+--------------------------------------------------+
|                    HARDWARE                      |
+--------------------------------------------------+
```

Windows uses a hybrid kernel architecture. Its internal subsystems are more complex than this simplified diagram suggests.

### **5.8.2. Important Windows components**

| Component                  | Responsibility                                                |
| -------------------------- | ------------------------------------------------------------- |
| NT Kernel                  | Core scheduling, synchronization, and low-level services      |
| HAL                        | Hardware abstraction                                          |
| Executive                  | Core operating-system services                                |
| Object Manager             | Manages kernel objects and object namespaces                  |
| Memory Manager             | Virtual memory and memory protection                          |
| I/O Manager                | Coordinates I/O operations and drivers                        |
| Security Reference Monitor | Enforces access checks                                        |
| Configuration Manager      | Manages the registry                                          |
| Process Manager            | Process and thread management                                 |
| Windows Services           | Background service execution                                  |
| LSASS                      | Local security authority and authentication-related functions |

### **5.8.3. Windows processes and threads**

Windows processes contain resources such as:

- Virtual address space.
- Executable image.
- Handles.
- Environment.
- Security context.
- One or more threads.

Windows threads have their own execution state, including registers, stack, and scheduling information.

Useful commands:

```
Get-Process
Get-Service
Get-CimInstance Win32_Process
tasklist
tasklist /svc
```

Useful diagnostic tools:

- Process Explorer.
- Process Monitor.
- Windows Performance Recorder.
- Windows Performance Analyzer.
- Windows Debugger.

### **5.8.4. Windows handles and objects**

Windows represents many operating-system resources as objects.

Examples include:

- Processes.
- Threads.
- Files.
- Registry keys.
- Events.
- Mutexes.
- Semaphores.
- Tokens.

Applications access many of these resources through handles.

The Object Manager maintains object namespaces and supports security checks associated with object access.

This is important when assessing:

- Unauthorized process access.
- Handle abuse.
- Insecure object permissions.
- Privilege boundaries.
- Resource exposure.

## **5.9. Windows identity and access control**

### **5.9.1. Security Identifiers (SIDs)**

Windows uses Security Identifiers to represent security principals.

A SID can identify:

- Local users.
- Domain users.
- Groups.
- Computer accounts.
- Built-in security principals.

A username is a human-readable identifier. A SID is the underlying security identity used by Windows access-control mechanisms.

### **5.9.2. Access tokens**

An access token represents the security context of a process or thread.

It may contain:

- User SID.
- Group SIDs.
- Privileges.
- Integrity level.
- Logon information.
- Restricted security information.

Windows access checks use the relevant security context to determine whether an operation is permitted.

### **5.9.3. Security Descriptors and ACLs**

Windows securable objects can have security descriptors.

A security descriptor can include:

- Owner SID.
- Primary group SID.
- Discretionary Access Control List (DACL).
- System Access Control List (SACL).

**DACL:** Defines which principals are allowed or denied access.

**SACL:** Defines auditing rules for selected access events.

An Access Control Entry (ACE) is an entry within an ACL that describes an access rule or audit rule.

### **5.9.4. Windows access-control model**

```
User Logs In
     |
     v
Authentication
     |
     v
Access Token Created
     |
     v
Application Requests Resource
     |
     v
Security Reference Monitor
     |
     v
Object Security Descriptor
     |
     v
DACL / Access Check
     |
   +---+---+
   |       |
   v       v
 Allow    Deny
```

### **5.9.5. Windows integrity levels**

Windows Mandatory Integrity Control assigns integrity levels to processes and objects.

Common levels include:

- Low.
- Medium.
- High.
- System.

Integrity levels help restrict certain forms of access across privilege boundaries.

For example, a low-integrity process should not be able to freely modify higher-integrity resources.

### **5.9.6. Windows privileges**

Privileges are specific rights assigned to accounts or available through access tokens.

Examples include:

- `SeDebugPrivilege`
- `SeBackupPrivilege`
- `SeRestorePrivilege`
- `SeImpersonatePrivilege`
- `SeLoadDriverPrivilege`
- `SeTakeOwnershipPrivilege`

Some privileges can have significant security implications if assigned unnecessarily.

A security assessment should evaluate:

- Which accounts possess sensitive privileges.
- Whether those privileges are required.
- Whether they are enabled.
- Whether their use is audited.
- Whether privileged accounts are protected.

### **5.9.7. Windows security inspection**

Useful PowerShell commands:

```
whoami
whoami /all
whoami /priv
whoami /groups
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember Administrators
```

These help establish the current identity, group membership, and privileges.

## **5.10. Windows authentication architecture**

Windows authentication is built around several interconnected security components.

### **5.10.1. Local authentication**

Local authentication uses accounts and security databases maintained on an individual Windows machine.

The Security Accounts Manager (SAM) maintains local account information.

Local account security should include:

- Unique user accounts.
- Strong authentication policies.
- Restricted administrator membership.
- Appropriate password and account-lockout policies.
- Protected credential material.
- Auditing of authentication activity.

### **5.10.2. Active Directory authentication**

In an enterprise environment, Active Directory Domain Services provides centralized identity and directory management.

Important concepts include:

- Domain.
- Forest.
- Domain Controller.
- Organizational Unit.
- Users and groups.
- Group Policy.
- Kerberos.
- LDAP.
- DNS.
- Trust relationships.

### **5.10.3. Kerberos**

Kerberos is a network authentication protocol used extensively in Windows domain environments.

Its primary components include:

- Client.
- Key Distribution Center (KDC).
- Authentication Service (AS).
- Ticket Granting Service (TGS).
- Service principal.

Simplified authentication flow:

```
             CLIENT
                |
                | Authentication Request
                v
          DOMAIN CONTROLLER
                |
                v
       Authentication Service
                |
                v
       Ticket Granting Ticket
                |
                v
          Ticket Request
                |
                v
       Ticket Granting Service
                |
                v
          Service Ticket
                |
                v
          TARGET SERVICE
```

Kerberos tickets support authentication without sending the user's password to every service.

Security considerations include:

- Strong account protection.
- Secure domain-controller configuration.
- Time synchronization.
- Service account hygiene.
- Ticket lifetime and policy.
- Monitoring unusual authentication patterns.
- Protecting privileged identities.

### **5.10.4. NTLM**

NTLM is an older Windows authentication protocol that remains relevant in some environments.

Security engineers should identify unnecessary NTLM dependencies and evaluate whether stronger authentication mechanisms can replace them.

Legacy authentication can increase exposure to credential relay, credential theft, and downgrade-related risks.

### **5.10.5. LSASS and credential protection**

The Local Security Authority Subsystem Service (LSASS) is central to Windows authentication and local security policy enforcement.

Because it handles sensitive authentication-related operations, it is a high-value target for attackers.

Defensive measures include:

- Restricting administrative access.
- Enabling supported LSASS protection mechanisms.
- Applying Credential Guard where supported.
- Maintaining endpoint security controls.
- Monitoring suspicious process access.
- Limiting privileged logons to appropriate systems.

Do not disable security protections simply to make offensive testing easier. Use purpose-built test machines and documented configurations.

## **5.11. Windows services, startup mechanisms and registry**

### **5.11.1. Windows services**

Windows services are background processes managed by the Service Control Manager (SCM).

They may run:

- Under LocalSystem.
- Under NetworkService.
- Under LocalService.
- Under dedicated service accounts.
- Under managed service accounts.

Important service security considerations:

- Service account privileges.
- Executable permissions.
- Service configuration permissions.
- Binary path integrity.
- Service dependencies.
- Network exposure.
- Recovery actions.
- Service creation and modification auditing.

Useful commands:

```
Get-Service
Get-CimInstance Win32_Service
sc.exe query
sc.exe qc <ServiceName>
```

For authorized configuration review, inspect the service executable and its parent directory permissions. A service executable that can be modified by an unprivileged user presents a potentially serious security weakness.

### **5.11.2. Windows Registry**

The registry is a hierarchical configuration database used by Windows and many applications.

Major root keys include:

| Root key              | Purpose                                             |
| --------------------- | --------------------------------------------------- |
| `HKEY_LOCAL_MACHINE`  | Machine-wide configuration                          |
| `HKEY_CURRENT_USER`   | Current user configuration                          |
| `HKEY_CLASSES_ROOT`   | File associations and COM-related registration view |
| `HKEY_USERS`          | Loaded user profiles                                |
| `HKEY_CURRENT_CONFIG` | Current hardware profile information                |

The registry can contain:

- System configuration.
- Application settings.
- Service configuration.
- Security policy.
- Device configuration.
- User preferences.
- Startup configuration.

### **5.11.3. Windows startup and persistence surfaces**

Windows provides legitimate startup mechanisms for applications and services.

Examples include:

- Services.
- Scheduled tasks.
- Startup folders.
- Run and RunOnce registry entries.
- Winlogon-related configuration.
- WMI event subscriptions.
- Browser extensions and application add-ins.

These mechanisms are relevant to both administration and security monitoring.

**Defensive assessment should identify unexpected changes, unauthorized startup entries, unusual scheduled tasks, and services created outside approved change procedures.**

Do not assume every startup entry is malicious. Validate ownership, software provenance, file integrity, and expected business function.

## **5.12. Linux and Windows security mechanisms**

Both operating systems provide multiple layers of security. Their mechanisms differ, but many underlying security objectives are shared.

| Security objective       | Linux                                      | Windows                                               |
| ------------------------ | ------------------------------------------ | ----------------------------------------------------- |
| User identity            | UID/GID                                    | SID                                                   |
| Group membership         | Groups                                     | Group SIDs                                            |
| File permissions         | Owner/group/other and ACLs                 | DACLs and SACLs                                       |
| Privilege control        | Root, capabilities, sudo                   | Access tokens and privileges                          |
| Mandatory access control | SELinux, AppArmor                          | Mandatory Integrity Control and related mechanisms    |
| Process isolation        | Credentials, namespaces, seccomp           | Process security, integrity levels, job objects       |
| Service management       | systemd and alternatives                   | Service Control Manager                               |
| Authentication           | PAM, local accounts, Kerberos integrations | SAM, LSASS, Kerberos, NTLM                            |
| System logging           | journald, syslog, auditd                   | Windows Event Log                                     |
| Kernel protection        | Kernel hardening mechanisms                | Kernel and platform security mechanisms               |
| Application isolation    | Namespaces, seccomp, LSM                   | AppContainer, sandboxing and other isolation controls |

### **5.12.1. Linux sudo and Windows elevation**

Linux commonly uses `sudo` to delegate specific administrative operations.

Windows uses mechanisms such as User Account Control (UAC) and elevation to manage administrative execution.

Both require careful configuration.

Security principles:

- Avoid routine administrative execution.
- Separate administrator and standard-user identities.
- Restrict elevation permissions.
- Audit privileged operations.
- Minimize privileged session duration.
- Protect administrative credentials.

### **5.12.2. Linux namespaces and Windows isolation**

Linux namespaces isolate views of system resources, including:

- Process IDs.
- Network interfaces.
- Mount points.
- Hostnames.
- IPC.
- User identities.
- Cgroup visibility.

Windows offers other isolation mechanisms, including:

- AppContainer.
- Job Objects.
- Windows Sandbox.
- Hyper-V isolation.
- Virtualization-based security features.

These technologies are important for container security and sandbox design.

## **5.13. Operating-system persistence and execution mechanisms**

Persistence is the ability of software or an attacker to maintain execution or access across system events such as logouts, reboots, or service restarts.

Persistence mechanisms are not inherently malicious. Operating systems need legitimate startup mechanisms for services, drivers, scheduled jobs, and applications.

### **5.13.1. Linux persistence surfaces**

| Mechanism           | Legitimate purpose                      | Defensive review                            |
| ------------------- | --------------------------------------- | ------------------------------------------- |
| systemd services    | Background services                     | Unexpected service creation or modification |
| cron                | Scheduled jobs                          | Unapproved scheduled commands               |
| user shell profiles | User environment configuration          | Suspicious command additions                |
| SSH authorized keys | Remote authentication                   | Unauthorized key changes                    |
| init scripts        | System initialization                   | Unexpected startup scripts                  |
| kernel modules      | Hardware and kernel functionality       | Unexpected module loading                   |
| package hooks       | Software installation and configuration | Untrusted installation scripts              |

### **5.13.2. Windows persistence surfaces**

| Mechanism         | Legitimate purpose                | Defensive review                    |
| ----------------- | --------------------------------- | ----------------------------------- |
| Windows services  | Background services               | Unexpected service creation         |
| Scheduled tasks   | Automated execution               | Unusual task definitions            |
| Run keys          | User or system startup            | Unauthorized registry modifications |
| Startup folders   | Application startup               | Unexpected executables              |
| WMI subscriptions | Event-driven automation           | Unauthorized subscriptions          |
| Drivers           | Hardware and kernel functionality | Untrusted driver installation       |
| Logon scripts     | User environment setup            | Unexpected script execution         |

### **5.13.3. Detection model**

```
              System Change
                   |
                   v
           Collect Event Data
                   |
                   v
          Identify Change Type
                   |
                   v
          Validate Authorization
                   |
          +--------+--------+
          |                 |
          v                 v
      Authorized        Unexpected
          |                 |
          v                 v
       Record          Investigate
                            |
                            v
                    Determine Impact
                            |
                            v
                    Contain / Remediate
```

A strong detection program combines file integrity monitoring, process telemetry, configuration auditing, and change-management records.

## **5.14. Kernel security and operating-system hardening**

The kernel and its associated drivers operate at high privilege levels. A vulnerability in these components may compromise the security of the entire host.

### **5.14.1. Linux hardening**

Important security mechanisms include:

- Kernel Address Space Layout Randomization (KASLR).
- Kernel page-table isolation where applicable.
- Secure Boot.
- Kernel module signing.
- Restrictive module-loading policy.
- SELinux or AppArmor.
- Seccomp.
- Kernel lockdown.
- Hardened compiler and build settings.
- Timely kernel updates.

### **5.14.2. Windows hardening**

Important mechanisms include:

- Secure Boot.
- Trusted Boot.
- Virtualization-Based Security (VBS).
- Hypervisor-Protected Code Integrity (HVCI), where supported.
- Credential Guard.
- Microsoft Defender protections.
- Windows Firewall.
- Attack Surface Reduction rules.
- Application Control.
- BitLocker.
- Windows security updates.

### **5.14.3. Boot security**

Boot security establishes trust before the operating system begins normal execution.

```
Firmware
   |
   v
Secure Boot Verification
   |
   v
Bootloader
   |
   v
Operating System Loader
   |
   v
Kernel Initialization
   |
   v
Security Services
   |
   v
Normal Operating System
```

Secure Boot helps verify the integrity and trustworthiness of boot components according to the configured trust policy. It does not guarantee that the entire operating system is free from vulnerabilities.

### **5.14.4. Kernel vulnerabilities**

Common kernel-level vulnerability classes include:

- Use-after-free.
- Out-of-bounds access.
- Race conditions.
- Integer overflow.
- Improper reference counting.
- Memory corruption.
- Driver input-validation errors.
- Privilege-check failures.
- Unsafe device interfaces.

Kernel exploit research should be performed in disposable, isolated environments with recoverable snapshots.

## **5.15. Operating-system logs and forensic investigation**

Operating-system telemetry is essential for identifying suspicious activity and reconstructing incidents.

### **5.15.1. Linux evidence sources**

| Evidence source            | Investigative value                                            |
| -------------------------- | -------------------------------------------------------------- |
| Authentication logs        | Login attempts and authentication activity                     |
| systemd journal            | Service and system events                                      |
| auditd logs                | Audited system activities                                      |
| Shell history              | Potential interactive command history                          |
| Process accounting         | Process execution history, if enabled                          |
| Network connection records | Active or historical network evidence, depending on collection |
| File metadata              | Modification and access information                            |
| Package manager logs       | Software installation and update history                       |
| Kernel logs                | Kernel and driver events                                       |

Shell history is incomplete and should never be treated as a definitive record of everything executed.

### **5.15.2. Windows evidence sources**

| Evidence source       | Investigative value                                      |
| --------------------- | -------------------------------------------------------- |
| Security Event Log    | Authentication, account, and security activity           |
| System Event Log      | Services, drivers, and system events                     |
| Application Event Log | Application failures and events                          |
| PowerShell logs       | Script and command activity, if configured               |
| Sysmon logs           | Detailed process and system telemetry                    |
| Windows Defender logs | Security product activity                                |
| Task Scheduler logs   | Scheduled-task activity                                  |
| Registry              | Configuration and persistence evidence                   |
| Prefetch              | Execution-related artifacts on supported configurations  |
| Amcache               | Application compatibility and execution-related evidence |

Evidence availability depends on logging policy, retention, system configuration, and operating-system version.

### **5.15.3. Windows Event IDs**

Examples of commonly useful Windows Security Event IDs include:

| Event ID | General meaning                                 |
| -------- | ----------------------------------------------- |
| 4624     | Successful logon                                |
| 4625     | Failed logon                                    |
| 4634     | Logoff                                          |
| 4648     | Logon using explicit credentials                |
| 4672     | Special privileges assigned to a new logon      |
| 4688     | Process creation, when auditing is enabled      |
| 4697     | Service installation                            |
| 4720     | User account created                            |
| 4722     | User account enabled                            |
| 4728     | Member added to a security-enabled global group |
| 4732     | Member added to a security-enabled local group  |
| 4740     | Account locked out                              |
| 1102     | Security audit log cleared                      |

Event IDs should be interpreted with their event data, system role, audit policy, and surrounding activity. The existence of an event does not establish malicious intent.

### **5.15.4. Sysmon**

Sysmon is a Windows system service and driver that provides detailed event logging.

Useful event categories include:

- Process creation.
- Network connections.
- File creation.
- Registry modification.
- Image loading.
- Process access.
- DNS queries, depending on configuration.

Sysmon can produce valuable telemetry for threat hunting and incident response.

Official reference: [Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon?utm_source=chatgpt.com).

### **5.15.5. Digital-forensics principles**

During incident investigation:

1. Establish authorization and investigation scope.
2. Preserve original evidence.
3. Record collection date and time.
4. Document collection methods.
5. Calculate cryptographic hashes.
6. Maintain chain of custody.
7. Analyze working copies where possible.
8. Correlate evidence across systems.
9. Document uncertainty and limitations.
10. Protect investigation records.

Do not assume timestamps from different systems are directly comparable. Time zones, clock drift, time synchronization, and timestamp semantics matter.

## **5.16. Operating-system security assessment methodology**

A structured operating-system assessment should cover the following domains.

| Domain         | Linux assessment                            | Windows assessment                      |
| -------------- | ------------------------------------------- | --------------------------------------- |
| Identity       | Users, groups, UID/GID                      | Users, groups, SIDs                     |
| Authentication | PAM, SSH, local authentication              | SAM, LSASS, Kerberos, NTLM              |
| Privileges     | sudo, capabilities, root                    | UAC, tokens, privileges                 |
| Permissions    | File modes, ACLs                            | DACLs, SACLs                            |
| Processes      | Process tree, credentials, memory           | Processes, tokens, handles              |
| Services       | systemd and service configuration           | Windows services                        |
| Persistence    | cron, systemd, SSH keys                     | Registry, tasks, services               |
| Network        | Interfaces, routes, sockets                 | Interfaces, firewall, listeners         |
| Kernel         | Modules, LSM, kernel configuration          | Drivers, VBS, kernel protections        |
| Logging        | journald, auditd, syslog                    | Event Log, Sysmon                       |
| Patching       | Kernel and package updates                  | Windows Update and application patching |
| Encryption     | LUKS, filesystem and application encryption | BitLocker and application encryption    |

### **5.16.1. Linux assessment commands**

Run these commands on a system you administer or are authorized to assess:

```
# Operating system and kernel
cat /etc/os-release
uname -a

# Identity and group membership
id
getent passwd
getent group

# Privileged configuration
sudo -l

# Filesystem permissions
find /etc -maxdepth 2 -type f -perm -0002 -ls 2>/dev/null

# Listening network sockets
ss -tulpn

# Process inspection
ps auxf

# Enabled services
systemctl list-unit-files --state=enabled

# Mount information
findmnt

# Kernel modules
lsmod

# Disk usage
df -h
```

These are starting points, not a complete security audit. Some commands require elevated permissions for complete visibility.

### **5.16.2. Windows assessment commands**

Run in an authorized PowerShell environment:

```
# Operating system
Get-ComputerInfo

# Identity and privileges
whoami /all

# Local users
Get-LocalUser

# Local administrators
Get-LocalGroupMember Administrators

# Services
Get-Service

# Network configuration
Get-NetIPConfiguration

# Listening TCP connections
Get-NetTCPConnection -State Listen

# Firewall profiles
Get-NetFirewallProfile

# Installed hotfixes
Get-HotFix

# Startup applications
Get-CimInstance Win32_StartupCommand
```

Some commands require administrative permissions. The output should be treated as assessment evidence and stored according to the organization's data-handling policy.

## **5.17. Common operating-system attack surfaces**

Understanding these attack surfaces helps connect operating-system fundamentals to later penetration testing and defensive chapters.

| Attack surface             | Potential weakness                                        | Defensive control                                 |
| -------------------------- | --------------------------------------------------------- | ------------------------------------------------- |
| Authentication             | Weak credentials or insecure authentication configuration | MFA, secure authentication policies               |
| Privileged accounts        | Excessive permissions                                     | Least privilege, privileged access management     |
| Services                   | Insecure service configuration                            | Service hardening and permission reviews          |
| File permissions           | Writable privileged executables                           | Correct ownership and access controls             |
| Drivers and kernel modules | Vulnerable or untrusted drivers                           | Driver integrity and update management            |
| Memory                     | Memory corruption                                         | Memory-safe engineering and exploit mitigations   |
| Network services           | Unnecessary exposed listeners                             | Host firewall and service reduction               |
| Scheduled execution        | Unauthorized startup configuration                        | Configuration monitoring                          |
| Logging                    | Missing or modifiable logs                                | Centralized protected logging                     |
| Software supply chain      | Vulnerable packages                                       | Dependency and patch management                   |
| Containers                 | Excessive capabilities and host exposure                  | Least privilege, isolation and runtime monitoring |
| Administrative interfaces  | Weak remote administration controls                       | Network restrictions and strong authentication    |

### **5.17.1. Privilege escalation**

Privilege escalation occurs when a user or process gains permissions beyond those intended by the security model.

Two broad categories:

**Vertical privilege escalation**

A lower-privileged identity obtains higher privileges.

Example: An ordinary Linux user gains root-level access.

**Horizontal privilege escalation**

An identity gains access to resources belonging to another identity with similar privilege levels.

Example: One ordinary user gains unauthorized access to another user's protected files or process resources.

Potential root causes include:

- Incorrect permissions.
- Vulnerable services.
- Excessive capabilities or privileges.
- Kernel vulnerabilities.
- Insecure scheduled tasks.
- Weak service configurations.
- Credential exposure.
- Access-control implementation failures.

The goal of a professional assessment is to establish the weakness, demonstrate its security impact within the authorized scope, and identify the underlying control failure.

### **5.17.2. Defense-in-depth for operating systems**

```
+--------------------------------------+
| Application Security                 |
+--------------------------------------+
| Identity and Access Control          |
+--------------------------------------+
| Process and Memory Isolation         |
+--------------------------------------+
| Host Firewall and Network Security  |
+--------------------------------------+
| Endpoint Detection and Monitoring   |
+--------------------------------------+
| Kernel and Boot Security             |
+--------------------------------------+
| Hardware Security Features          |
+--------------------------------------+
```

No single layer is sufficient. A hardened operating system can still be compromised through a vulnerable application or stolen credentials.

## **5.18. Operating-system security tools**

### **5.18.1. Linux tools**

| Tool                 | Purpose                                          |
| -------------------- | ------------------------------------------------ |
| Lynis                | Linux security auditing                          |
| OpenSCAP             | Security compliance and configuration assessment |
| auditd               | Linux auditing                                   |
| osquery              | SQL-based operating-system investigation         |
| AIDE                 | File integrity monitoring                        |
| rkhunter             | Rootkit-related checks                           |
| chkrootkit           | Rootkit-related checks                           |
| Linux Malware Detect | Linux malware scanning                           |
| Falco                | Runtime security monitoring                      |
| SELinux tools        | Mandatory access-control administration          |
| AppArmor tools       | Application security profiles                    |

### **5.18.2. Windows tools**

| Tool                                  | Purpose                                    |
| ------------------------------------- | ------------------------------------------ |
| Sysinternals Suite                    | System inspection and troubleshooting      |
| Sysmon                                | Detailed endpoint event collection         |
| Autoruns                              | Startup and autostart inspection           |
| Process Explorer                      | Process investigation                      |
| Process Monitor                       | File, registry, and process activity       |
| TCPView                               | Network connection inspection              |
| Windows Defender                      | Endpoint security                          |
| Microsoft Security Compliance Toolkit | Security baseline assessment               |
| Windows Event Viewer                  | Event log inspection                       |
| PowerShell                            | Administration and automation              |
| Windows Sandbox                       | Disposable application testing environment |

### **5.18.3. Cross-platform tools**

| Tool         | Purpose                                   |
| ------------ | ----------------------------------------- |
| osquery      | Endpoint inventory and investigation      |
| Velociraptor | Endpoint visibility and digital forensics |
| Wazuh        | Security monitoring                       |
| Wireshark    | Network traffic analysis                  |
| YARA         | Pattern-based file identification         |
| Volatility 3 | Memory forensics                          |
| Ghidra       | Reverse engineering                       |

Useful official resources:

- [Lynis](https://cisofy.com/lynis/?utm_source=chatgpt.com)
- [OpenSCAP](https://www.open-scap.org/?utm_source=chatgpt.com)
- [osquery](https://osquery.io/?utm_source=chatgpt.com)
- [Velociraptor](https://github.com/Velocidex/velociraptor?utm_source=chatgpt.com)
- [Sysinternals](https://learn.microsoft.com/en-us/sysinternals/?utm_source=chatgpt.com)
- [Windows Security documentation](https://learn.microsoft.com/en-us/windows/security/?utm_source=chatgpt.com)

## **5.19. Connecting operating-system internals to cybersecurity disciplines**

Operating-system knowledge is foundational across the rest of this volume.

| Security discipline           | Required OS knowledge                                          |
| ----------------------------- | -------------------------------------------------------------- |
| Penetration testing           | Processes, permissions, services, authentication               |
| Privilege escalation research | Tokens, capabilities, ACLs, kernel boundaries                  |
| Malware analysis              | Processes, memory, filesystems, registry, system calls         |
| Reverse engineering           | Executables, memory layout, calling conventions                |
| Digital forensics             | Logs, filesystem metadata, memory, process artifacts           |
| Threat hunting                | Process trees, command lines, services, persistence            |
| EDR engineering               | Endpoint events, process behavior, memory and file activity    |
| Exploit research              | Memory management, system calls, kernel architecture           |
| Cloud security                | Host isolation, namespaces, containers, identities             |
| Embedded security             | Linux internals, kernel, drivers, boot chain                   |
| Agentic security              | Sandboxing, execution controls, permissions, process isolation |

### **5.19.1. Relevance to embedded payment terminals**

For embedded and payment-terminal environments, operating-system internals become especially important.

Consider an Android-based POS terminal:

```
             Payment Application
                     |
                     v
              Android Framework
                     |
                     v
                Linux Kernel
                     |
          +----------+----------+
          |                     |
          v                     v
      Device Drivers       Hardware Security
          |                     |
          v                     v
      Peripherals          Secure Storage
                            / Secure Element
```

Assessment areas include:

- Android application permissions.
- Linux kernel configuration.
- Secure boot.
- Verified boot.
- SELinux enforcement.
- Debug interface restrictions.
- ADB exposure.
- Application signing.
- Firmware update integrity.
- Device identity.
- Cryptographic key storage.
- Hardware-backed security.
- Remote management controls.

For RTOS-based payment terminals, also examine:

- Task and interrupt isolation.
- Memory protection units.
- Firmware integrity.
- Secure boot.
- Cryptographic library implementation.
- Hardware security modules and secure elements.
- Debug-port protection.
- Real-time scheduling and resource exhaustion.

The security model of an Android terminal is not identical to that of an RTOS-based terminal. Each requires platform-specific assessment.

## **5.20. Practical Lab 05 — Linux and Windows security assessment**



Practical laboratory

Intermediate



**Objective:** Build an operating-system security assessment report by examining a Linux machine and a Windows test machine.

Only assess systems that you own or are explicitly authorized to test.

### **Phase 1 — Linux assessment**

Use your Linux laboratory VM.

**Task 1: System inventory**

Collect:

- Distribution.
- Kernel version.
- Architecture.
- Installed packages.
- Running services.
- Network interfaces.
- Listening ports.

**Task 2: Identity and permissions**

Inspect:

- Local accounts.
- Group memberships.
- Sudo configuration.
- SUID/SGID executables.
- File permissions.
- Linux capabilities.

**Task 3: Service assessment**

Identify:

- Enabled services.
- Unnecessary services.
- Services running as root.
- Writable service configurations.
- Unexpected listening sockets.

**Task 4: Security controls**

Review:

- Host firewall.
- SELinux or AppArmor.
- SSH configuration.
- Kernel hardening.
- Audit configuration.
- Automatic security updates.

**Task 5: Logging**

Examine:

- Authentication events.
- Service events.
- Kernel events.
- Audit records.
- System journal.

### **Phase 2 — Windows assessment**

Use a Windows test VM.

**Task 1: System inventory**

Collect:

- Windows edition.
- Version and build.
- Installed updates.
- Running processes.
- Services.
- Network connections.

**Task 2: Identity assessment**

Inspect:

- Local users.
- Local groups.
- Administrator membership.
- User privileges.
- Account policies.

**Task 3: Service assessment**

Review:

- Service identities.
- Service executable locations.
- Startup types.
- Service permissions.
- Unusual services.

**Task 4: Security controls**

Inspect:

- Windows Firewall.
- Microsoft Defender.
- UAC.
- BitLocker status.
- Secure Boot status.
- Credential Guard or other supported protections.

**Task 5: Event investigation**

Review:

- Successful logons.
- Failed logons.
- Process creation.
- Service installation.
- Account creation.
- Privileged logon events.

### **Phase 3 — Comparative analysis**

Prepare a comparison of Linux and Windows covering:

1. Identity and authentication.
2. Privilege management.
3. Filesystem permissions.
4. Process isolation.
5. Service management.
6. Persistence surfaces.
7. Security logging.
8. Kernel protection.
9. Network security.
10. Security hardening.

### **Phase 4 — Defensive validation**

Generate benign test events, such as:

- A failed login to a test account.
- Starting and stopping a test service.
- Creating a test file.
- Creating a test scheduled task.
- Changing a controlled test configuration.

Verify that the appropriate monitoring tools record the activity.

Do not simulate malicious persistence or destructive actions on your normal workstation.

### **Phase 5 — Assessment report**

Use this template:

```
# Operating System Security Assessment

## 1. Assessment Information
Assessment ID:
Date:
Assessor:
Environment:
Authorization:

## 2. System Inventory
Hostname:
Operating System:
Version:
Kernel / Build:
IP Address:
Purpose:

## 3. Identity and Access Control
Findings:

## 4. Process and Service Security
Findings:

## 5. Filesystem and Registry Security
Findings:

## 6. Network Security
Findings:

## 7. Kernel and Platform Security
Findings:

## 8. Logging and Monitoring
Findings:

## 9. Vulnerability and Patch Management
Findings:

## 10. Risk Summary

## 11. Remediation Recommendations

## 12. Retest Results
```

### **Completion checklist**

- Linux system inventory completed.
- Linux users and groups assessed.
- Linux services and permissions assessed.
- Linux security controls reviewed.
- Linux logs examined.
- Windows system inventory completed.
- Windows users and privileges assessed.
- Windows services assessed.
- Windows security controls reviewed.
- Windows logs examined.
- Comparative analysis completed.
- Evidence collected and documented.
- Assessment report prepared.

## **5.21. Knowledge assessment**

### **Conceptual questions**

1. Explain the major responsibilities of an operating-system kernel.
2. Differentiate monolithic, microkernel, and hybrid architectures.
3. Explain user mode and kernel mode.
4. What is a system call?
5. Differentiate a process and a thread.
6. Explain virtual memory and address-space isolation.
7. What are ASLR, DEP/NX, and stack canaries?
8. Explain Linux UID and GID.
9. Differentiate Linux SUID, SGID, and sticky-bit permissions.
10. What are Linux capabilities?
11. Explain Linux namespaces and their role in container isolation.
12. What is the purpose of SELinux and AppArmor?
13. Explain the role of systemd.
14. Differentiate Windows SIDs and access tokens.
15. Explain DACLs and SACLs.
16. What is the role of the Windows Security Reference Monitor?
17. Differentiate Kerberos and NTLM.
18. Explain the security importance of LSASS.
19. Why are Windows services potential attack surfaces?
20. Explain Windows registry security considerations.
21. What are common operating-system persistence mechanisms?
22. Differentiate horizontal and vertical privilege escalation.
23. What is the purpose of Sysmon?
24. Which Linux and Windows log sources are useful during incident response?
25. Explain how operating-system internals support EDR and threat hunting.

### **Practical assignments**

1. Produce a Linux operating-system inventory.
2. Analyze Linux users, groups, and sudo permissions.
3. Inspect Linux SUID/SGID executables and explain their security implications.
4. Review Linux services and listening sockets.
5. Examine Linux authentication logs.
6. Compare SELinux and AppArmor.
7. Produce a Windows system inventory.
8. Inspect Windows access tokens and privileges.
9. Review Windows services and service permissions.
10. Examine Windows Security Event Logs.
11. Configure Sysmon on a test Windows machine.
12. Compare Linux and Windows privilege models.
13. Create a threat-hunting hypothesis based on suspicious process ancestry.
14. Design a hardened baseline for an application server.
15. Prepare an operating-system security assessment report.

## **5.22. Primary references and documentation**

### **Operating-system internals**

- [Linux Kernel Documentation](https://docs.kernel.org/?utm_source=chatgpt.com)
- [Linux Manual Pages](https://man7.org/linux/man-pages/?utm_source=chatgpt.com)
- [Linux Kernel Documentation — latest](https://www.kernel.org/doc/html/latest/?utm_source=chatgpt.com)
- [Windows Kernel Documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/?utm_source=chatgpt.com)
- [Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/?utm_source=chatgpt.com)

### **Linux security**

- [Ubuntu Security Documentation](https://documentation.ubuntu.com/security/?utm_source=chatgpt.com)
- [SELinux](https://www.redhat.com/en/topics/linux/what-is-selinux?utm_source=chatgpt.com)
- [AppArmor](https://apparmor.net/?utm_source=chatgpt.com)
- [systemd Manual Pages](https://www.freedesktop.org/software/systemd/man/latest/?utm_source=chatgpt.com)
- [OpenSCAP](https://www.open-scap.org/?utm_source=chatgpt.com)

### **Windows security**

- [Windows Security](https://learn.microsoft.com/en-us/windows/security/?utm_source=chatgpt.com)
- [Windows Server Security](https://learn.microsoft.com/en-us/windows-server/security/?utm_source=chatgpt.com)
- [Windows Identity Protection](https://learn.microsoft.com/en-us/windows/security/identity-protection/?utm_source=chatgpt.com)
- [Windows Application Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/?utm_source=chatgpt.com)
- [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon?utm_source=chatgpt.com)

### **Memory safety and reverse engineering**

- [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html?utm_source=chatgpt.com)
- [UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html?utm_source=chatgpt.com)
- [Valgrind](https://valgrind.org/docs/manual/manual.html?utm_source=chatgpt.com)
- [Ghidra](https://ghidra-sre.org/?utm_source=chatgpt.com)
- [AFL++](https://aflplus.plus/?utm_source=chatgpt.com)

## **5.23. Chapter summary**

Operating-system internals provide the technical foundation for understanding how systems execute code, enforce permissions, manage memory, authenticate identities, and isolate processes.

The essential concepts are:

- Kernel architecture and privilege boundaries.
- Processes, threads, and virtual memory.
- Linux users, groups, permissions, capabilities, and namespaces.
- Windows SIDs, access tokens, ACLs, services, and authentication.
- Kernel and boot security.
- Persistence and execution mechanisms.
- Operating-system logging and digital-forensics artifacts.
- Hardening, monitoring, and vulnerability assessment.

A security engineer should be able to explain not only how to run security tools, but also what the operating system is doing underneath them.

## **Volume VI — Learning progress**

**Part II — Technical Foundations for Offensive and Defensive Operations**

1 of 4 chapters

25% complete

Chapter 05 — Linux, Windows and Operating System Internals

Chapter 06 — Networking and Infrastructure Security

Chapter 07 — Cryptography, Identity and Trust Infrastructure

Chapter 08 — Programming and Security Automation

**Next: Chapter 06 — Networking and Infrastructure Security**

The next chapter will cover TCP/IP, OSI, Ethernet, ARP, IPv4/IPv6, subnetting, routing, switching, DNS, DHCP, NAT, VLANs, firewalls, VPNs, TLS, proxies, network protocols, packet analysis, network attacks, segmentation, IDS/IPS, and infrastructure security engineering.