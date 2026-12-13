# 16.1 Linux and Networking for Developers

# Part 1: Linux Fundamentals

## 1. What Is Linux?

Linux is an open-source, Unix-like operating system widely used for servers, cloud infrastructure, containers, databases, and application deployment.

As a Java backend developer, you will frequently work with Linux environments when:
- Deploying Spring Boot applications.
- Managing Docker containers.
- Troubleshooting production issues.
- Checking application logs.
- Monitoring CPU and memory.
- Managing processes and services.
- Configuring servers.
- Working with Kubernetes and AWS EC2.

### Why is Linux important for backend developers?

Most backend applications run on Linux-based servers or container environments.

For example:

```text
              React Frontend
                    |
                    v
                API Gateway
                    |
                    v
             Linux Application Server
                    |
                    v
              Spring Boot App
                    |
           +--------+--------+
           |                 |
           v                 v
        PostgreSQL         Kafka
```

A developer should know how to:
- Navigate the filesystem.
- Manage files and permissions.
- Start and stop processes.
- Inspect logs.
- Check ports and network connections.
- Manage environment variables.
- Troubleshoot disk and memory problems.

---

## 2. Linux Architecture

Linux architecture describes how the hardware, kernel, system libraries, and user applications interact.

### Main components

1. Hardware.
2. Kernel.
3. System libraries.
4. Shell and system utilities.
5. User applications.

### Architecture diagram

```text
+--------------------------------------+
|          User Applications           |
|                                      |
| Java | Python | Nginx | PostgreSQL   |
+--------------------------------------+
|       Shell and System Utilities     |
|                                      |
| Bash | ls | grep | ps | systemctl    |
+--------------------------------------+
|            System Libraries          |
|                                      |
|       glibc and other libraries      |
+--------------------------------------+
|               Kernel                 |
|                                      |
| Process Management                   |
| Memory Management                    |
| File System Management               |
| Device Drivers                       |
| Network Stack                        |
+--------------------------------------+
|               Hardware               |
|                                      |
| CPU | RAM | Disk | Network Card      |
+--------------------------------------+
```

### 2.1 Hardware

Physical or virtual resources:
- CPU.
- RAM.
- Storage.
- Network interfaces.
- Input/output devices.

### 2.2 Kernel

The kernel is the core component of Linux.

It manages communication between applications and hardware.

Responsibilities:

| Responsibility | Explanation |
|---|---|
| Process management | Creates, schedules, and terminates processes |
| Memory management | Allocates and manages memory |
| File systems | Manages files and storage access |
| Device drivers | Communicates with hardware |
| Networking | Manages network protocols and sockets |
| Security | Enforces permissions and isolation |

Example:

When a Java application reads a file, it requests the operating system to access the file. The kernel handles the underlying filesystem operations.

### 2.3 Shell

A shell is a command-line interface used to interact with the operating system.

Popular shells:
- Bash.
- Zsh.
- Fish.
- Dash.

Example:

```bash
ls -l
```

The shell interprets the command and starts the appropriate program.

### 2.4 System libraries

System libraries provide reusable functions that applications use to interact with operating system services.

For example, applications can use standard library functions that ultimately invoke kernel system calls.

### Kernel vs Shell

| Kernel | Shell |
|---|---|
| Core of the operating system | User interface to the OS |
| Manages hardware and resources | Accepts and executes commands |
| Runs in kernel space | Usually runs in user space |
| Handles system calls | Invokes programs and utilities |
| Example: Linux kernel | Example: Bash |

**Interview answer:**

The Linux kernel manages hardware, processes, memory, filesystems, and networking. The shell provides an interface through which users execute commands and interact with the operating system.

---

## 3. File System Hierarchy

Linux organizes files and directories in a hierarchical structure.

Unlike Windows, which commonly uses drive letters such as `C:` and `D:`, Linux uses a single directory tree starting at `/`, called the root directory.

### Important Linux directories

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/bin` | Essential user commands on systems using this layout |
| `/sbin` | Essential system administration commands on systems using this layout |
| `/boot` | Bootloader and kernel-related files |
| `/dev` | Device files |
| `/etc` | System and application configuration |
| `/home` | Regular users' home directories |
| `/root` | Root user's home directory |
| `/var` | Variable data such as logs and queues |
| `/var/log` | System and application logs |
| `/tmp` | Temporary files |
| `/usr` | User applications, libraries, and shared resources |
| `/opt` | Optional third-party software |
| `/proc` | Virtual filesystem exposing process and kernel information |
| `/sys` | Virtual filesystem exposing device and kernel information |
| `/mnt` | Temporary mount point convention |
| `/media` | Common mount point for removable media |
| `/run` | Runtime state data |

Modern Linux distributions may use symbolic links such as `/bin` pointing to `/usr/bin`.

### Example directory structure

```text
/
|
+-- bin
+-- boot
+-- dev
+-- etc
|    |
|    +-- ssh
|    +-- systemd
|
+-- home
|    |
|    +-- developer
|
+-- var
|    |
|    +-- log
|    +-- cache
|
+-- tmp
+-- usr
+-- opt
+-- root
+-- proc
+-- sys
```

### Where do application files usually reside?

Example for a Java Spring Boot application:

```text
/opt/compass/
    |
    +-- app.jar
    |
    +-- config/
    |      |
    |      +-- application-prod.yml
    |
    +-- logs/
```

The exact deployment layout depends on organizational conventions.

### Important commands

```bash
pwd
```

Displays the current working directory.

```bash
ls
```

Lists directory contents.

```bash
ls -la
```

Lists all entries, including hidden files, with details.

```bash
cd /var/log
```

Changes the current directory.

```bash
cd ..
```

Moves to the parent directory.

```bash
cd ~
```

Moves to the current user's home directory.

```bash
cd -
```

Returns to the previous working directory.

```bash
tree
```

Displays directory structure as a tree, if installed.

---

## 4. File and Directory Operations

Linux provides commands for creating, copying, moving, deleting, and inspecting files and directories.

### 4.1 Listing files

```bash
ls
ls -l
ls -la
ls -lh
```

| Command | Meaning |
|---|---|
| `ls` | List files |
| `ls -l` | Long listing format |
| `ls -a` | Include hidden entries |
| `ls -la` | Long listing including hidden entries |
| `ls -lh` | Human-readable file sizes |

Example output:

```text
-rw-r--r-- 1 developer dev 2.0K Dec 13  app.log
drwxr-xr-x 2 developer dev 4.0K Dec 13  config
```

### 4.2 Creating files

```bash
touch app.log
```

Creates an empty file if it does not exist, or updates its timestamps if it does.

```bash
cat > sample.txt
```

Writes input to a file until the input stream is closed.

```bash
echo "Hello Linux" > sample.txt
```

Writes text to a file, replacing its existing content.

```bash
echo "New line" >> sample.txt
```

Appends text to a file.

### 4.3 Reading files

```bash
cat application.log
```

Displays the entire file.

```bash
less application.log
```

Allows scrolling through a file.

```bash
head application.log
```

Displays the first 10 lines by default.

```bash
head -n 20 application.log
```

Displays the first 20 lines.

```bash
tail application.log
```

Displays the last 10 lines.

```bash
tail -f application.log
```

Continuously displays new lines appended to the file.

This is very useful for production troubleshooting.

Example:

```bash
tail -f /var/log/compass/application.log
```

### 4.4 Creating directories

```bash
mkdir logs
```

Creates a directory.

```bash
mkdir -p app/config/production
```

Creates nested directories, including missing parent directories.

### 4.5 Copying files

```bash
cp app.log backup.log
```

Copies a file.

```bash
cp -r config config-backup
```

Copies a directory recursively.

### 4.6 Moving and renaming files

```bash
mv old.log new.log
```

Renames a file.

```bash
mv app.log /tmp/
```

Moves a file.

### 4.7 Deleting files

```bash
rm app.log
```

Deletes a file.

```bash
rm -r logs
```

Deletes a directory and its contents recursively.

```bash
rmdir empty-directory
```

Deletes an empty directory.

**Warning:** `rm -rf` can permanently delete large amounts of data. Always verify the target path before using it, especially in production.

### 4.8 Searching for files

```bash
find /var/log -name "*.log"
```

Finds files matching a name pattern.

```bash
find /opt -type f -name "app.jar"
```

Finds regular files named `app.jar`.

```bash
find . -type d -name "config"
```

Finds directories named `config`.

### 4.9 Searching inside files

```bash
grep "ERROR" application.log
```

Finds lines containing `ERROR`.

```bash
grep -i "error" application.log
```

Case-insensitive search.

```bash
grep -n "ERROR" application.log
```

Includes line numbers.

```bash
grep -r "database" /opt/compass/
```

Searches recursively through files.

```bash
grep -C 3 "ERROR" application.log
```

Shows three lines before and after each matching line.

### 4.10 File comparison

```bash
diff old.conf new.conf
```

Displays differences between files.

### Important commands summary

| Command | Purpose |
|---|---|
| `pwd` | Current directory |
| `ls` | List files |
| `cd` | Change directory |
| `touch` | Create file/update timestamps |
| `cat` | Display file |
| `less` | Read large file |
| `head` | First lines |
| `tail` | Last lines |
| `mkdir` | Create directory |
| `cp` | Copy |
| `mv` | Move/rename |
| `rm` | Delete |
| `find` | Search filesystem |
| `grep` | Search file content |
| `diff` | Compare files |

---

## 5. File Permissions

Linux uses a permission model to control who can read, write, and execute files.

There are three primary permission categories:

1. User (owner).
2. Group.
3. Others.

There are three basic permissions:

| Permission | Symbol | Meaning for files | Meaning for directories |
|---|---|---|---|
| Read | `r` | Read contents | List directory entries |
| Write | `w` | Modify contents | Create, remove, or rename entries, subject to other restrictions |
| Execute | `x` | Execute the file | Traverse/search the directory |

### Example

```bash
ls -l
```

Output:

```text
-rwxr-xr-- 1 developer dev 1024 app.sh
```

Breakdown:

```text
- rwx r-x r--
|  |   |   |
|  |   |   +---- Others
|  |   +-------- Group
|  +------------ Owner
+--------------- File type
```

Interpretation:

- Owner: read, write, execute.
- Group: read, execute.
- Others: read only.

### Permission representation

| Permission | Numeric value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

Add the values to calculate permission numbers.

Examples:

| Permission | Calculation | Value |
|---|---|---:|
| `rwx` | 4 + 2 + 1 | 7 |
| `rw-` | 4 + 2 | 6 |
| `r-x` | 4 + 1 | 5 |
| `r--` | 4 | 4 |
| `---` | 0 | 0 |

### Common permission values

| Numeric | Symbolic | Meaning |
|---|---|---|
| 777 | `rwxrwxrwx` | Everyone has full permissions |
| 755 | `rwxr-xr-x` | Owner full, others read and execute |
| 750 | `rwxr-x---` | Owner full, group read and execute |
| 700 | `rwx------` | Owner only |
| 644 | `rw-r--r--` | Owner read/write, others read |
| 640 | `rw-r-----` | Owner read/write, group read |
| 600 | `rw-------` | Owner read/write only |

### Example

```bash
-rw-r--r--
```

Numeric representation:

```text
Owner:  rw- = 6
Group:  r-- = 4
Others: r-- = 4

Final permission = 644
```

---

## 6. chmod, chown and chgrp

These commands manage file permissions and ownership.

### 6.1 chmod

`chmod` changes file or directory permissions.

Syntax:

```bash
chmod [permissions] filename
```

#### Numeric permission example

```bash
chmod 755 deploy.sh
```

Sets:
- Owner: read, write, execute.
- Group: read, execute.
- Others: read, execute.

```bash
chmod 644 application.yml
```

Sets:
- Owner: read and write.
- Group: read.
- Others: read.

```bash
chmod 600 secrets.env
```

Restricts access to the owner.

#### Symbolic permission example

```bash
chmod u+x deploy.sh
```

Adds execute permission for the owner.

```bash
chmod g+w application.log
```

Adds write permission for the group.

```bash
chmod o-r application.yml
```

Removes read permission from others.

```bash
chmod a+r report.txt
```

Adds read permission for everyone.

Here:
- `u` = user/owner.
- `g` = group.
- `o` = others.
- `a` = all.
- `+` = add.
- `-` = remove.
- `=` = assign exact permissions.

#### Recursive permission changes

```bash
chmod -R 755 scripts/
```

Applies permissions recursively.

Be careful: applying the same permission to all files and directories may be inappropriate. Files often should not have execute permission.

A safer approach is to distinguish files and directories:

```bash
find scripts/ -type d -exec chmod 755 {} \;
find scripts/ -type f -exec chmod 644 {} \;
```

### 6.2 chown

`chown` changes file ownership.

Syntax:

```bash
chown user filename
```

Example:

```bash
sudo chown developer app.log
```

Changes the owner to `developer`.

Change owner and group:

```bash
sudo chown developer:dev app.log
```

Recursive ownership change:

```bash
sudo chown -R developer:dev /opt/compass/
```

Use recursive ownership changes carefully, especially for system directories.

### 6.3 chgrp

`chgrp` changes the group ownership.

```bash
sudo chgrp dev application.log
```

### Comparison

| Command | Responsibility |
|---|---|
| `chmod` | Change permissions |
| `chown` | Change owner, optionally group |
| `chgrp` | Change group |

### Production example

Suppose a Spring Boot application runs as a Linux user named `compass`.

```bash
sudo chown -R compass:compass /opt/compass/
sudo chmod 750 /opt/compass/
sudo chmod 640 /opt/compass/application.yml
```

The goal is to ensure that the application can access its files without unnecessarily exposing configuration to other users.

**Security principle:** Do not use `chmod 777` as a default fix for permission errors. Correct the owner, group, and minimum required permissions instead.

---

## 7. Users and Groups

Linux is a multi-user operating system.

Multiple users can access the same machine with different permissions.

### Types of users

#### 1. Root user

The root user is the superuser with broad administrative privileges.

Its UID is usually `0`.

#### 2. Regular user

A normal account used for daily operations.

#### 3. System user

An account used to run system services or applications.

For example, a Spring Boot service can run under a dedicated `compass` user instead of root.

### User information files

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Protected password-related account information |
| `/etc/group` | Group information |
| `/etc/gshadow` | Protected group administration information |

### Common commands

List current user:

```bash
whoami
```

Display user and group IDs:

```bash
id
```

Display currently logged-in users:

```bash
who
```

Show login history:

```bash
last
```

### Creating users

```bash
sudo useradd developer
```

Creates a user account.

On some distributions, a separate command or option is needed to create a home directory.

```bash
sudo useradd -m developer
```

Creates the user with a home directory.

Set password:

```bash
sudo passwd developer
```

### Creating groups

```bash
sudo groupadd devteam
```

### Adding a user to a group

```bash
sudo usermod -aG devteam developer
```

Important:
- `-a` means append.
- `-G` specifies supplementary groups.

Without `-a`, existing supplementary group memberships can be replaced.

### Removing a user from a group

```bash
sudo gpasswd -d developer devteam
```

### Deleting a user

```bash
sudo userdel developer
```

Delete the user and, where appropriate, their home directory:

```bash
sudo userdel -r developer
```

Use care before deleting accounts that own running application processes or important files.

### Switching users

```bash
su developer
```

Switches to another user.

```bash
sudo command
```

Runs a command with elevated privileges according to the sudo policy.

Example:

```bash
sudo systemctl restart nginx
```

### Why use groups?

Suppose multiple developers need access to application logs.

Instead of giving everyone root access:

1. Create a group called `app-logs`.
2. Add authorized users to it.
3. Assign log files to that group.
4. Grant group read permission.

```bash
sudo groupadd app-logs

sudo usermod -aG app-logs developer

sudo chgrp app-logs /var/log/compass/application.log

sudo chmod 640 /var/log/compass/application.log
```

**Interview answer:**

Linux users represent individual accounts, while groups allow multiple users to share permissions. We use dedicated service users and least-privilege permissions to run applications securely.

---

## 8. Environment Variables

Environment variables are key-value pairs used to configure applications and processes.

They are commonly used for:
- Database connection settings.
- Application profiles.
- API endpoints.
- Runtime configuration.
- Feature flags.
- Environment-specific settings.

### Example

```bash
export APP_ENV=production
export SERVER_PORT=8080
```

Display an environment variable:

```bash
echo $APP_ENV
```

List environment variables:

```bash
env
```

or:

```bash
printenv
```

Remove a variable:

```bash
unset APP_ENV
```

### Local shell variable vs environment variable

```bash
APP_ENV=production
```

This creates a shell variable.

```bash
export APP_ENV=production
```

This also makes it available to child processes launched from that shell.

### Java Spring Boot example

Spring Boot can read environment variables through configuration placeholders.

`application.yml`:

```yaml
server:
  port: ${SERVER_PORT:8080}

spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

Set variables:

```bash
export SERVER_PORT=8081
export DB_URL=jdbc:postgresql://localhost:5432/compass
export DB_USERNAME=compass_user
export DB_PASSWORD=example-secret
```

Start application:

```bash
java -jar app.jar
```

Spring Boot resolves the environment variables.

### Passing variables to one command

```bash
APP_ENV=production java -jar app.jar
```

This sets the variable for that command and its child processes, without exporting it permanently in the current shell.

### Persistent environment variables

For a user's Bash shell, variables can be configured in:

```text
~/.bashrc
~/.profile
```

For a systemd service, use a service environment configuration or a protected environment file.

### Important security point

Do not hardcode production secrets in:
- Source code.
- Docker images.
- Git repositories.
- Public configuration files.

Prefer:
- AWS Secrets Manager.
- HashiCorp Vault.
- Kubernetes Secrets with appropriate encryption and access controls.
- Secure CI/CD secret injection.

Environment variables are convenient, but they are not automatically a secure secret-management system.

---

## 9. Process Management

A process is a running instance of a program.

For example, when you execute:

```bash
java -jar app.jar
```

Linux creates a process to run the Java application.

### Process information

Every process has:
- PID: Process ID.
- PPID: Parent Process ID.
- User identity.
- Memory information.
- CPU usage.
- Process state.
- Open file descriptors.

### Common commands

#### View running processes

```bash
ps
```

```bash
ps aux
```

Displays processes with detailed information.

```bash
ps -ef
```

Another common process listing format.

#### Search for a process

```bash
ps aux | grep java
```

A more convenient command:

```bash
pgrep -af java
```

#### Interactive process monitoring

```bash
top
```

Provides real-time CPU and memory information.

```bash
htop
```

An interactive process monitor, if installed.

#### Find process ID by name

```bash
pgrep java
```

#### Display process tree

```bash
pstree
```

Shows parent-child process relationships, if installed.

#### Kill a process

```bash
kill 1234
```

Sends the default `SIGTERM` signal to PID 1234.

Forceful termination:

```bash
kill -9 1234
```

Sends `SIGKILL`.

**Important:** Prefer graceful termination first. `SIGKILL` does not allow the process to handle cleanup or shutdown hooks.

### Running an application in the background

```bash
java -jar app.jar &
```

The `&` runs the process in the background of the current shell.

### nohup

```bash
nohup java -jar app.jar > app.log 2>&1 &
```

Runs the process in a way that it can continue after the terminal session ends, subject to the environment and process-management setup.

For production, prefer systemd, containers, or an orchestration platform instead of relying on `nohup`.

### Process monitoring example

```bash
ps -ef | grep app.jar

top

pgrep -af app.jar
```

### Process states

| State | Meaning |
|---|---|
| `R` | Running or runnable |
| `S` | Interruptible sleep |
| `D` | Uninterruptible sleep, often waiting on I/O |
| `T` | Stopped or traced |
| `Z` | Zombie process |
| `I` | Idle kernel thread |

A zombie process has terminated, but its parent has not yet collected its exit status.

### Production scenario

A Spring Boot service is not responding.

First, identify the process:

```bash
pgrep -af java
```

Check CPU and memory:

```bash
top
```

Inspect its logs:

```bash
tail -f /var/log/compass/application.log
```

Check listening ports:

```bash
sudo ss -lntp
```

Do not kill a process until you understand its role and have checked the service's operational procedures.

---

## 10. Threads and Process IDs

A process is an executing program with its own virtual address space and resources.

A thread is an execution path within a process.

Multiple threads in the same process share resources such as:
- Heap memory.
- Open file descriptors.
- Process-level resources.

Each thread has its own:
- Execution state.
- Stack.
- Registers.
- Thread ID.

### Process vs thread

| Process | Thread |
|---|---|
| Independent execution environment | Execution path inside a process |
| Separate virtual address space | Shares process address space |
| Has its own PID | Has a thread ID |
| Process creation is generally heavier | Thread creation is generally lighter |
| Communicates through IPC or shared mechanisms | Can communicate through shared memory |

### Example: Java application

A Spring Boot application may run as one Linux process with multiple threads.

```text
Linux Process
  PID = 1001
      |
      +-- Main Thread
      |
      +-- HTTP Request Thread 1
      |
      +-- HTTP Request Thread 2
      |
      +-- Kafka Consumer Thread
      |
      +-- Scheduler Thread
      |
      +-- JVM GC Threads
```

The actual thread structure depends on the application and JVM configuration.

### Commands to inspect threads

```bash
ps -T -p 1001
```

Displays threads for a process.

```bash
top -H -p 1001
```

Displays individual threads in `top`.

```bash
ps -L -p 1001
```

Lists Linux threads for the process.

### Process ID vs thread ID

- PID identifies the process.
- TID identifies an individual Linux task/thread.
- Linux exposes threads as tasks, and each task has a task ID.
- In a multithreaded process, the thread-group ID is generally the process ID.

### Java thread dump

For Java applications:

```bash
jcmd 1001 Thread.print
```

Or:

```bash
jstack 1001
```

These tools help diagnose:
- Deadlocks.
- Blocked threads.
- Thread pool exhaustion.
- High CPU usage.
- Slow requests.

### Mapping a high-CPU Linux thread to a Java thread dump

A practical investigation:

```bash
top -H -p 1001
```

Identify the thread ID consuming high CPU.

Convert its decimal ID to hexadecimal:

```bash
printf '%x\n' 1025
```

Search the Java thread dump for the matching `nid` value.

Example:

```text
"pool-1-thread-5" nid=0x401 ...
```

This can help identify the Java thread responsible for high CPU.

### Important distinction

Java virtual threads are not necessarily mapped one-to-one to Linux kernel threads. Modern JVMs schedule many virtual threads over a smaller set of platform threads.

---

## 11. Signals

Signals are software notifications delivered to processes to inform them that an event occurred or that they should perform an action.

They are commonly used for process control.

### Common Linux signals

| Signal | Number (common Linux value) | Meaning |
|---|---:|---|
| `SIGHUP` | 1 | Terminal hangup; sometimes used to request reload |
| `SIGINT` | 2 | Interrupt, commonly Ctrl+C |
| `SIGQUIT` | 3 | Quit, commonly produces a core dump if enabled |
| `SIGKILL` | 9 | Forcefully terminate |
| `SIGTERM` | 15 | Request graceful termination |
| `SIGSTOP` | 19 on common x86 Linux systems | Stop process |
| `SIGCONT` | 18 on common x86 Linux systems | Continue stopped process |

Signal numbers can vary across operating-system architectures. Prefer signal names when possible.

### SIGTERM

```bash
kill -15 1234
```

Requests graceful termination.

A process can catch or handle SIGTERM.

Java applications can respond to termination through JVM shutdown hooks.

Example:

```java
public class ShutdownExample {

    public static void main(String[] args) {

        Runtime.getRuntime().addShutdownHook(
            new Thread(() -> {
                System.out.println(
                    "Application shutting down gracefully"
                );
            })
        );

        System.out.println("Application started");
    }
}
```

### SIGKILL

```bash
kill -9 1234
```

Immediately terminates the process.

The process cannot catch or ignore SIGKILL.

Consequences may include:
- Incomplete cleanup.
- Unflushed application buffers.
- Interrupted in-flight operations.
- Temporary files left behind.

### SIGINT

Pressing Ctrl+C in a terminal usually sends SIGINT to the foreground process group.

### SIGSTOP and SIGCONT

Stop a process:

```bash
kill -STOP 1234
```

Continue it:

```bash
kill -CONT 1234
```

### Production shutdown sequence

A well-managed Java application should shut down gracefully.

```text
          SIGTERM Received
                 |
                 v
          Stop New Requests
                 |
                 v
          Complete In-flight Work
                 |
                 v
          Close Connections
                 |
                 v
          Commit/Release Resources
                 |
                 v
          JVM Shutdown
```

This behavior depends on the application's shutdown configuration and available grace period.

### Interview question: SIGTERM vs SIGKILL?

SIGTERM requests graceful process termination and allows the application to clean up resources. SIGKILL immediately terminates the process and cannot be handled. I prefer SIGTERM for application shutdown and use SIGKILL only when necessary.

---

## 12. Services and systemd

A service is a background process that provides a system or application capability.

Examples:
- Nginx.
- PostgreSQL.
- SSH.
- Docker.
- A Spring Boot application.

### What is systemd?

`systemd` is a system and service manager used by many modern Linux distributions.

It is responsible for:
- Starting services during boot.
- Stopping services.
- Restarting services.
- Managing service dependencies.
- Tracking service status.
- Managing system targets.
- Collecting logs through journald.

### Common systemctl commands

Check service status:

```bash
sudo systemctl status nginx
```

Start a service:

```bash
sudo systemctl start nginx
```

Stop a service:

```bash
sudo systemctl stop nginx
```

Restart a service:

```bash
sudo systemctl restart nginx
```

Reload service configuration, if supported:

```bash
sudo systemctl reload nginx
```

Enable automatic startup at boot:

```bash
sudo systemctl enable nginx
```

Disable automatic startup:

```bash
sudo systemctl disable nginx
```

List running services:

```bash
systemctl list-units --type=service --state=running
```

### Creating a Spring Boot systemd service

Create:

```text
/etc/systemd/system/compass.service
```

Example configuration:

```ini
[Unit]
Description=Compass Spring Boot Application
After=network.target

[Service]
User=compass
Group=compass

WorkingDirectory=/opt/compass

ExecStart=/usr/bin/java -jar /opt/compass/app.jar

Restart=on-failure
RestartSec=5

SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

### Enable and start the service

```bash
sudo systemctl daemon-reload

sudo systemctl enable compass

sudo systemctl start compass
```

Check status:

```bash
sudo systemctl status compass
```

Restart:

```bash
sudo systemctl restart compass
```

### View service logs

```bash
journalctl -u compass
```

Follow logs continuously:

```bash
journalctl -u compass -f
```

View recent logs:

```bash
journalctl -u compass -n 100
```

View logs since a specific time:

```bash
journalctl -u compass --since "1 hour ago"
```

### systemd vs nohup

| systemd | nohup |
|---|---|
| Service manager | Command utility |
| Supports automatic restart policies | No built-in service restart policy |
| Manages startup dependencies | Does not manage dependencies |
| Integrates with system logs | Output commonly redirected manually |
| Suitable for managed services | Useful for simple detached processes |

**Interview answer:**

systemd manages Linux services and their lifecycle. For a Java application, I can define a service unit, configure the application user, start command, restart policy, and startup behavior, then manage it using `systemctl`.

---

## 13. Package Management

A package manager installs, updates, removes, and manages software packages.

Different Linux distributions use different package managers.

### Common package managers

| Distribution family | Package manager |
|---|---|
| Ubuntu/Debian | APT |
| RHEL-compatible distributions | DNF or YUM |
| Alpine Linux | APK |
| Arch Linux | Pacman |

### Ubuntu/Debian commands

Update package metadata:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade
```

Install a package:

```bash
sudo apt install nginx
```

Remove a package:

```bash
sudo apt remove nginx
```

Remove a package and its configuration files:

```bash
sudo apt purge nginx
```

Search for a package:

```bash
apt search nginx
```

Display package information:

```bash
apt show nginx
```

### RHEL-compatible commands

Install:

```bash
sudo dnf install nginx
```

Update:

```bash
sudo dnf update
```

Remove:

```bash
sudo dnf remove nginx
```

Older systems may use `yum`.

### Alpine commands

Update package index:

```bash
sudo apk update
```

Install:

```bash
sudo apk add nginx
```

Remove:

```bash
sudo apk del nginx
```

### Package manager vs Docker image

A package manager installs software into the current operating system environment.

Docker images package an application and its dependencies into a reusable image with a filesystem and runtime configuration.

For example, a Dockerfile may install Java using a base image rather than installing Java manually on every application server.

---

## 14. Disk and Filesystem Management

Disk and filesystem management involves checking storage capacity, identifying mounted filesystems, managing disk usage, and troubleshooting storage problems.

This is important because a full disk can cause:
- Application failures.
- Database write failures.
- Log-writing failures.
- Container startup failures.
- Kafka broker issues.
- Temporary file creation failures.

### 14.1 Check disk usage

```bash
df -h
```

Displays filesystem capacity in human-readable format.

Example:

```text
Filesystem      Size  Used  Avail  Use%
/dev/sda1        50G   42G    8G    84%
```

### 14.2 Check directory size

```bash
du -sh /var/log
```

Displays total size of a directory.

```bash
du -sh *
```

Displays sizes of entries in the current directory.

```bash
du -h --max-depth=1 /var
```

Displays the size of immediate subdirectories on systems supporting this option.

### 14.3 Find large files

```bash
find /var/log -type f -size +500M
```

Finds files larger than 500 MB.

Find the largest files in a directory:

```bash
du -ah /var/log | sort -rh | head -20
```

This lists the 20 largest entries by size.

### 14.4 Check mounted filesystems

```bash
mount
```

Displays mounted filesystems.

```bash
findmnt
```

Displays mount information in a structured format.

```bash
lsblk
```

Lists block devices and their partitions.

### 14.5 Check inode usage

```bash
df -i
```

Inodes store filesystem metadata, including ownership, permissions, and references to file data.

A filesystem can run out of inodes even when it still has free disk space.

This can happen when applications create a very large number of small files.

### Disk space vs inode usage

| Disk space | Inode usage |
|---|---|
| Measures storage capacity consumed | Measures filesystem metadata entries consumed |
| Large files can consume substantial space | Many small files can consume many inodes |
| Checked using `df -h` | Checked using `df -i` |

### 14.6 Check filesystem types

```bash
df -T
```

Displays filesystem types.

Common filesystem types:
- ext4.
- XFS.
- Btrfs.
- tmpfs.
- NFS.

### 14.7 Check open files

```bash
lsof
```

Lists open files.

Find open files belonging to a process:

```bash
lsof -p 1234
```

Find processes using a file:

```bash
lsof /var/log/application.log
```

Find processes using a port:

```bash
sudo lsof -i :8080
```

### 14.8 Check disk I/O

```bash
iostat
```

Displays CPU and disk I/O statistics, if the relevant package is installed.

```bash
iostat -xz 1
```

Displays extended disk statistics every second.

Other useful tools:
- `iotop`: per-process I/O monitoring, if installed.
- `vmstat`: system memory, CPU, and I/O statistics.
- `dmesg`: kernel messages, including some storage errors.

### 14.9 Mounting filesystems

A mount connects a filesystem to a directory in the Linux directory tree.

Example:

```bash
sudo mount /dev/sdb1 /mnt/data
```

Unmount:

```bash
sudo umount /mnt/data
```

Do not mount or format a production disk without verifying the device, filesystem, and operational procedure. Incorrect operations can destroy data.

### Production scenario: Disk is full

A Spring Boot application stops writing logs.

Investigation:

```bash
df -h

df -i

du -sh /var/log/*

find /var/log -type f -size +500M
```

Possible causes:
- Application logs growing continuously.
- Missing log rotation.
- Temporary files not cleaned up.
- Core dumps.
- Old deployment artifacts.
- Database or message-broker storage growth.

Possible solutions:
- Configure log rotation.
- Archive old logs.
- Remove approved temporary files.
- Increase disk capacity.
- Fix the application producing excessive logs.
- Add storage monitoring and alerts.

**Important:** Do not blindly delete active log files. The process may still hold the file descriptor open. Use proper log rotation and service-aware cleanup procedures.

---

## 15. Linux Troubleshooting Commands for Java Developers

These commands are especially useful during backend production incidents.

### Application process is not running

```bash
ps -ef | grep java

pgrep -af java
```

### Application port is not listening

```bash
sudo ss -lntp
```

Check a specific port:

```bash
sudo ss -lntp | grep :8080
```

### Application is consuming high CPU

```bash
top

top -H -p <PID>
```

Capture Java thread dump:

```bash
jcmd <PID> Thread.print
```

### Application is consuming high memory

```bash
ps -p <PID> -o pid,%mem,%cpu,rss,vsz,cmd
```

Inspect JVM memory:

```bash
jcmd <PID> GC.heap_info
```

### Application logs show errors

```bash
tail -f application.log

grep -i "error" application.log

grep -n "OutOfMemoryError" application.log
```

### Port is already in use

```bash
sudo lsof -i :8080
```

### Disk is full

```bash
df -h

du -sh /var/log/*

df -i
```

### Service is not starting

```bash
sudo systemctl status compass

journalctl -u compass -n 100
```

### Check network connectivity

```bash
ping example.com

curl -v http://localhost:8080/actuator/health

ss -lntp
```

### Check system memory

```bash
free -h

vmstat 1
```

---

## 16. Practical Production Troubleshooting Scenario

### Scenario: Spring Boot application is down on a Linux server

A monitoring alert reports that the application health endpoint is unavailable.

Follow a systematic investigation.

**Step 1: Check service status**

```bash
sudo systemctl status compass
```

**Step 2: Inspect logs**

```bash
journalctl -u compass -n 100

tail -n 100 /var/log/compass/application.log
```

**Step 3: Check whether the process exists**

```bash
pgrep -af java
```

**Step 4: Check port availability**

```bash
sudo ss -lntp | grep :8080
```

**Step 5: Check system resources**

```bash
free -h

df -h

top
```

**Step 6: Check application health locally**

```bash
curl -v http://localhost:8080/actuator/health
```

**Step 7: Identify the root cause**

Possible reasons:
- JVM out of memory.
- Database connection failure.
- Port conflict.
- Permission problem.
- Disk full.
- Invalid configuration.
- Application startup exception.
- External dependency unavailable.

**Step 8: Recover safely**

Follow the service restart or rollback procedure after identifying the cause.

```bash
sudo systemctl restart compass
```

**Step 9: Verify**

```bash
sudo systemctl status compass

curl -f http://localhost:8080/actuator/health
```

**Step 10: Prevent recurrence**

- Add monitoring and alerts.
- Configure resource limits.
- Improve logging.
- Fix the underlying cause.
- Review restart policies.
- Add health checks and operational documentation.

### Interview-ready explanation

When a Spring Boot application becomes unavailable on Linux, I first check its service status and logs. Then I verify whether the JVM process is running, whether the expected port is listening, and whether CPU, memory, or disk resources are exhausted. I also check the health endpoint and dependencies. After identifying the root cause, I recover the service and add preventive monitoring.

---

## 17. Linux Commands: Quick Revision

| Command | Purpose |
|---|---|
| `pwd` | Current directory |
| `ls -la` | List all files with details |
| `cd` | Change directory |
| `mkdir -p` | Create nested directories |
| `touch` | Create file/update timestamp |
| `cat` | Read file |
| `less` | Scroll through file |
| `head` | First lines |
| `tail -f` | Follow logs |
| `cp -r` | Copy directories |
| `mv` | Move/rename |
| `rm` | Delete |
| `find` | Find files |
| `grep` | Search text |
| `chmod` | Change permissions |
| `chown` | Change owner |
| `chgrp` | Change group |
| `whoami` | Current user |
| `id` | User and group IDs |
| `useradd` | Create user |
| `groupadd` | Create group |
| `usermod` | Modify user |
| `export` | Set environment variable for child processes |
| `env` | Display environment |
| `ps aux` | List processes |
| `top` | Monitor processes |
| `pgrep` | Find process IDs |
| `kill` | Send signal to process |
| `systemctl` | Manage services |
| `journalctl` | Read systemd logs |
| `apt` | Manage Debian/Ubuntu packages |
| `dnf` | Manage RHEL-family packages |
| `df -h` | Disk capacity |
| `df -i` | Inode usage |
| `du -sh` | Directory size |
| `lsblk` | List block devices |
| `findmnt` | Show mounted filesystems |
| `lsof` | List open files |
| `ss` | Inspect sockets |
| `free -h` | Memory information |
| `vmstat` | System performance statistics |

---

## 18. SDE-2 Interview Preparation Checklist

### Linux fundamentals

- [ ] Explain Linux architecture.
- [ ] Explain kernel vs shell.
- [ ] Understand the Linux filesystem hierarchy.
- [ ] Navigate directories using command-line tools.
- [ ] Create, copy, move, and delete files.
- [ ] Read and search application logs.
- [ ] Explain Linux file permissions.
- [ ] Calculate numeric permission values.
- [ ] Explain `chmod`, `chown`, and `chgrp`.
- [ ] Understand users, groups, and sudo.
- [ ] Configure environment variables.
- [ ] Explain process vs thread.
- [ ] Inspect Java process and thread information.
- [ ] Understand SIGTERM vs SIGKILL.
- [ ] Manage services using systemd.
- [ ] Install packages using APT or DNF.
- [ ] Check disk capacity and inode usage.
- [ ] Diagnose disk-full incidents.
- [ ] Troubleshoot a failed Spring Boot service.

### Most important commands to practice

```bash
# Files
ls -la
pwd
find
grep
tail -f

# Permissions
chmod
chown
chgrp

# Users
whoami
id
sudo
usermod

# Processes
ps aux
top
pgrep
kill
jcmd

# Services
systemctl
journalctl

# Disk
df -h
df -i
du -sh
lsblk

# Troubleshooting
ss -lntp
lsof
free -h
vmstat
curl
```

## 19. Final SDE-2 Takeaway

For a backend engineer, Linux knowledge is not about memorizing hundreds of commands. It is about being able to investigate and resolve production problems independently.

You should be comfortable answering these questions:

1. Is my Spring Boot process running?
2. Which Linux user owns the process?
3. Is the application port listening?
4. Is the application consuming excessive CPU or memory?
5. Are there blocked or stuck Java threads?
6. Are application logs showing errors?
7. Is the disk full or are inodes exhausted?
8. Does the application have the correct file permissions?
9. Is the systemd service healthy?
10. Can I restart the application safely?

A strong SDE-2 engineer should be able to move from an application-level symptom to the underlying operating-system cause using logs, process inspection, resource monitoring, and systematic troubleshooting.
# 16.2 Essential Linux Commands, Troubleshooting and Networking

## 1. Essential Linux Commands

Linux commands are essential for inspecting application behavior, troubleshooting production issues, managing processes, investigating logs, and diagnosing network problems.

For a Java/Spring Boot engineer, these commands are particularly useful when applications run on Linux servers, Docker containers, Kubernetes nodes, or cloud VMs.

### 1.1 File and Directory Commands

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Display current directory | `pwd` |
| `ls` | List files and directories | `ls -la` |
| `cd` | Change directory | `cd /var/log` |
| `cp` | Copy files | `cp app.log backup.log` |
| `mv` | Move or rename files | `mv old.log new.log` |
| `rm` | Delete files | `rm app.log` |
| `mkdir` | Create directory | `mkdir logs` |
| `rmdir` | Remove empty directory | `rmdir logs` |
| `touch` | Create an empty file or update timestamp | `touch app.log` |
| `file` | Identify file type | `file app.log` |
| `stat` | Display file metadata | `stat app.log` |

**Useful examples**

```bash
# Show all files, including hidden files
ls -la

# Display human-readable file sizes
ls -lh

# Copy a directory recursively
cp -r source destination

# Rename a file
mv application.log application-old.log

# Delete a directory and its contents
rm -r old-directory

# Force delete (use carefully)
rm -rf old-directory
```

**Important:** `rm -rf` can permanently delete large portions of a filesystem if used incorrectly. Always verify the target path before execution.

### 1.2 Reading Files and Logs

| Command | Purpose | Example |
|---|---|---|
| `cat` | Display complete file | `cat application.yml` |
| `less` | Read large files interactively | `less application.log` |
| `head` | Display beginning of file | `head -20 app.log` |
| `tail` | Display end of file | `tail -20 app.log` |
| `tail -f` | Follow new log entries | `tail -f app.log` |
| `tail -F` | Follow file across log rotation | `tail -F app.log` |
| `wc` | Count lines, words, bytes | `wc -l app.log` |

**Production examples**

```bash
# Read the last 100 lines
tail -n 100 application.log

# Continuously monitor application logs
tail -f application.log

# Monitor logs and search for exceptions
tail -f application.log | grep -i exception

# Find the first 50 lines
head -n 50 application.log

# Count total log lines
wc -l application.log

# Open a large file with navigation
less application.log
```

Inside `less`:

- `/ERROR` – Search forward.
- `?ERROR` – Search backward.
- `n` – Next match.
- `N` – Previous match.
- `G` – Go to the end.
- `g` – Go to the beginning.
- `q` – Quit.

**Interview point:** Prefer `less` or `tail` over `cat` for very large production log files.

### 1.3 Searching and Text Processing

Three important commands are:

- `grep`: Search text using patterns.
- `find`: Search files and directories.
- `awk`: Process structured text and columns.
- `sed`: Transform or replace text.

#### grep

```bash
# Find ERROR entries
grep "ERROR" application.log

# Case-insensitive search
grep -i "exception" application.log

# Show matching line numbers
grep -n "ERROR" application.log

# Search recursively
grep -r "database connection" /var/log/

# Display context around a match
grep -C 3 "OutOfMemoryError" application.log

# Count matching lines
grep -c "ERROR" application.log

# Search multiple patterns
grep -E "ERROR|WARN|FATAL" application.log

# Exclude matching lines
grep -v "DEBUG" application.log
```

#### find

```bash
# Find files by name
find /var/log -name "*.log"

# Find files modified within the last day
find /var/log -mtime -1

# Find files larger than 500 MB
find /var/log -type f -size +500M

# Find files modified in the last 30 minutes
find /var/log -type f -mmin -30

# Find and list Java processes' heap dumps
find /opt -type f -name "*.hprof"
```

#### awk

`awk` is useful for extracting columns and performing simple calculations.

```bash
# Print the first column
awk '{print $1}' access.log

# Print the first and seventh columns
awk '{print $1, $7}' access.log

# Print lines where response time exceeds 2 seconds
awk '$NF > 2 {print}' access.log

# Count records
awk 'END {print NR}' access.log
```

Example: Analyze a whitespace-separated access log containing IP, timestamp, HTTP method, URL, status, and response time.

```bash
awk '$6 >= 500 {print $1, $6}' access.log
```

The exact column positions depend on the log format. For quoted HTTP access logs, use an appropriate parser rather than assuming whitespace-delimited fields.

#### sed

```bash
# Replace a string in output
sed 's/localhost/production-server/g' config.txt

# Replace all occurrences on each line
sed 's/localhost/production-server/g' config.txt

# Delete lines containing DEBUG
sed '/DEBUG/d' application.log

# Print lines 10 to 20
sed -n '10,20p' application.log
```

**Important:** Without `-i`, `sed` writes transformed content to standard output instead of modifying the original file.

### 1.4 Process Management Commands

A process is a running instance of a program.

| Command | Purpose |
|---|---|
| `ps` | Display process information |
| `top` | Real-time process monitoring |
| `htop` | Interactive process monitoring |
| `kill` | Send a signal to a process |
| `killall` | Send a signal to processes by name |
| `pgrep` | Find processes by name or attributes |
| `pidof` | Find process IDs by executable name |
| `nice` | Start a process with a priority adjustment |
| `renice` | Change an existing process's priority |

**Examples**

```bash
# Show all processes
ps aux

# Search for Java processes
ps aux | grep java

# Display process hierarchy
ps -ef --forest

# Find Java process IDs
pgrep -af java

# Monitor CPU and memory usage
top

# Interactive process monitoring
htop

# Send SIGTERM for graceful termination
kill -15 1234

# Send SIGKILL for forced termination
kill -9 1234
```

**Important signals**

| Signal | Number | Meaning |
|---|---:|---|
| SIGTERM | 15 | Request graceful termination |
| SIGKILL | 9 | Forcefully terminate |
| SIGINT | 2 | Interrupt, commonly Ctrl+C |
| SIGHUP | 1 | Hangup; sometimes used to trigger reload |
| SIGSTOP | 19 on common Linux architectures | Pause a process |
| SIGCONT | 18 on common Linux architectures | Resume a stopped process |

Use `kill -15` first. Use `kill -9` only when graceful termination fails and you understand the consequences.

`killall` can affect multiple processes with the same name, so use it cautiously.

### 1.5 Memory and Disk Commands

| Command | Purpose | Example |
|---|---|---|
| `free` | Display memory utilization | `free -h` |
| `df` | Display filesystem disk usage | `df -h` |
| `du` | Display directory/file size | `du -sh /var/log` |
| `lsblk` | Display block devices | `lsblk` |
| `mount` | Display mounted filesystems | `mount` |
| `findmnt` | Display mount information | `findmnt` |

**Memory examples**

```bash
# Human-readable memory information
free -h

# Continuously monitor memory
free -h -s 2

# Show memory information
cat /proc/meminfo
```

Example:

```text
               total   used   free  shared  buff/cache  available
Mem:             16G     8G     1G     500M       7G         7G
Swap:             4G     1G     3G
```

**Important:** Linux uses otherwise-unused memory for filesystem cache. Therefore, the `available` value is generally more useful than the `free` value when assessing memory pressure.

**Disk examples**

```bash
# Check filesystem usage
df -h

# Check inode usage
df -i

# Find directory size
du -sh /var/log

# Find largest directories
du -h --max-depth=1 /var

# Find large files
find /var -type f -size +1G
```

**Disk space versus inode exhaustion**

- Disk space exhaustion: No free storage capacity remains.
- Inode exhaustion: No free file metadata entries remain.

A filesystem can have free disk space but still be unable to create files because it has exhausted its inodes.

### 1.6 File Permissions and Ownership

Linux uses three permission categories:

- User (u): File owner.
- Group (g): Associated group.
- Others (o): Everyone else.

Three basic permissions:

| Permission | Meaning | Numeric value |
|---|---|---:|
| Read (r) | Read file/list directory | 4 |
| Write (w) | Modify file/create entries in directory | 2 |
| Execute (x) | Execute file/traverse directory | 1 |

Example:

```text
-rwxr-xr--
```

Interpretation:

- Owner: Read, write, execute.
- Group: Read, execute.
- Others: Read only.

**chmod**

```bash
# Owner full access, group read/execute, others read
chmod 754 script.sh

# Add execute permission for owner
chmod u+x script.sh

# Remove write permission for others
chmod o-w application.log

# Apply permissions recursively
chmod -R 755 directory/
```

**chown**

```bash
# Change file owner
sudo chown appuser application.log

# Change owner and group
sudo chown appuser:appgroup application.log

# Change recursively
sudo chown -R appuser:appgroup /opt/application
```

**chgrp**

```bash
chgrp appgroup application.log
```

**Interview point:** A Spring Boot application may fail to write logs because its Linux service user does not have write permission on the log directory.

Do not solve permission problems by blindly applying `chmod 777`. Grant only the required permissions.

### 1.7 HTTP and File Download Commands

#### curl

`curl` is commonly used to test REST APIs, HTTP connectivity, headers, authentication, and TLS.

```bash
# Send GET request
curl https://example.com

# Display response headers
curl -I https://example.com

# Display verbose connection details
curl -v https://example.com

# Send POST request
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John"}'

# Pass bearer token
curl http://localhost:8080/api/users \
  -H "Authorization: Bearer YOUR_TOKEN"

# Set request timeout
curl --connect-timeout 5 --max-time 15 https://example.com

# Display only HTTP status code
curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:8080/actuator/health
```

#### wget

Used primarily to download files.

```bash
# Download a file
wget https://example.com/application.zip

# Save with a custom filename
wget -O application.zip https://example.com/download

# Resume download
wget -c https://example.com/large-file.zip
```

### 1.8 Archive and Compression Commands

| Command | Purpose |
|---|---|
| `tar` | Archive multiple files |
| `gzip` | Compress files |
| `gunzip` | Decompress gzip files |
| `zip` | Create ZIP archive |
| `unzip` | Extract ZIP archive |

```bash
# Create tar archive
tar -cvf backup.tar application/

# Create compressed tar archive
tar -czvf backup.tar.gz application/

# Extract tar.gz
tar -xzvf backup.tar.gz

# List archive contents
tar -tzvf backup.tar.gz

# Compress a file
gzip application.log

# Decompress a file
gunzip application.log.gz
```

### 1.9 Service and System Log Commands

#### systemctl

`systemctl` manages services through systemd.

```bash
# Check service status
systemctl status myapp

# Start service
sudo systemctl start myapp

# Stop service
sudo systemctl stop myapp

# Restart service
sudo systemctl restart myapp

# Reload service configuration
sudo systemctl daemon-reload

# Enable service at startup
sudo systemctl enable myapp

# Disable service at startup
sudo systemctl disable myapp

# List running services
systemctl list-units --type=service --state=running
```

**Difference between restart and reload**

- Restart: Stops and starts the service.
- Reload: Requests the service to reload its configuration without a full restart, if supported.

#### journalctl

`journalctl` reads logs collected by systemd-journald.

```bash
# Display all journal entries
journalctl

# Display logs for a service
journalctl -u myapp

# Display recent logs
journalctl -u myapp -n 100

# Follow logs continuously
journalctl -u myapp -f

# Display logs since a particular time
journalctl -u myapp --since "1 hour ago"

# Display logs from the current boot
journalctl -b

# Display errors only
journalctl -p err
```

### 1.10 lsof — List Open Files

Linux treats many resources as file descriptors, including regular files, sockets, pipes, and devices.

`lsof` identifies which process is using a file or port.

```bash
# List open files
lsof

# Find process using port 8080
sudo lsof -i :8080

# Find process using a file
lsof /var/log/application.log

# List open files for a process
lsof -p 1234

# List TCP connections
lsof -iTCP
```

**Production example:** A deployment fails because port 8080 is already occupied. Use `lsof -i :8080` to identify the process.

### 1.11 strace — System Call Debugging

`strace` traces system calls and signals made by a process.

System calls are the interface through which applications interact with the Linux kernel.

```bash
# Trace a command
strace ls

# Trace an existing process
sudo strace -p 1234

# Trace file-related operations
strace -e trace=openat,read,write ls

# Include timestamps
strace -tt -p 1234

# Save output to a file
strace -o trace.log -p 1234
```

**Example:** A Java application fails to load a configuration file. `strace` can help identify file access failures such as:

```text
openat(..., "/opt/app/config.yml", O_RDONLY) = -1 ENOENT
```

This indicates that the requested file does not exist at that path.

**Important:** `strace` can add overhead and expose sensitive information in traces. Use it selectively in production.

---

## 2. Linux Troubleshooting

A production troubleshooting approach should be systematic:

1. Identify the symptom.
2. Determine the affected host, process, service, or container.
3. Check CPU, memory, disk, and network.
4. Inspect application and system logs.
5. Identify the root cause.
6. Apply a controlled fix.
7. Verify recovery and monitor for recurrence.

### 2.1 CPU Utilization Analysis

High CPU utilization can result from:

- Infinite loops.
- Excessive application traffic.
- Expensive database query processing.
- Excessive garbage collection.
- Thread contention or busy waiting.
- Too many concurrent tasks.
- CPU-intensive serialization or computation.

**Commands**

```bash
# Overall CPU and process usage
top

# Interactive CPU monitoring
htop

# CPU information
lscpu

# Process CPU usage
ps -eo pid,ppid,cmd,%cpu,%mem --sort=-%cpu | head

# Per-thread CPU usage
top -H -p 1234
```

**Java application CPU investigation**

Suppose a Spring Boot application is consuming 95% CPU.

Step 1: Identify the process.

```bash
pgrep -af java
```

Step 2: Identify the hottest threads.

```bash
top -H -p 1234
```

Step 3: Convert a thread's decimal PID to hexadecimal.

```bash
printf '%x\n' 1250
```

Step 4: Capture a thread dump.

```bash
jcmd 1234 Thread.print > thread-dump.txt
```

Step 5: Search for the hexadecimal thread ID in the dump.

```bash
grep -i "4e2" thread-dump.txt
```

The matching thread stack can help identify the code executing on the CPU.

**Important:** The `nid` in a Java thread dump represents the native thread ID, commonly displayed in hexadecimal. Verify the process and thread IDs before correlating them.

### 2.2 Memory Utilization

Memory issues may result from:

- Memory leaks.
- Large in-memory collections.
- Excessive object creation.
- Insufficient JVM heap.
- Direct memory exhaustion.
- Native memory consumption.
- Too many processes.
- Container memory limits.

**Commands**

```bash
# Overall memory
free -h

# Detailed memory statistics
cat /proc/meminfo

# Process memory
ps aux --sort=-%mem | head

# Process memory details
pmap -x 1234

# Java heap information
jcmd 1234 GC.heap_info

# JVM command-line flags
jcmd 1234 VM.flags
```

**Java heap versus native memory**

| Heap memory | Native memory |
|---|---|
| Stores Java objects | JVM and native allocations |
| Managed by garbage collector | Not entirely managed by Java GC |
| Configured using `-Xms` and `-Xmx` | Includes thread stacks, metaspace, direct buffers, JVM internals |
| Can fail with Java heap OOM | Can fail with native allocation errors |

Example JVM options:

```bash
java \
  -Xms512m \
  -Xmx2g \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/dumps \
  -jar application.jar
```

**Important:** Increasing `-Xmx` is not always the correct fix. First identify whether the problem is heap usage, native memory, or the container limit.

### 2.3 Disk Usage Troubleshooting

Symptoms:

- Application cannot write logs.
- Database cannot create files.
- Deployment fails.
- Temporary files cannot be created.
- Application returns errors during file uploads.

**Commands**

```bash
# Check disk utilization
df -h

# Check inode utilization
df -i

# Find large directories
du -xh --max-depth=1 /var | sort -h

# Find large files
find /var -type f -size +500M

# Find recently modified files
find /var/log -type f -mmin -60
```

**Production scenario**

A Spring Boot application suddenly fails to write logs.

Investigation:

```bash
df -h
df -i
du -sh /var/log/*
```

Possible root causes:

- Log files are too large.
- Log rotation is not configured.
- Temporary files are accumulating.
- Disk or inode capacity is exhausted.

Solution:

- Configure log rotation.
- Archive or safely remove obsolete logs according to retention policies.
- Clean temporary files.
- Increase storage if necessary.
- Monitor disk usage and configure alerts.

**Important:** Deleting an open log file may not immediately release disk space. The process can continue holding the deleted file through its open file descriptor. Identify such files using:

```bash
sudo lsof +L1
```

### 2.4 Disk I/O Troubleshooting

Disk I/O measures how actively the system reads from and writes to storage.

Symptoms:

- High application latency.
- Slow database queries.
- Slow log writes.
- Increased request processing time.
- High I/O wait.

**Commands**

```bash
# Disk I/O statistics
iostat -xz 1

# Per-process I/O statistics
iotop

# Block device information
lsblk

# Process I/O details
cat /proc/1234/io

# Check disk statistics
vmstat 1
```

Useful metrics:

| Metric | Meaning |
|---|---|
| `r/s` | Read operations per second |
| `w/s` | Write operations per second |
| `rkB/s` | Read throughput |
| `wkB/s` | Write throughput |
| `await` | Average I/O request time |
| `%util` | Device utilization indicator |

**Important:** High `%util` can indicate a busy device, but its interpretation depends on the storage technology and workload. Do not use it alone to conclude that a disk is saturated.

### 2.5 Process Debugging

When an application becomes unresponsive, identify whether the issue is with the process itself or an external dependency.

```bash
# Find application process
pgrep -af java

# Process details
ps -fp 1234

# Process resource utilization
top -p 1234

# Open files and sockets
lsof -p 1234

# Process system calls
strace -p 1234

# Process status
cat /proc/1234/status
```

For Java:

```bash
# Thread dump
jcmd 1234 Thread.print

# Heap information
jcmd 1234 GC.heap_info

# Class histogram
jcmd 1234 GC.class_histogram
```

**Common causes**

- Deadlock.
- Thread pool exhaustion.
- Blocked database calls.
- Slow external APIs.
- High CPU consumption.
- Garbage collection pauses.
- File descriptor exhaustion.

### 2.6 Thread Debugging

A Java process contains multiple threads.

Threads may be:

- RUNNABLE.
- BLOCKED.
- WAITING.
- TIMED_WAITING.
- TERMINATED.

**Commands**

```bash
# Display process threads
ps -T -p 1234

# Show threads with CPU usage
top -H -p 1234

# Capture Java thread dump
jcmd 1234 Thread.print

# Alternative, if available
jstack 1234
```

**What to investigate in a thread dump**

| Observation | Possible problem |
|---|---|
| Many BLOCKED threads | Lock contention |
| Many WAITING threads | Waiting for signals, queues, or resources |
| Many TIMED_WAITING threads | Sleeping or timed waits |
| Many threads in database calls | Database bottleneck |
| Repeated stack traces | Potential stuck or repetitive execution |
| Deadlock detected | Circular lock dependency |

**Example: Thread pool exhaustion**

Suppose all Spring Boot request threads are waiting for a slow third-party API.

Result:

- New HTTP requests wait for available threads.
- Response times increase.
- Requests eventually time out.

Possible solutions:

- Configure connection and request timeouts.
- Limit external API concurrency.
- Use bulkheads.
- Use asynchronous processing where appropriate.
- Monitor thread pool active count and queue size.

### 2.7 File Descriptor Exhaustion

A file descriptor (FD) is a small integer that identifies an open resource associated with a process.

Resources include:

- Files.
- Network sockets.
- Pipes.
- Devices.

Linux imposes file descriptor limits.

**Symptoms**

- `Too many open files`.
- New network connections fail.
- Application cannot open files.
- Database connection creation fails.

**Commands**

```bash
# Open files for a process
lsof -p 1234

# Count open file descriptors
ls /proc/1234/fd | wc -l

# Check process limits
cat /proc/1234/limits

# Check current shell limits
ulimit -n

# Display FD-related kernel information
cat /proc/sys/fs/file-nr
```

**Example error**

```text
java.io.IOException: Too many open files
```

**Possible root causes**

- Connections are not closed.
- File streams are not closed.
- Socket connections remain open.
- Connection pool is misconfigured.
- Excessive concurrent connections.

**Java best practice**

Use try-with-resources:

```java
try (BufferedReader reader =
         new BufferedReader(new FileReader("data.txt"))) {

    String line;

    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
}
```

The resource is closed automatically.

For HTTP clients and database connections, use properly configured connection pools and close resources reliably.

### 2.8 Out-of-Memory Situations

An OutOfMemoryError occurs when the JVM cannot satisfy a memory allocation request.

Common types:

| Error | Meaning |
|---|---|
| `Java heap space` | Heap allocation failed |
| `GC overhead limit exceeded` | GC spends excessive time reclaiming very little memory |
| `Metaspace` | Metaspace allocation failed |
| `Direct buffer memory` | Direct memory allocation failed |
| `unable to create native thread` | Native thread creation failed |

**Useful JVM settings**

```bash
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/dumps
-XX:+ExitOnOutOfMemoryError
```

**Troubleshooting steps**

1. Identify the exact OutOfMemoryError type.
2. Check JVM heap and native memory.
3. Inspect garbage collection logs.
4. Capture a heap dump where possible.
5. Analyze object retention and memory dominators.
6. Check thread count and direct buffer usage.
7. Review container memory limits.
8. Fix the underlying allocation or retention issue.

**Example: Memory leak**

A Spring Boot service stores every processed request in a static collection.

```java
private static final List<Request> requests =
    new ArrayList<>();
```

If entries are never removed, the collection continues growing and may eventually exhaust the heap.

Possible solution:

- Avoid unbounded in-memory collections.
- Implement eviction or bounded queues.
- Store persistent data in a database or cache.
- Use heap dump analysis to identify retained objects.

**Kubernetes consideration**

A container may be terminated with `OOMKilled` even if the JVM has not thrown a Java heap OutOfMemoryError.

This happens because total container memory includes more than Java heap:

```text
Container memory
    |
    +-- Java heap
    +-- Metaspace
    +-- Thread stacks
    +-- Direct buffers
    +-- Native libraries
    +-- Other process memory
```

Therefore, configure JVM memory limits with the container limit in mind.

### 2.9 Log Investigation

Logs are essential for identifying application and infrastructure failures.

**Commands**

```bash
# Follow application logs
tail -f application.log

# Search errors
grep -i "ERROR" application.log

# Search exceptions with line numbers
grep -in "exception" application.log

# Search across multiple files
grep -r "Connection refused" /var/log/

# Display logs from the last hour
journalctl --since "1 hour ago"

# Display logs for an application service
journalctl -u myapp -f
```

**Production log investigation approach**

Suppose users report that a compliance dashboard is not loading.

1. Identify the affected API endpoint.
2. Check HTTP response status and latency.
3. Search logs using the request or correlation ID.
4. Identify downstream database or service failures.
5. Correlate application logs with infrastructure metrics.
6. Find the root cause.
7. Verify the fix.

Example:

```bash
grep "requestId=abc123" application.log
```

**Important:** Use structured logs with fields such as:

- Timestamp.
- Log level.
- Service name.
- Request ID.
- Trace ID.
- User or tenant identifier where appropriate and safe.
- Error code.
- Execution duration.

Avoid logging passwords, access tokens, or sensitive personal information.

### 2.10 Shell Scripting

Shell scripting automates repetitive Linux operations.

A shell script commonly uses:

- Variables.
- Conditions.
- Loops.
- Functions.
- Exit codes.
- Command substitution.
- Pipes and redirection.

**Example: Check whether a Spring Boot application is running**

```bash
#!/bin/bash

APP_NAME="myapp"
LOG_FILE="/var/log/myapp-monitor.log"

if pgrep -f "$APP_NAME" > /dev/null; then
    echo "$(date): Application is running" >> "$LOG_FILE"
else
    echo "$(date): Application is not running" >> "$LOG_FILE"
fi
```

**Example: Check API health**

```bash
#!/bin/bash

URL="http://localhost:8080/actuator/health"

STATUS=$(curl -s -o /dev/null \
    -w "%{http_code}" \
    --connect-timeout 3 \
    --max-time 5 \
    "$URL")

if [ "$STATUS" = "200" ]; then
    echo "Application is healthy"
else
    echo "Application health check failed: $STATUS"
    exit 1
fi
```

**Important:** This is a simple health-check example, not a complete service supervisor. Production restart and recovery behavior should be managed through systemd, Kubernetes, or another proper process supervisor.

**Useful shell concepts**

```bash
# Variable
NAME="application"

# Print variable
echo "$NAME"

# Command substitution
DATE=$(date)

# If condition
if [ -f application.log ]; then
    echo "File exists"
fi

# Loop
for file in *.log; do
    echo "$file"
done

# Pipe
ps aux | grep java

# Redirect output
echo "Hello" > output.txt

# Append output
echo "Another line" >> output.txt

# Redirect errors
command 2> error.log

# Redirect standard output and errors
command > output.log 2>&1

# Exit code
echo $?
```

**Important:** Use quotes around variables such as `"$FILE"` to avoid unexpected word splitting and pathname expansion.

### 2.11 Cron Jobs

Cron schedules commands and scripts to execute automatically.

Edit the current user's crontab:

```bash
crontab -e
```

List scheduled jobs:

```bash
crontab -l
```

Cron syntax:

```text
* * * * * command
| | | | |
| | | | +--- Day of week
| | | +----- Month
| | +------- Day of month
| +--------- Hour
+----------- Minute
```

Examples:

```bash
# Every minute
* * * * * /opt/scripts/health-check.sh

# Every 5 minutes
*/5 * * * * /opt/scripts/health-check.sh

# Every day at 2 AM
0 2 * * * /opt/scripts/cleanup.sh

# Every Sunday at 3 AM
0 3 * * 0 /opt/scripts/backup.sh
```

Redirect output to a log:

```bash
*/5 * * * * /opt/scripts/health-check.sh >> /var/log/health-check.log 2>&1
```

**Cron troubleshooting**

```bash
# Check cron service
systemctl status cron

# On some distributions
systemctl status crond

# Inspect cron logs
journalctl -u cron

# Check scheduled jobs
crontab -l
```

**Common cron issues**

- Incorrect file permissions.
- Missing environment variables.
- Wrong working directory.
- Incorrect command path.
- Script not executable.
- Different PATH from interactive shell.
- Missing output/error redirection.

Use absolute paths in cron scripts.

---

## 3. Networking Commands

Networking commands help developers investigate DNS resolution, IP configuration, routing, connectivity, ports, firewall rules, packet flow, and TLS.

### 3.1 ping

`ping` tests basic IP connectivity using ICMP Echo Request and Echo Reply messages.

```bash
# Test connectivity
ping google.com

# Send 4 packets
ping -c 4 google.com

# Ping an IP address
ping 8.8.8.8
```

Example output:

```text
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=20 ms
```

Important fields:

- `icmp_seq`: Packet sequence number.
- `ttl`: Time to live.
- `time`: Round-trip time.

**Important:** A failed ping does not necessarily mean a server is unavailable. Firewalls may block ICMP while allowing TCP traffic.

### 3.2 traceroute

`traceroute` identifies the network path between the source and destination.

```bash
traceroute google.com
```

Alternative:

```bash
tracepath google.com
```

On Linux, `traceroute` may use UDP by default. Options can select ICMP or TCP probes depending on the implementation.

**Use case:** A server is reachable, but network latency is high. Traceroute can help identify where delays or routing issues appear.

A hop showing `* * *` does not necessarily indicate packet loss affecting application traffic; intermediate routers may simply not respond to probes.

### 3.3 nslookup and dig

Both commands are used to investigate DNS resolution.

#### nslookup

```bash
# Resolve domain name
nslookup google.com

# Query a specific DNS server
nslookup google.com 8.8.8.8

# Query MX record
nslookup -type=MX example.com
```

#### dig

`dig` provides detailed DNS query and response information.

```bash
# Basic DNS lookup
dig google.com

# Query A record
dig google.com A

# Query AAAA record
dig google.com AAAA

# Query MX record
dig google.com MX

# Query NS record
dig google.com NS

# Query a specific DNS server
dig @8.8.8.8 google.com

# Short answer
dig +short google.com

# Trace DNS delegation
dig +trace example.com
```

**DNS record types**

| Record | Purpose |
|---|---|
| A | Maps hostname to IPv4 |
| AAAA | Maps hostname to IPv6 |
| CNAME | Alias for another hostname |
| MX | Mail server |
| NS | Authoritative name server |
| TXT | Text information, often used for verification |
| PTR | Reverse DNS lookup |

### 3.4 netstat and ss

These commands display network connections, listening ports, and socket statistics.

`ss` is generally preferred on modern Linux systems.

#### netstat

```bash
# Display listening ports
netstat -tuln

# Display active connections
netstat -ant

# Show process associated with sockets
sudo netstat -tulnp
```

#### ss

```bash
# Display listening TCP and UDP sockets
ss -tuln

# Display all TCP connections
ss -ant

# Show listening ports with process information
sudo ss -tulnp

# Check port 8080
ss -lntp | grep 8080

# Display established TCP connections
ss -tan state established
```

Options:

- `-t`: TCP.
- `-u`: UDP.
- `-l`: Listening.
- `-n`: Numeric output.
- `-p`: Process information.
- `-a`: All sockets.

### 3.5 ip

`ip` manages and displays Linux network interfaces, addresses, routes, and neighbors.

```bash
# Display IP addresses
ip addr

# Display network interfaces
ip link

# Display routing table
ip route

# Display ARP/neighbour information
ip neigh

# Bring interface up
sudo ip link set eth0 up

# Bring interface down
sudo ip link set eth0 down
```

**Example**

```bash
ip route get 8.8.8.8
```

This displays the route Linux would use to reach the destination.

### 3.6 iptables

`iptables` manages firewall rules on systems using the iptables interface.

It can filter incoming, outgoing, and forwarded packets.

```bash
# Display firewall rules
sudo iptables -L -n -v

# Display rules with line numbers
sudo iptables -L -n --line-numbers

# Check INPUT chain
sudo iptables -L INPUT -n -v

# Add a rule allowing TCP port 8080
sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
```

**Important:** Firewall configuration can be destructive. Never modify production rules without understanding the existing policy and having a recovery plan.

Modern Linux systems may use nftables underneath or instead of legacy iptables. Cloud environments also commonly enforce security through cloud security groups and network ACLs.

### 3.7 tcpdump

`tcpdump` captures and analyzes network packets.

```bash
# Capture packets on an interface
sudo tcpdump -i eth0

# Capture traffic for port 8080
sudo tcpdump -i eth0 port 8080

# Capture TCP traffic
sudo tcpdump -i eth0 tcp

# Capture traffic to/from a host
sudo tcpdump -i eth0 host 192.168.1.10

# Save capture to a file
sudo tcpdump -i eth0 -w capture.pcap

# Read captured packets
tcpdump -r capture.pcap

# Capture DNS traffic
sudo tcpdump -i eth0 port 53
```

**Production use case**

A Spring Boot service cannot communicate with an external API.

Use `tcpdump` to investigate:

- Whether packets are leaving the host.
- Whether responses are returning.
- Whether TCP connection establishment succeeds.
- Whether retransmissions occur.
- Whether traffic is reaching the expected destination.

**Important:** Packet captures can contain sensitive data and may be expensive on busy interfaces. Limit capture duration, filters, and access to capture files. HTTPS payloads are encrypted, although packet metadata remains visible.

### 3.8 curl for Network Troubleshooting

`curl` is useful for testing application-layer connectivity.

```bash
# Test HTTP endpoint
curl -v http://localhost:8080/actuator/health

# Test HTTPS endpoint
curl -v https://example.com

# Test a specific port
curl telnet://localhost:8080

# Set connection timeout
curl --connect-timeout 5 https://example.com

# Set total request timeout
curl --max-time 10 https://example.com

# Resolve hostname to a particular IP
curl --resolve example.com:443:192.0.2.10 \
  https://example.com
```

Use `curl -v` to inspect:

- DNS resolution.
- TCP connection establishment.
- TLS handshake.
- HTTP request and response headers.

### 3.9 openssl

`openssl` is useful for investigating TLS, certificates, and cryptographic operations.

```bash
# Check TLS connection
openssl s_client -connect example.com:443

# Specify hostname for SNI
openssl s_client \
  -connect example.com:443 \
  -servername example.com

# Display certificate details
openssl s_client \
  -connect example.com:443 \
  -servername example.com </dev/null

# Inspect a certificate file
openssl x509 -in certificate.crt -text -noout

# Check certificate expiry
openssl x509 -in certificate.crt -noout -dates

# Display certificate subject
openssl x509 -in certificate.crt -noout -subject

# Display certificate issuer
openssl x509 -in certificate.crt -noout -issuer
```

**Use case:** An application fails with an SSL handshake exception. `openssl s_client` can help inspect certificate presentation, TLS negotiation, and chain validation.

### 3.10 nc / netcat

`nc` is a general-purpose network utility for testing TCP/UDP connectivity and exchanging data.

```bash
# Test TCP port connectivity
nc -vz example.com 443

# Test local port
nc -vz localhost 8080

# Listen on a TCP port
nc -l 8081

# Connect to a host and port
nc example.com 443

# UDP connectivity test
nc -vzu example.com 53
```

**Use case:** Determine whether a destination port is reachable before investigating the application protocol.

A successful TCP connection does not prove that the HTTP application or its authentication works.

---

## 4. Networking Troubleshooting

Networking problems are common in distributed systems because a service depends on multiple network layers and external components.

A typical request path:

```text
Client
   |
   v
DNS Resolution
   |
   v
Routing
   |
   v
Firewall / Security Group
   |
   v
TCP Connection
   |
   v
TLS Handshake
   |
   v
HTTP Request
   |
   v
Load Balancer / API Gateway
   |
   v
Spring Boot Application
   |
   v
Database / External Service
```

Investigate the layers in order rather than randomly restarting services.

### 4.1 DNS Failures

**Symptoms**

- Hostname cannot be resolved.
- `UnknownHostException`.
- Service hostname resolves to an incorrect IP.
- Requests fail before TCP connection establishment.

Java example:

```text
java.net.UnknownHostException:
service.example.com
```

**Troubleshooting**

```bash
# Resolve hostname
nslookup service.example.com

# Detailed DNS lookup
dig service.example.com

# Check DNS configuration
cat /etc/resolv.conf

# Test a particular DNS server
dig @8.8.8.8 service.example.com
```

**Possible root causes**

- Incorrect hostname.
- DNS server unavailable.
- Incorrect DNS record.
- DNS propagation or caching issues.
- Kubernetes service DNS configuration issue.
- Incorrect search domain.
- Temporary DNS resolution failure.

**Solution**

- Verify hostname.
- Verify DNS records.
- Verify configured DNS servers.
- Check internal DNS availability.
- Check Kubernetes CoreDNS when applicable.
- Avoid permanently caching failed DNS lookups.

**Interview point:** DNS translates a hostname into an IP address. If DNS fails, the application may never reach the TCP connection stage.

### 4.2 Connection Refused

**Meaning:** The destination was reached, but the TCP connection was actively rejected, commonly because no service is listening on the target port or a firewall actively rejected the connection.

Example:

```text
java.net.ConnectException: Connection refused
```

**Troubleshooting**

```bash
# Check if service is listening
ss -lntp | grep 8080

# Identify process using port
sudo lsof -i :8080

# Check service
systemctl status myapp

# Test local connectivity
nc -vz localhost 8080

# Test application endpoint
curl -v http://localhost:8080/actuator/health
```

**Possible causes**

- Application is stopped.
- Wrong port.
- Service bound to an unexpected interface.
- Container port mapping is incorrect.
- Firewall actively rejects the connection.

**Solution**

- Start or repair the service.
- Correct the port configuration.
- Check bind address.
- Verify container and service networking.
- Review firewall rules.

### 4.3 Connection Timeout

**Meaning:** The connection or request did not complete within the configured timeout.

Example:

```text
java.net.SocketTimeoutException: Connect timed out
```

**Troubleshooting**

```bash
# Test port connectivity
nc -vz service.example.com 443

# Inspect route
traceroute service.example.com

# Test HTTP connectivity
curl -v --connect-timeout 5 https://service.example.com

# Inspect TCP connections
ss -ant
```

**Possible causes**

- Firewall silently dropping packets.
- Network routing issue.
- Remote service unavailable.
- Network congestion.
- Incorrect destination IP.
- Load balancer issue.

**Connection timeout versus read timeout**

| Connection timeout | Read timeout |
|---|---|
| Time allowed to establish connection | Time allowed to wait for response data |
| Happens during connection establishment | Happens after connection is established |
| Often caused by routing/firewall/remote availability | Often caused by slow server or downstream dependency |

Java example:

```java
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(5))
    .build();

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://example.com"))
    .timeout(Duration.ofSeconds(10))
    .GET()
    .build();
```

The request timeout is not necessarily identical to a socket read timeout in every HTTP client implementation.

### 4.4 Port Availability

A port identifies a communication endpoint associated with an IP address and transport protocol.

**Troubleshooting**

```bash
# Check listening ports
ss -tuln

# Check port 8080
ss -lntp | grep 8080

# Find process using port
sudo lsof -i :8080

# Test local port
nc -vz localhost 8080

# Test remote port
nc -vz 192.168.1.20 8080
```

**Example:** Spring Boot fails to start.

```text
Web server failed to start.
Port 8080 was already in use.
```

Identify the process:

```bash
sudo lsof -i :8080
```

Then determine whether the existing process is legitimate before stopping it or changing the application's port.

### 4.5 Firewall Issues

A firewall controls network traffic based on configured rules.

Symptoms:

- Connection timeout.
- Connection refused.
- One server can access a service, another cannot.
- Application works locally but not remotely.

**Troubleshooting**

```bash
# Inspect iptables
sudo iptables -L -n -v

# Inspect listening sockets
sudo ss -tulnp

# Check route
ip route

# Inspect firewall service where applicable
sudo systemctl status firewalld
```

For cloud deployments, also check:

- AWS security groups.
- Network ACLs.
- Route tables.
- Kubernetes NetworkPolicies.
- Load balancer listener and target-group configuration.

**Important distinction**

- Security group: Commonly a stateful virtual firewall attached to cloud resources.
- Network ACL: Commonly a stateless subnet-level filter in AWS.
- Host firewall: Runs on the Linux machine itself.

### 4.6 TLS Certificate Issues

TLS protects communication through encryption, authentication, and integrity.

Common failures:

- Certificate expired.
- Hostname mismatch.
- Certificate chain incomplete.
- Untrusted certificate authority.
- Unsupported TLS version or cipher.
- Incorrect truststore.
- Missing client certificate in mTLS.

**Common Java exceptions**

```text
javax.net.ssl.SSLHandshakeException
```

```text
PKIX path building failed
```

**Troubleshooting**

```bash
# Inspect remote TLS certificate
openssl s_client \
  -connect example.com:443 \
  -servername example.com

# Inspect certificate expiry
openssl x509 -in certificate.crt -noout -dates

# Inspect certificate subject and issuer
openssl x509 -in certificate.crt -noout -subject -issuer
```

Java truststore inspection:

```bash
keytool -list -v -keystore truststore.jks
```

**Solution**

- Renew expired certificates.
- Correct hostname/SAN configuration.
- Install the correct CA chain.
- Configure the correct truststore.
- Verify certificate validity dates and system clock.
- Configure mTLS certificates when required.

Never disable certificate validation as a production workaround.

### 4.7 Network Latency

Network latency is the time required for data to travel between two endpoints.

Important measurements:

- RTT: Round-trip time.
- Throughput: Data transferred per unit of time.
- Jitter: Variation in latency.
- Packet loss: Packets that fail to reach their destination.

**Troubleshooting**

```bash
# Measure RTT
ping -c 10 example.com

# Inspect network path
traceroute example.com

# Inspect connections
ss -ti

# Capture packets
sudo tcpdump -i eth0 host 192.168.1.20
```

**Possible causes**

- Long network route.
- Congested network.
- DNS delays.
- TCP retransmissions.
- Slow remote service.
- TLS handshake overhead.
- Load balancer or proxy delays.

**Application-level investigation**

A Spring Boot API may take three seconds to respond.

Break down the latency:

```text
Total API latency =

DNS resolution
+ TCP connection
+ TLS handshake
+ Application processing
+ Database query
+ External API calls
+ Response transfer
```

Use distributed tracing to identify which component contributes the most latency.

### 4.8 Packet Loss

Packet loss occurs when network packets fail to reach their intended destination.

Symptoms:

- Intermittent requests.
- TCP retransmissions.
- Slow transfers.
- Unstable connections.
- Inconsistent API response times.

**Commands**

```bash
# Check packet loss
ping -c 20 example.com

# Inspect network path
traceroute example.com

# Capture packet traffic
sudo tcpdump -i eth0 host example.com
```

**Possible causes**

- Network congestion.
- Faulty network hardware.
- Unstable Wi-Fi.
- Firewall or routing issues.
- Overloaded network devices.

**Important:** Packet loss shown by an intermediate traceroute hop may be due to rate-limiting of diagnostic traffic rather than actual forwarding loss. Look for consistent evidence across subsequent hops and application traffic.

### 4.9 Routing Issues

Routing determines how packets travel from one network to another.

**Commands**

```bash
# Display routing table
ip route

# Display route to destination
ip route get 8.8.8.8

# Display network interfaces
ip addr

# Display neighbor information
ip neigh

# Trace network path
traceroute example.com
```

**Possible causes**

- Incorrect default gateway.
- Missing route.
- Incorrect subnet mask.
- Overlapping network ranges.
- VPN route conflicts.
- Cloud route table misconfiguration.

**Example:** A Spring Boot application running in a private AWS subnet cannot reach an external API.

Investigate:

1. Private subnet route table.
2. NAT Gateway configuration.
3. Network ACL rules.
4. Security group outbound rules.
5. DNS resolution.
6. Remote endpoint availability.

---

## 5. Production Troubleshooting Playbooks

These are practical scenarios that commonly appear in SDE-2 interviews and production support discussions.

### Scenario 1: Spring Boot API is slow

**Symptoms:** API response time increased from 200 ms to 5 seconds.

Investigation:

```bash
top
free -h
df -h
ss -ant
tail -f application.log
```

Then:

- Check CPU and memory.
- Inspect JVM garbage collection.
- Capture thread dumps.
- Check database query latency.
- Inspect downstream API latency.
- Review connection pool utilization.
- Correlate traces and logs.

Potential root causes:

- Slow SQL query.
- Thread pool exhaustion.
- High GC pause.
- Slow external dependency.
- Network latency.

### Scenario 2: Application cannot connect to database

**Symptoms:** Spring Boot reports a database connection timeout.

Investigation:

```bash
# Resolve database hostname
dig database.example.com

# Test database port
nc -vz database.example.com 5432

# Inspect active sockets
ss -ant

# Check application logs
grep -i "connection" application.log
```

Possible root causes:

- DNS resolution failure.
- Database unavailable.
- Firewall/security group blocking traffic.
- Connection pool exhaustion.
- Incorrect credentials.
- Database connection limit reached.

Remember that a successful `nc` test proves TCP reachability, not successful database authentication or query execution.

### Scenario 3: Application is not starting

**Symptoms:** systemd reports service failure.

Investigation:

```bash
systemctl status myapp
journalctl -u myapp -n 100
ss -lntp
df -h
free -h
```

Potential causes:

- Incorrect configuration.
- Port already in use.
- Insufficient memory.
- Missing environment variable.
- Permission issue.
- Database unavailable.
- Invalid JAR or Java version.

### Scenario 4: Too many open files

**Symptoms:** Application throws `Too many open files`.

Investigation:

```bash
cat /proc/1234/limits
ls /proc/1234/fd | wc -l
sudo lsof -p 1234
```

Potential causes:

- Unclosed streams.
- Leaking sockets.
- Connection pool issue.
- Excessive concurrent connections.

Solution:

- Fix resource cleanup.
- Configure connection pools.
- Monitor FD usage.
- Adjust limits only after investigating the cause.

### Scenario 5: Disk is 100% full

**Symptoms:** Application cannot write logs or temporary files.

Investigation:

```bash
df -h
df -i
du -xh --max-depth=1 /var | sort -h
sudo lsof +L1
```

Solution:

- Identify the largest consumers.
- Apply retention and log rotation.
- Remove obsolete files safely.
- Investigate deleted-but-open files.
- Expand storage if necessary.

### Scenario 6: External HTTPS API is failing

**Symptoms:** `SSLHandshakeException` or connection timeout.

Investigation:

```bash
dig api.example.com

nc -vz api.example.com 443

curl -v https://api.example.com

openssl s_client \
  -connect api.example.com:443 \
  -servername api.example.com
```

This sequence helps isolate:

1. DNS.
2. TCP connectivity.
3. TLS negotiation and certificate validation.
4. HTTP/application response.

---

## 6. Essential Linux and Networking Command Cheat Sheet

| Requirement | Command |
|---|---|
| Current directory | `pwd` |
| List files | `ls -la` |
| Change directory | `cd` |
| Copy file | `cp` |
| Move/rename file | `mv` |
| Delete file | `rm` |
| Read file | `cat` |
| Read large file | `less` |
| Monitor logs | `tail -f` |
| Search logs | `grep` |
| Find files | `find` |
| Extract columns | `awk` |
| Replace text | `sed` |
| Process list | `ps aux` |
| Monitor CPU | `top` |
| Thread-level CPU | `top -H -p PID` |
| Terminate process | `kill -15 PID` |
| Memory usage | `free -h` |
| Disk usage | `df -h` |
| Directory size | `du -sh` |
| Change permissions | `chmod` |
| Change ownership | `chown` |
| HTTP request | `curl -v` |
| Download file | `wget` |
| Compress files | `tar -czvf` |
| Extract archive | `tar -xzvf` |
| Service status | `systemctl status` |
| Service logs | `journalctl -u` |
| Find port owner | `lsof -i :8080` |
| Trace system calls | `strace -p PID` |
| Test connectivity | `ping` |
| Trace network path | `traceroute` |
| DNS lookup | `nslookup` |
| Detailed DNS lookup | `dig` |
| Listening ports | `ss -tulnp` |
| Network interfaces | `ip addr` |
| Routing table | `ip route` |
| Firewall rules | `iptables -L -n -v` |
| Capture packets | `tcpdump` |
| TLS inspection | `openssl s_client` |
| Test TCP port | `nc -vz HOST PORT` |

---

## 7. Important Command Comparisons

### 7.1 ps vs top vs htop

| Command | Difference |
|---|---|
| `ps` | Snapshot of processes |
| `top` | Continuously updated process information |
| `htop` | Interactive process monitoring with easier navigation |

### 7.2 df vs du

| Command | Difference |
|---|---|
| `df` | Reports filesystem-level space usage |
| `du` | Reports space used by files and directories |

Example:

```bash
df -h
du -sh /var/log
```

### 7.3 grep vs find

| Command | Difference |
|---|---|
| `grep` | Searches inside file content |
| `find` | Searches for files and directories based on attributes |

### 7.4 curl vs wget

| Command | Difference |
|---|---|
| `curl` | Primarily used for interacting with URLs, APIs, and protocols |
| `wget` | Primarily used for downloading files and recursive website retrieval |

### 7.5 netstat vs ss

| Command | Difference |
|---|---|
| `netstat` | Older network inspection utility |
| `ss` | Modern socket inspection utility, generally preferred on Linux |

### 7.6 kill vs kill -9

| Command | Difference |
|---|---|
| `kill -15 PID` | Requests graceful termination |
| `kill -9 PID` | Forcefully terminates process; cannot be caught or handled |

### 7.7 Connection refused vs connection timeout

| Connection refused | Connection timeout |
|---|---|
| Connection is actively rejected | Connection does not complete within timeout |
| Often no listener or active rejection | Often firewall drop, routing issue, or unavailable endpoint |
| Failure is usually immediate | Failure may take several seconds |

### 7.8 ping vs curl vs nc

| Tool | What it tests |
|---|---|
| `ping` | ICMP reachability |
| `nc` | TCP/UDP connectivity |
| `curl` | Application-layer HTTP/HTTPS communication |

A host can block ICMP but still accept TCP connections. A port can accept TCP connections while the application returns HTTP 500.

---

## 8. Practical Linux Troubleshooting Workflow for Java Developers

When a Spring Boot service is running on a Linux VM, use this sequence.

```text
                  Production Issue
                         |
                         v
                Check Service Status
                   systemctl
                         |
                         v
                 Inspect Application Logs
                 journalctl / tail / grep
                         |
                         v
                 Check CPU and Memory
                    top / free
                         |
                         v
                   Check Disk Usage
                     df / du
                         |
                         v
                Inspect Process and Threads
                  ps / top / jcmd
                         |
                         v
                  Check Open File Handles
                       lsof
                         |
                         v
                 Check Network Connectivity
                 dig / nc / curl / ss
                         |
                         v
                  Inspect TLS if HTTPS
                      openssl
                         |
                         v
                   Identify Root Cause
                         |
                         v
                    Apply Fix
                         |
                         v
                 Verify and Monitor
```

**Example enterprise architecture**

```text
                 React Frontend
                       |
                       v
                 API Gateway
                       |
                       v
               Spring Boot Service
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Kafka         Redis        PostgreSQL
          |
          v
     Background Workers

Linux operational tools:
---------------------------------
systemctl   -> Service management
journalctl  -> Service logs
top         -> CPU/process analysis
free        -> Memory analysis
df / du    -> Disk analysis
ss / lsof  -> Connections and ports
jcmd        -> JVM diagnostics
curl        -> API health
dig         -> DNS
tcpdump     -> Packet investigation
openssl     -> TLS inspection
```

For a telecom NMS/EMS or enterprise GRC platform, these skills are useful when diagnosing service unavailability, slow operational dashboards, Kafka connectivity issues, failed database connections, and integration failures.

---

## 9. SDE-2 Interview Questions and Answers

### Q1. How do you investigate high CPU utilization on a Linux server?

First, I use `top` or `htop` to identify the processes consuming the most CPU. If the Java process is responsible, I use `top -H -p PID` to identify the hot thread. I then capture a thread dump using `jcmd PID Thread.print` and correlate the native thread ID with the dump. This helps identify CPU-intensive code, loops, or contention.

### Q2. How do you investigate high memory utilization?

I start with `free -h` and `ps aux --sort=-%mem`. For Java, I inspect heap information using `jcmd PID GC.heap_info`. If necessary, I capture a heap dump and analyze retained objects, memory leaks, and large collections. I also check native memory and container memory limits.

### Q3. What is the difference between heap and native memory?

Heap memory stores Java objects and is managed by garbage collection. Native memory is used by JVM internals, thread stacks, direct buffers, and native libraries. Therefore, a Java process can consume more memory than its configured maximum heap.

### Q4. What is a file descriptor?

A file descriptor is an integer handle representing an open resource, such as a file, socket, or pipe. Linux processes have file descriptor limits. If an application does not close resources properly, it can encounter `Too many open files`.

### Q5. How do you identify which process is using port 8080?

```bash
sudo lsof -i :8080
```

Or:

```bash
sudo ss -lntp | grep 8080
```

### Q6. How do you troubleshoot a Spring Boot application that is not starting?

I check `systemctl status`, inspect `journalctl` logs, verify Java and application configuration, check port availability, inspect disk and memory, and verify database connectivity. I use the actual startup exception to narrow down the root cause.

### Q7. What is the difference between connection refused and connection timeout?

Connection refused means the connection was actively rejected, commonly because no service is listening. Connection timeout means the connection was not established within the configured time, potentially because of firewall drops, routing problems, or remote service unavailability.

### Q8. How do you troubleshoot DNS issues?

I use `nslookup` or `dig` to resolve the hostname, check DNS server configuration, inspect A/AAAA records, and compare responses from different DNS servers. I also verify whether the application is using the expected hostname.

### Q9. What is the difference between ping and traceroute?

`ping` tests basic reachability and measures round-trip time using ICMP. `traceroute` attempts to identify intermediate network hops between source and destination.

### Q10. How do you check whether a port is open?

```bash
ss -tulnp
```

For a remote TCP endpoint:

```bash
nc -vz hostname 8080
```

### Q11. How do you troubleshoot TLS handshake failures?

I inspect the remote certificate using `openssl s_client`, verify the certificate chain, expiration, hostname, truststore, supported TLS versions, and mTLS configuration. For Java, I also inspect the relevant SSL exception and truststore settings.

### Q12. What is the difference between TCP and UDP?

TCP is connection-oriented and provides reliable, ordered byte-stream delivery. UDP is connectionless and does not guarantee delivery or ordering. TCP is commonly used for HTTP and database connections, while UDP is commonly used for DNS queries and real-time traffic.

### Q13. How do you investigate disk space issues?

I first use `df -h` to identify the full filesystem, then `du -sh` and `find` to identify large directories and files. I also check inode utilization with `df -i` and deleted-but-open files using `lsof +L1`.

### Q14. How do you debug a Java deadlock?

I capture a thread dump:

```bash
jcmd PID Thread.print
```

I inspect thread states and monitor ownership. JVM thread dumps can explicitly report detected Java-level deadlocks. I then identify the circular lock dependency and fix the locking order or synchronization design.

### Q15. What is the difference between a process and a thread?

A process is an independent running program with its own virtual address space and resources. Threads are execution units within a process and share the process memory while maintaining their own stacks and execution state.

### Q16. What is the purpose of strace?

`strace` traces system calls and signals. It is useful for investigating file access failures, permission errors, unexpected system calls, and process-level interactions with the kernel.

### Q17. How would you investigate an application that works locally but not from another machine?

I check the service bind address, listening port, host firewall, cloud security groups, subnet routing, network ACLs, and load balancer configuration. I use `ss`, `nc`, `curl`, `ip route`, and `tcpdump` to isolate the failing layer.

### Q18. How do you troubleshoot an application that is healthy locally but unreachable through the load balancer?

I verify:

1. Local application health.
2. Service listening address and port.
3. Load balancer target registration and health checks.
4. Security group and network ACL rules.
5. Route tables.
6. Health-check path and expected status code.
7. TLS termination and backend protocol configuration.

### Q19. What is the difference between a firewall and a security group?

A host firewall filters traffic on an individual machine. A cloud security group filters traffic at the virtual network resource level. In AWS, security groups are stateful, while network ACLs are stateless.

### Q20. How do you investigate intermittent API failures?

I correlate logs, metrics, and traces using request and trace IDs. I inspect DNS resolution, TCP retransmissions, connection pools, timeout configuration, downstream dependencies, and load balancer behavior. I also compare failure timestamps with CPU, memory, and network metrics.

---

## 10. Quick Revision: What to Remember

1. `top` identifies CPU-intensive processes.
2. `free -h` checks memory utilization.
3. `df -h` checks filesystem capacity.
4. `df -i` checks inode availability.
5. `du -sh` checks directory size.
6. `ps aux` lists processes.
7. `top -H -p PID` identifies busy threads.
8. `jcmd PID Thread.print` captures a Java thread dump.
9. `lsof -i :PORT` identifies processes using a port.
10. `journalctl -u SERVICE` reads systemd service logs.
11. `systemctl status SERVICE` checks service status.
12. `grep` searches log content.
13. `find` searches files and directories.
14. `dig` and `nslookup` investigate DNS.
15. `ss -tulnp` checks listening sockets.
16. `nc -vz HOST PORT` tests TCP connectivity.
17. `curl -v` investigates HTTP/HTTPS requests.
18. `openssl s_client` investigates TLS.
19. `tcpdump` captures network packets.
20. `strace` investigates system calls.

## 11. SDE-2 Practical Preparation Checklist

- [ ] Explain the difference between a process and a thread.
- [ ] Find a process consuming high CPU.
- [ ] Identify the hottest thread in a Java process.
- [ ] Capture and analyze a Java thread dump.
- [ ] Investigate Java heap and native memory.
- [ ] Explain common Java OutOfMemoryError types.
- [ ] Find large files and directories.
- [ ] Troubleshoot disk and inode exhaustion.
- [ ] Identify open file descriptors.
- [ ] Explain how FD leaks happen in Java.
- [ ] Read application logs using `tail`, `grep`, and `journalctl`.
- [ ] Create and troubleshoot a cron job.
- [ ] Write a basic shell health-check script.
- [ ] Check service status using `systemctl`.
- [ ] Inspect listening ports using `ss`.
- [ ] Identify a process occupying a port.
- [ ] Diagnose DNS resolution failures.
- [ ] Explain connection refused versus connection timeout.
- [ ] Test remote connectivity using `nc` and `curl`.
- [ ] Inspect TLS certificates using `openssl`.
- [ ] Explain how firewall rules affect connectivity.
- [ ] Capture network traffic using `tcpdump`.
- [ ] Explain the request path from DNS to HTTP response.
- [ ] Troubleshoot a Spring Boot service running on a Linux VM.
- [ ] Explain how Linux and network troubleshooting differs in Docker and Kubernetes.

**Final interview takeaway:** A strong SDE-2 engineer should not only know Linux commands but also know how to combine them to isolate a production issue. The important skill is moving systematically from symptoms to evidence, from evidence to root cause, and from root cause to a safe and verifiable fix.

# 16.2 Docker and Container Fundamentals

Docker is a containerization platform that packages an application and its dependencies into a portable, isolated environment called a container.

For a Java/Spring Boot developer, Docker makes it possible to package an application once and run it consistently across development, testing, staging, and production environments.

Example:

```text
Developer Machine
       |
       v
  Spring Boot Code
       |
       v
     Dockerfile
       |
       v
   Docker Image
       |
       v
  Docker Container
       |
       v
  Application Running
```

---

# 1. Virtual Machines vs Containers

Both virtual machines and containers provide isolated environments for running applications, but they use different architectures.

## 1.1 Virtual Machines

A virtual machine (VM) is a software-based computer that runs its own operating system on virtualized hardware.

A hypervisor manages the virtual machines and allocates physical resources such as CPU, RAM, and storage.

Architecture:

```text
          Physical Hardware
       CPU | RAM | Storage
                |
                v
             Hypervisor
                |
       +--------+--------+
       |        |        |
       v        v        v
      VM1      VM2      VM3
       |        |        |
       v        v        v
      OS       OS       OS
       |        |        |
       v        v        v
      App      App      App
```

Each VM generally has its own guest operating system and kernel.

Examples of hypervisors:

- VMware ESXi.
- Microsoft Hyper-V.
- KVM.
- VirtualBox.

## 1.2 Containers

A container is an isolated application execution environment that shares the host operating system kernel.

Containers use operating-system-level isolation rather than running a complete guest operating system for every application.

Architecture:

```text
             Physical Hardware
                     |
                     v
               Host OS Kernel
                     |
                     v
               Container Runtime
                     |
          +----------+----------+
          |          |          |
          v          v          v
      Container  Container  Container
          |          |          |
          v          v          v
       App A      App B      App C
       Libs       Libs       Libs
```

Each container has its own isolated view of resources, filesystem, processes, and network configuration.

## 1.3 VM vs Container Comparison

| Feature | Virtual Machine | Container |
|---|---|---|
| Virtualization | Hardware-level | OS-level |
| OS | Separate guest OS | Shares host kernel |
| Startup | Generally slower | Generally faster |
| Resource usage | Higher | Usually lower |
| Isolation | Strong VM boundary | Process/kernel isolation |
| Portability | VM image portability | Container image portability |
| Size | Generally larger | Generally smaller |
| Density | Usually fewer instances per host | Usually more instances per host |

**Example**

Suppose an enterprise application contains:

- User management service.
- Notification service.
- Reporting service.
- Payment service.

Using VMs, each service may run in a separate VM.

Using Docker, each service can run in its own container, sharing the host kernel.

## 1.4 When to Use VMs vs Containers

Use VMs when:

- A separate guest operating system is required.
- Stronger isolation boundaries are required.
- Different operating systems or kernels must run on the same physical host.
- Legacy applications require full OS environments.

Use containers when:

- Applications need consistent deployment environments.
- Microservices must be independently deployed.
- Fast scaling and startup are important.
- Resource efficiency and portability are important.
- CI/CD pipelines need reproducible application packaging.

**Important:** Containers are not automatically as strongly isolated as VMs. Both need appropriate security controls, and containers share the host kernel.

### Interview Question: Can Linux containers run directly on Windows?

Docker Desktop on Windows typically uses a Linux virtual machine or WSL 2 environment to run Linux containers because Linux containers require a Linux kernel.

Windows containers are a separate option and use Windows container technologies.

---

# 2. Container Architecture

Containerization relies on Linux kernel capabilities and a container runtime.

## 2.1 Linux Namespaces

Namespaces isolate what a container can see.

Common namespaces:

| Namespace | Purpose |
|---|---|
| PID | Isolates process IDs |
| NET | Isolates network interfaces and networking |
| MNT | Isolates mount points |
| UTS | Isolates hostname and domain name |
| IPC | Isolates inter-process communication |
| USER | Isolates user and group IDs |
| CGROUP | Isolates cgroup views |

Example:

Two containers may both see a process with PID 1 inside their own PID namespaces, even though they are different processes on the host.

```text
Host Process Table
       |
       +----------------------+
       |                      |
       v                      v
 Container A             Container B
 PID namespace           PID namespace
       |                      |
       v                      v
 Application PID 1       Application PID 1
```

## 2.2 Control Groups (cgroups)

Control groups manage and limit resource consumption by processes.

They are used for:

- CPU limits.
- Memory limits.
- I/O control.
- Process accounting.
- Resource isolation.

Example:

A container can be limited to 1 CPU and 512 MB of memory.

This prevents one container from consuming unlimited resources on the host.

**Namespaces vs cgroups**

| Namespaces | cgroups |
|---|---|
| Control visibility and isolation | Control resource usage |
| Isolate processes, networking, mounts | Limit CPU, memory, and I/O |
| Define what a process can see | Define how much resource it can consume |

## 2.3 Union Filesystem and OverlayFS

Docker images are composed of multiple read-only layers.

A container adds a writable layer on top of the image layers.

OverlayFS is a commonly used Linux storage technology that combines these layers into a unified filesystem view.

```text
        Container Filesystem
                 |
                 v
       Writable Container Layer
                 |
       -----------------------
       Read-only Image Layer 3
       -----------------------
       Read-only Image Layer 2
       -----------------------
       Read-only Image Layer 1
       -----------------------
             Base Image
```

Changes made inside a container's writable layer are generally lost when the container is removed.

Use volumes or bind mounts for data that must persist.

---

# 3. Docker Engine

Docker Engine is the core technology responsible for building and running containers.

It provides the APIs and components required to manage images, containers, networks, and volumes.

## 3.1 Docker Architecture

Docker uses a client-server architecture.

```text
              Docker Client
                   |
                   | Docker API
                   v
              Docker Daemon
                dockerd
                   |
        +----------+----------+
        |          |          |
        v          v          v
      Images    Containers  Networks
        |          |          |
        +----------+----------+
                   |
                   v
              Container Runtime
                   |
                   v
               Host Kernel
```

Main components:

1. Docker Client.
2. Docker Daemon.
3. Docker Engine API.
4. Container runtime.
5. Container images.
6. Containers.
7. Networks and volumes.

Modern Docker installations commonly use containerd and OCI-compatible runtime components such as `runc` to manage container execution.

## 3.2 Docker Client

The Docker client is the command-line interface used to communicate with the Docker daemon.

Examples:

```bash
docker build -t myapp .
docker pull nginx
docker run nginx
docker ps
docker stop myapp
```

When a developer executes:

```bash
docker run nginx
```

The Docker CLI sends a request to the Docker daemon through the Docker Engine API.

## 3.3 Docker Daemon

The Docker daemon is the background service responsible for managing Docker objects.

Its responsibilities include:

- Building images.
- Managing containers.
- Managing networks.
- Managing volumes.
- Pulling and pushing images.
- Communicating with container runtime components.

Check daemon status:

```bash
sudo systemctl status docker
```

Start Docker:

```bash
sudo systemctl start docker
```

Enable Docker at startup:

```bash
sudo systemctl enable docker
```

## 3.4 Docker Engine vs Docker Daemon vs Docker Client

| Component | Responsibility |
|---|---|
| Docker Engine | Overall container management platform |
| Docker Daemon (`dockerd`) | Background service managing Docker objects |
| Docker Client (`docker`) | CLI used to send commands to the daemon |
| containerd | Container lifecycle and runtime management |
| runc | Low-level OCI container runtime |

**Interview question: What happens when you execute `docker run nginx`?**

1. Docker CLI receives the command.
2. CLI sends a request to Docker daemon.
3. Daemon checks whether the image exists locally.
4. If unavailable, Docker pulls the image from a registry.
5. Docker creates a container using the image.
6. Runtime prepares the container environment.
7. Linux namespaces and cgroups provide isolation and resource controls.
8. The container's configured process starts.

---

# 4. Docker Images and Containers

## 4.1 Docker Image

A Docker image is an immutable, versioned template used to create containers.

It contains:

- Application code.
- Runtime dependencies.
- Libraries.
- Filesystem layers.
- Metadata.
- Startup instructions.

Example:

```text
Spring Boot Docker Image
       |
       +-- Linux user-space files
       +-- Java runtime
       +-- Application JAR
       +-- Configuration defaults
       +-- Startup command
```

An image is not itself a running application.

## 4.2 Docker Container

A container is a running or stopped instance created from an image.

Multiple containers can be created from the same image.

```text
              Docker Image
              spring-app:v1
                    |
          +---------+---------+
          |         |         |
          v         v         v
       App-1     App-2     App-3
      Container Container Container
```

Each container has its own writable layer and runtime configuration.

## 4.3 Image vs Container

| Docker Image | Docker Container |
|---|---|
| Template | Runtime instance |
| Immutable by design | Has writable layer |
| Can create multiple containers | Runs an application process |
| Stored in image storage | Has runtime state |
| Created by building or pulling | Created from an image |

## 4.4 Basic Docker Commands

Check Docker version:

```bash
docker --version
docker version
```

Check Docker information:

```bash
docker info
```

List images:

```bash
docker images
```

Pull image:

```bash
docker pull nginx:latest
```

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

Remove image:

```bash
docker rmi nginx:latest
```

Remove container:

```bash
docker rm mycontainer
```

Remove stopped containers:

```bash
docker container prune
```

**Important:** Avoid using `latest` as the production deployment version. Prefer explicit version tags or immutable image digests.

---

# 5. Dockerfile

A Dockerfile is a text file containing instructions to build a Docker image.

It defines:

- Base image.
- Working directory.
- Dependencies.
- Application files.
- Environment variables.
- Exposed ports.
- Startup command.

## 5.1 Basic Dockerfile for Spring Boot

Suppose the application produces:

```text
target/application.jar
```

Dockerfile:

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/application.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Explanation:

| Instruction | Purpose |
|---|---|
| `FROM` | Specifies the base image |
| `WORKDIR` | Sets working directory |
| `COPY` | Copies files into the image |
| `ADD` | Copies files and supports additional archive/URL behavior |
| `RUN` | Executes commands during image build |
| `ENV` | Defines environment variables |
| `ARG` | Defines build-time arguments |
| `EXPOSE` | Documents the intended container port |
| `USER` | Sets the runtime user |
| `CMD` | Provides default command or arguments |
| `ENTRYPOINT` | Defines the main executable |

**Important:** `EXPOSE 8080` does not publish the port to the host. Port publishing is configured with `docker run -p`.

## 5.2 RUN vs CMD vs ENTRYPOINT

This is a frequently asked interview question.

### RUN

Executes a command during image building.

```dockerfile
RUN apt-get update && apt-get install -y curl
```

The result becomes part of the image layer.

### CMD

Provides default runtime command or arguments.

```dockerfile
CMD ["java", "-jar", "app.jar"]
```

It can be overridden when starting the container.

### ENTRYPOINT

Defines the main executable that runs when the container starts.

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]
```

It is commonly used for the primary application process.

### Comparison

| RUN | CMD | ENTRYPOINT |
|---|---|---|
| Build time | Container startup | Container startup |
| Creates image layer | Default runtime command/arguments | Main runtime executable |
| Runs while building | Can be overridden | Can be overridden with `--entrypoint` |

**Example combining ENTRYPOINT and CMD**

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]
CMD ["--spring.profiles.active=prod"]
```

Default execution:

```bash
java -jar app.jar --spring.profiles.active=prod
```

Override the default profile argument:

```bash
docker run myapp --spring.profiles.active=dev
```

### Shell form vs Exec form

Shell form:

```dockerfile
ENTRYPOINT java -jar app.jar
```

Exec form:

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Exec form is generally preferred because it runs the application directly as the container process, improving signal handling and shutdown behavior.

---

# 6. Docker Image Layers

Docker images are built from multiple filesystem layers.

Most Dockerfile instructions create a layer or contribute to the image configuration.

Example:

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY application.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Conceptually:

```text
       Final Image
            |
            v
    Application Layer
    -----------------
    Java Runtime Layer
    -----------------
    Base Image Layer
```

Layers can be reused across images when their content and build dependencies are identical.

Benefits:

- Reduced storage usage.
- Faster image downloads.
- Faster builds through caching.
- Reuse of common dependencies.

## 6.1 Layer Caching

Docker caches build steps to avoid repeating unchanged operations.

Example:

```dockerfile
FROM eclipse-temurin:21-jdk

WORKDIR /app

COPY pom.xml .

RUN mvn dependency:go-offline

COPY src ./src

RUN mvn package
```

Why is this better than copying everything first?

Suppose only Java source code changes.

If `pom.xml` is unchanged, Docker can reuse the Maven dependency layer and avoid downloading dependencies again.

Poor ordering:

```dockerfile
COPY . .
RUN mvn package
```

A source code change may invalidate the cache for the entire build step.

Better ordering:

```dockerfile
COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src
RUN mvn package
```

**Interview point:** Place frequently changing files later in the Dockerfile and stable dependency files earlier to maximize cache reuse.

Modern BuildKit also supports cache mounts, which can preserve package-manager caches across builds.

---

# 7. Docker Build Context

Build context is the set of files made available to Docker during an image build.

Example:

```bash
docker build -t myapp:1.0 .
```

The final `.` means the current directory is the build context.

Suppose:

```text
project/
    Dockerfile
    pom.xml
    src/
    target/
    .git/
```

The Docker builder can access files in the supplied build context, subject to `.dockerignore` and build configuration.

## 7.1 .dockerignore

`.dockerignore` excludes unnecessary files from the build context.

Example:

```text
.git
.idea
.vscode
target/
*.log
.env
node_modules/
```

Benefits:

- Smaller build context.
- Faster builds.
- Reduced accidental inclusion of sensitive files.
- Better build consistency.

**Important:** Excluding a file from the build context means Docker cannot copy it using `COPY` from that context.

Do not blindly exclude required build artifacts.

---

# 8. Container Lifecycle

A Docker container has several lifecycle states.

```text
        docker create
              |
              v
           Created
              |
         docker start
              |
              v
           Running
              |
      +-------+-------+
      |               |
      v               v
  docker stop      Process exits
      |               |
      +-------+-------+
              |
              v
           Exited
              |
       docker rm
              |
              v
           Removed
```

Additional state:

- Paused: Container processes are suspended.
- Restarting: Docker is restarting the container.
- Dead: Container is in an unrecoverable runtime state.

## 8.1 Container Lifecycle Commands

Create a container:

```bash
docker create --name myapp myapp:1.0
```

Start:

```bash
docker start myapp
```

Run:

```bash
docker run --name myapp -d myapp:1.0
```

Stop gracefully:

```bash
docker stop myapp
```

Forcefully terminate:

```bash
docker kill myapp
```

Restart:

```bash
docker restart myapp
```

Pause:

```bash
docker pause myapp
```

Resume:

```bash
docker unpause myapp
```

Remove:

```bash
docker rm myapp
```

Remove running container forcefully:

```bash
docker rm -f myapp
```

## 8.2 docker run Options

```bash
docker run -d \
  --name spring-app \
  -p 8080:8080 \
  --memory=512m \
  --cpus=1.0 \
  myapp:1.0
```

Explanation:

| Option | Purpose |
|---|---|
| `-d` | Run in background |
| `--name` | Assign container name |
| `-p` | Publish host port to container port |
| `--memory` | Configure memory limit |
| `--cpus` | Configure CPU limit |
| `-e` | Set environment variable |
| `-v` | Mount volume or bind mount |
| `--network` | Attach to network |
| `--restart` | Configure restart policy |

## 8.3 Inspect and Debug Containers

```bash
# Display running containers
docker ps

# Display container logs
docker logs spring-app

# Follow logs
docker logs -f spring-app

# Display last 100 log lines
docker logs --tail 100 spring-app

# Inspect configuration
docker inspect spring-app

# Execute command inside running container
docker exec -it spring-app sh

# View resource usage
docker stats

# Display container processes
docker top spring-app
```

**Interview point:** `docker exec` starts an additional process inside a running container. It does not replace the main application process.

---

# 9. Docker Volumes

Containers are designed to be replaceable. Data stored only in their writable layer can disappear when containers are removed.

Docker volumes provide persistent storage independent of a container's lifecycle.

## 9.1 Why Volumes Are Needed

Suppose a Spring Boot service writes uploaded documents inside the container.

```text
Container
   |
   +-- /app
   +-- /uploads
```

If the container is removed, files stored only in its writable layer are lost.

A volume stores data outside the container's writable layer.

```text
          Docker Container
                 |
                 v
             /uploads
                 |
                 v
            Docker Volume
                 |
                 v
          Persistent Storage
```

## 9.2 Create and Manage Volumes

Create volume:

```bash
docker volume create app-data
```

List volumes:

```bash
docker volume ls
```

Inspect volume:

```bash
docker volume inspect app-data
```

Remove volume:

```bash
docker volume rm app-data
```

Remove unused volumes:

```bash
docker volume prune
```

Run container with volume:

```bash
docker run -d \
  --name spring-app \
  -v app-data:/app/uploads \
  myapp:1.0
```

Here:

- `app-data` is the Docker volume.
- `/app/uploads` is the container mount path.

## 9.3 Named Volumes vs Anonymous Volumes

Named volume:

```bash
docker run -v app-data:/data myapp
```

Anonymous volume:

```bash
docker run -v /data myapp
```

Named volumes are easier to identify and manage.

## 9.4 Volume Use Cases

- Database persistence.
- Uploaded files.
- Shared application data.
- Persistent application-generated files.
- Development data storage.

**Important:** Docker volumes do not automatically provide database backups, high availability, or cross-host replication. Production storage architecture needs separate backup and durability planning.

---

# 10. Bind Mounts

A bind mount maps a specific host filesystem path into a container.

Example:

```bash
docker run -d \
  -v /home/user/app-logs:/app/logs \
  myapp:1.0
```

This maps:

```text
Host:
  /home/user/app-logs

Container:
  /app/logs
```

Changes made in the mounted directory are visible from both sides, subject to permissions and mount configuration.

## 10.1 Bind Mount vs Volume

| Feature | Bind Mount | Docker Volume |
|---|---|---|
| Source | Specific host path | Docker-managed storage |
| Location | Chosen by user | Managed by Docker |
| Portability | More host-dependent | Easier to manage consistently |
| Common usage | Development, host file access | Persistent application data |
| Host path | Explicit | Usually abstracted |

**Development example**

```bash
docker run -d \
  -v "$(pwd)/src:/app/src" \
  myapp:dev
```

This allows source files on the host to be accessed from the container.

**Production recommendation:** Prefer named volumes or managed persistent storage when appropriate. Use bind mounts when you explicitly need host-path control.

---

# 11. Container Networking

Docker networking allows containers to communicate with one another and with external systems.

Common network drivers:

- Bridge.
- Host.
- None.
- Overlay.
- Macvlan.

## 11.1 Bridge Network

Bridge is the common default network driver for standalone Docker containers on Linux.

Containers connected to the same user-defined bridge network can communicate using container names through Docker's embedded DNS.

Architecture:

```text
               Docker Host
                    |
              Bridge Network
                    |
         +----------+----------+
         |                     |
         v                     v
     Container A          Container B
     Spring Boot          PostgreSQL
         |                     |
         +------ TCP ----------+
```

Create network:

```bash
docker network create app-network
```

Run Spring Boot container:

```bash
docker run -d \
  --name spring-app \
  --network app-network \
  myapp:1.0
```

Run database container:

```bash
docker run -d \
  --name postgres \
  --network app-network \
  -e POSTGRES_PASSWORD=secret \
  postgres:16
```

The application can use the hostname:

```text
postgres:5432
```

For a production system, do not place database passwords directly in shell history or source-controlled configuration. Use secrets management.

## 11.2 Host Network

Host networking allows a container to share the host's network namespace on supported Linux Docker environments.

```bash
docker run --network host myapp:1.0
```

With host networking:

- The container does not receive a separate bridge-network IP.
- The application uses the host network namespace.
- Port publishing with `-p` is unnecessary and ignored.

Example:

If the application listens on port 8080, it uses the host's port 8080 directly.

**Limitations:** Host networking reduces network isolation and is platform-dependent. Docker Desktop does not provide identical host networking behavior to native Linux in every configuration.

## 11.3 Bridge vs Host Network

| Bridge | Host |
|---|---|
| Separate network namespace | Shares host network namespace |
| Container has network interface/IP | Uses host networking |
| Port mapping commonly required | Port mapping not required |
| Better default network isolation | Less network isolation |
| Common for standalone containers | Specialized performance/networking use cases |

## 11.4 Other Network Types

| Driver | Purpose |
|---|---|
| Bridge | Communication between containers on one Docker host |
| Host | Share host network namespace |
| None | Disable normal network connectivity |
| Overlay | Connect containers across multiple Docker hosts |
| Macvlan | Give containers addresses on a physical network |

Overlay networks are commonly associated with multi-host container networking, such as Docker Swarm.

Kubernetes has its own networking model and commonly uses a container network interface (CNI) implementation.

## 11.5 Docker Network Commands

```bash
# List networks
docker network ls

# Create network
docker network create app-network

# Inspect network
docker network inspect app-network

# Connect container to network
docker network connect app-network spring-app

# Disconnect container
docker network disconnect app-network spring-app

# Remove network
docker network rm app-network
```

---

# 12. Docker Compose

Docker Compose is a tool for defining and running multi-container applications using a YAML configuration file.

It is useful when an application depends on multiple services.

Example architecture:

```text
          Docker Compose
                 |
       +---------+---------+
       |         |         |
       v         v         v
   Spring Boot PostgreSQL Redis
       |         |         |
       +---------+---------+
             Network
```

## 12.1 Why Docker Compose?

Without Compose, each container must be created and configured using separate commands.

With Compose, services, networks, volumes, environment variables, and dependencies are declared in one configuration file.

Typical use cases:

- Local development.
- Integration testing.
- Demo environments.
- Small self-hosted applications.

Compose is not a replacement for a production container orchestrator when you need large-scale scheduling, cluster management, or automated workload placement.

## 12.2 Docker Compose Example

Project structure:

```text
project/
   |
   +-- Dockerfile
   +-- compose.yaml
   +-- src/
```

`compose.yaml`:

```yaml
services:

  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: spring-app
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/appdb
      SPRING_DATASOURCE_USERNAME: appuser
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
    depends_on:
      db:
        condition: service_healthy
    networks:
      - app-network

  db:
    image: postgres:16
    container_name: postgres
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network

volumes:
  postgres-data:

networks:
  app-network:
```

The example uses `${DB_PASSWORD}` from the Compose environment. Provide it securely through an appropriate local environment file or secrets mechanism. Do not commit credentials.

## 12.3 Important Compose Commands

Start services:

```bash
docker compose up
```

Start in background:

```bash
docker compose up -d
```

Build and start:

```bash
docker compose up --build -d
```

Stop services:

```bash
docker compose stop
```

Stop and remove containers and networks:

```bash
docker compose down
```

View running services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

Rebuild images:

```bash
docker compose build
```

Remove containers, networks, and named volumes declared in the Compose file:

```bash
docker compose down -v
```

**Warning:** `docker compose down -v` removes declared named volumes. This may delete persistent database data. Use it carefully.

## 12.4 depends_on vs Health Checks

`depends_on` controls startup ordering.

A basic dependency does not automatically guarantee that the dependent service is ready to accept connections.

A health check can verify application readiness for a supported dependency condition.

For example:

```yaml
depends_on:
  db:
    condition: service_healthy
```

This waits for the database health check to pass before starting the dependent service.

The application should still implement connection retry and recovery because services can become unavailable after startup.

---

# 13. Multi-Stage Docker Builds

Multi-stage builds allow developers to use one stage for compilation and another for the final runtime image.

Benefits:

- Smaller final image.
- Build tools excluded from production image.
- Reduced attack surface.
- Cleaner separation between build and runtime dependencies.

## 13.1 Problem with a Single-Stage Build

Example:

```dockerfile
FROM maven:3.9-eclipse-temurin-21

WORKDIR /app

COPY . .

RUN mvn clean package

CMD ["java", "-jar", "target/application.jar"]
```

This image contains:

- Maven.
- JDK.
- Source code.
- Build dependencies.
- Application JAR.

The production image includes tools that are not required to run the application.

## 13.2 Multi-Stage Build Example

```dockerfile
# Stage 1: Build application
FROM maven:3.9-eclipse-temurin-21 AS builder

WORKDIR /app

COPY pom.xml .

RUN mvn dependency:go-offline

COPY src ./src

RUN mvn clean package -DskipTests

# Stage 2: Runtime image
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=builder \
    /app/target/application.jar \
    app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Architecture:

```text
             Stage 1: Builder
             Maven + JDK
                  |
                  v
             Compile Source
                  |
                  v
              Application JAR
                  |
                  | COPY --from=builder
                  v
             Stage 2: Runtime
                JRE only
                  |
                  v
            Final Docker Image
```

Only the required artifact is copied into the final stage.

**Important:** `-DskipTests` skips test execution. In a proper CI/CD pipeline, tests should run in a separate validation step before publishing the production image.

## 13.3 Multi-Stage Build Advantages

| Advantage | Explanation |
|---|---|
| Smaller image | Excludes build tools |
| Better security | Reduces unnecessary software |
| Faster distribution | Smaller image transfers |
| Cleaner runtime | Contains only runtime requirements |
| Reproducibility | Separates build and execution stages |

---

# 14. Docker Image Optimization

Image optimization reduces storage consumption, deployment time, and attack surface.

## 14.1 Best Practices

1. Use minimal, trusted base images.
2. Use multi-stage builds.
3. Use `.dockerignore`.
4. Avoid installing unnecessary packages.
5. Combine related package installation commands.
6. Use explicit image versions.
7. Optimize layer ordering.
8. Remove build caches and temporary files.
9. Run as a non-root user.
10. Scan images for vulnerabilities.

## 14.2 Example: Optimized Spring Boot Image

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

RUN groupadd --system appgroup \
    && useradd --system --gid appgroup appuser

COPY --chown=appuser:appgroup \
    target/application.jar app.jar

USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

This example:

- Uses a Java runtime instead of a full build environment.
- Creates a dedicated application user.
- Sets ownership of the application artifact.
- Runs the application without root privileges.

The exact base image should be selected based on compatibility, security maintenance, size, and organizational standards.

## 14.3 Inspect Image Size

```bash
docker images
```

Inspect image layers:

```bash
docker history myapp:1.0
```

Inspect image details:

```bash
docker image inspect myapp:1.0
```

**Interview question: How do you reduce Docker image size?**

I use multi-stage builds, minimal runtime base images, `.dockerignore`, optimized layer caching, and remove unnecessary build tools and temporary files from the final image.

---

# 15. Container Registries

A container registry stores and distributes container images.

Typical workflow:

```text
Developer
    |
    v
Build Docker Image
    |
    v
Tag Image
    |
    v
Push to Registry
    |
    v
Registry Stores Image
    |
    v
Production Server / Kubernetes
    |
    v
Pull Image
    |
    v
Run Container
```

Popular container registries:

- Docker Hub.
- AWS Elastic Container Registry (ECR).
- GitHub Container Registry.
- Azure Container Registry.
- Google Artifact Registry.
- Harbor.

## 15.1 Docker Hub

Docker Hub is a public and private container image registry.

Pull image:

```bash
docker pull nginx:1.27
```

Build application image:

```bash
docker build -t myusername/myapp:1.0 .
```

Login:

```bash
docker login
```

Push image:

```bash
docker push myusername/myapp:1.0
```

**Important:** Never publish credentials or secrets inside an image. Public images should contain no sensitive information.

## 15.2 AWS ECR

Amazon Elastic Container Registry (ECR) is AWS's managed container image registry.

It supports:

- Private image repositories.
- Image storage and distribution.
- IAM-based access control.
- Image scanning capabilities.
- Integration with ECS and EKS.
- Image lifecycle policies.

### ECR Workflow

```text
        Developer / CI Pipeline
                  |
                  v
            Build Image
                  |
                  v
           Authenticate to ECR
                  |
                  v
             Tag Image
                  |
                  v
              Push Image
                  |
                  v
            AWS ECR Repository
                  |
             +----+----+
             |         |
             v         v
            ECS       EKS
             |         |
             v         v
          Containers / Pods
```

### ECR Commands

Authenticate Docker to ECR:

```bash
aws ecr get-login-password --region ap-south-1 |
docker login \
  --username AWS \
  --password-stdin ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com
```

Build image:

```bash
docker build -t spring-app:1.0 .
```

Tag image:

```bash
docker tag spring-app:1.0 \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/spring-app:1.0
```

Push image:

```bash
docker push \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/spring-app:1.0
```

Pull image:

```bash
docker pull \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/spring-app:1.0
```

Replace `ACCOUNT_ID` with the actual AWS account ID and configure the correct region and repository.

### Interview Question: Docker Hub vs AWS ECR

| Docker Hub | AWS ECR |
|---|---|
| General-purpose image registry | AWS-managed image registry |
| Public and private repositories | Private and public repository options |
| Docker ecosystem integration | AWS IAM integration |
| General registry usage | Commonly used with ECS/EKS |
| Access control through Docker Hub features | AWS identity and resource policies |

---

# 16. Container Security

Container security protects the host, containerized application, dependencies, and runtime environment.

Security must be considered throughout the image build and container lifecycle.

## 16.1 Main Container Security Risks

- Vulnerable base images.
- Outdated libraries.
- Running containers as root.
- Exposed secrets.
- Excessive Linux capabilities.
- Privileged containers.
- Unrestricted network access.
- Untrusted image sources.
- Insecure Docker daemon access.
- Sensitive data included in image layers.

## 16.2 Non-Root Containers

By default, many images run as root unless another user is configured.

Running as root increases the potential impact of container compromise.

Example:

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

RUN groupadd --system appgroup \
    && useradd --system --gid appgroup appuser

COPY --chown=appuser:appgroup app.jar .

USER appuser

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Verify runtime user:

```bash
docker exec myapp whoami
```

Expected output:

```text
appuser
```

Benefits:

- Reduces privileges.
- Limits filesystem modifications.
- Reduces impact of application compromise.
- Supports least-privilege security.

## 16.3 Image Scanning

Image scanning identifies known vulnerabilities in container images and their dependencies.

Tools include:

- Trivy.
- Docker Scout.
- Grype.
- Amazon ECR image scanning.
- Snyk Container.

Example with Trivy:

```bash
trivy image myapp:1.0
```

A scanner may identify:

- Critical vulnerabilities.
- High-severity vulnerabilities.
- Vulnerable operating system packages.
- Vulnerable application dependencies.
- Outdated components.

**Important:** Image scanning does not guarantee that an image is secure. Combine it with secure configuration, patching, provenance checks, runtime monitoring, and access controls.

## 16.4 Docker Secrets and Environment Variables

Applications need configuration such as:

- Database passwords.
- API tokens.
- OAuth credentials.
- Encryption keys.

Avoid hardcoding secrets in Dockerfiles.

Bad example:

```dockerfile
ENV DB_PASSWORD=mysecretpassword
```

This can expose the secret through image metadata or inspection.

Also avoid embedding secrets in build arguments, because build metadata or history may expose them.

Better approaches:

- Inject runtime configuration through an appropriate secrets manager.
- Use Docker secrets in supported deployment environments.
- Use AWS Secrets Manager or Systems Manager Parameter Store.
- Apply least-privilege access policies.
- Rotate secrets regularly.

For an AWS deployment:

```text
Spring Boot Container
         |
         v
IAM Role / Task Role
         |
         v
AWS Secrets Manager
         |
         v
Database Credentials
```

Prefer workload identity or task/pod roles over storing long-lived AWS access keys in containers.

## 16.5 Linux Capabilities

Linux capabilities divide root privileges into smaller permission units.

For example, a container usually does not need every capability available to the host root user.

Docker supports:

```bash
docker run \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  myapp:1.0
```

Only add the capabilities the application actually needs.

## 16.6 Read-Only Root Filesystem

A read-only root filesystem reduces the ability of a compromised application to modify its container filesystem.

```bash
docker run \
  --read-only \
  --tmpfs /tmp \
  myapp:1.0
```

If the application requires writable locations, explicitly provide suitable temporary mounts or volumes.

## 16.7 Privileged Containers

A privileged container receives extensive host-level privileges.

Avoid:

```bash
docker run --privileged myapp:1.0
```

Use privileged mode only when there is a well-understood and justified requirement.

## 16.8 Container Security Checklist

- Use trusted base images.
- Pin image versions or digests.
- Scan images before deployment.
- Run as non-root.
- Drop unnecessary Linux capabilities.
- Avoid privileged containers.
- Avoid embedding secrets in images.
- Use read-only filesystems where practical.
- Restrict network access.
- Keep Docker Engine and host OS updated.
- Protect Docker socket access.
- Use resource limits.
- Sign and verify images where supported.
- Apply least-privilege registry permissions.

**Important:** Access to `/var/run/docker.sock` is highly privileged because it can effectively grant control over the Docker host. Do not mount it into ordinary application containers.

---

# 17. Container Resource Limits

Containers share host resources. Without suitable limits, one container can consume a disproportionate amount of CPU or memory.

Docker uses Linux resource controls to enforce configured limits.

## 17.1 CPU Limits

```bash
docker run -d \
  --name spring-app \
  --cpus=1.5 \
  myapp:1.0
```

This limits the container to approximately 1.5 CPU cores of CPU time.

Other options:

```bash
--cpu-shares=512
--cpuset-cpus="0,1"
```

- `--cpus`: CPU quota.
- `--cpu-shares`: Relative CPU scheduling weight under contention.
- `--cpuset-cpus`: Restricts the CPUs on which a container can run.

CPU shares are relative weights, not hard CPU limits.

## 17.2 Memory Limits

```bash
docker run -d \
  --name spring-app \
  --memory=512m \
  --memory-swap=512m \
  myapp:1.0
```

The exact memory and swap behavior depends on the host kernel and Docker configuration.

Inspect resource usage:

```bash
docker stats
```

Inspect container configuration:

```bash
docker inspect spring-app
```

## 17.3 JVM Memory and Container Limits

Suppose a container has a memory limit of 1 GB.

The total memory budget must include:

```text
Container Memory Limit: 1 GB
             |
    +--------+---------+
    |                  |
    v                  v
  JVM Heap          Native Memory
    |                  |
    v                  v
  Objects          Thread Stacks
                   Metaspace
                   Direct Buffers
                   JVM Internals
```

If JVM heap is configured too close to the container memory limit, the container may be killed by the operating system.

Example:

```bash
docker run -d \
  --memory=1g \
  myapp:1.0
```

JVM configuration:

```bash
java -XX:MaxRAMPercentage=65.0 -jar app.jar
```

The percentage is an example, not a universal recommendation. Tune heap based on actual native memory requirements, workload, and container limits.

Modern JVMs are container-aware, but always verify the JVM version and runtime configuration.

## 17.4 Why Resource Limits Matter

- Prevent one application from exhausting host resources.
- Improve workload isolation.
- Enable predictable scheduling.
- Reduce noisy-neighbor problems.
- Support capacity planning.

---

# 18. Container Health Checks

A container being in the running state does not necessarily mean its application is healthy.

Example:

A Spring Boot container may be running while:

- Database connectivity is broken.
- Application initialization is incomplete.
- Required downstream services are unavailable.
- The HTTP server is not responding.

Health checks help distinguish process execution from application health.

## 18.1 Docker HEALTHCHECK

Docker supports a `HEALTHCHECK` instruction in the Dockerfile.

Example:

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY application.jar app.jar

EXPOSE 8080

HEALTHCHECK \
  --interval=30s \
  --timeout=5s \
  --start-period=60s \
  --retries=3 \
  CMD curl -f http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Options:

| Option | Meaning |
|---|---|
| `--interval` | Time between health checks |
| `--timeout` | Maximum time for one check |
| `--start-period` | Startup grace period |
| `--retries` | Consecutive failures before unhealthy |

This example assumes `curl` is installed in the image. Minimal runtime images may not contain it. In that case, use an available health-check mechanism or a dedicated probe approach.

## 18.2 Inspect Health Status

```bash
docker ps
```

Inspect detailed health information:

```bash
docker inspect --format='{{json .State.Health}}' spring-app
```

Possible states:

- Starting.
- Healthy.
- Unhealthy.

## 18.3 Spring Boot Actuator

Spring Boot Actuator exposes application health endpoints.

Dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Configuration:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health

  endpoint:
    health:
      probes:
        enabled: true
```

Common endpoints:

```text
/actuator/health
/actuator/health/liveness
/actuator/health/readiness
```

**Liveness:** Indicates whether the application should be considered alive.

**Readiness:** Indicates whether the application is ready to receive traffic.

Do not automatically include every external dependency in liveness checks. A temporary database outage should not necessarily cause the application to restart repeatedly.

## 18.4 Health Check vs Restart Policy

These are different concepts.

| Health Check | Restart Policy |
|---|---|
| Determines health status | Controls restart behavior |
| Can report unhealthy state | Reacts to container process exit |
| Does not automatically restart an unhealthy container in ordinary Docker Engine behavior | Can restart stopped containers based on configured policy |

Example restart policy:

```bash
docker run -d \
  --restart=unless-stopped \
  myapp:1.0
```

Common restart policies:

- `no`: Do not automatically restart.
- `on-failure`: Restart after a non-zero exit, optionally with retry limit.
- `always`: Always restart when the container exits, subject to Docker restart behavior.
- `unless-stopped`: Restart unless explicitly stopped by the user.

**Interview point:** Docker health checks and restart policies serve different purposes. An unhealthy status alone does not mean Docker will automatically restart the container.

---

# 19. Complete Spring Boot Docker Example

Let's package a Spring Boot microservice using a multi-stage build and run it with PostgreSQL.

## 19.1 Project Structure

```text
spring-app/
    |
    +-- src/
    |
    +-- pom.xml
    |
    +-- Dockerfile
    |
    +-- compose.yaml
    |
    +-- .dockerignore
```

## 19.2 Dockerfile

```dockerfile
# Build stage
FROM maven:3.9-eclipse-temurin-21 AS builder

WORKDIR /app

COPY pom.xml .

RUN mvn dependency:go-offline

COPY src ./src

RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:21-jre

WORKDIR /app

RUN groupadd --system appgroup \
    && useradd --system --gid appgroup appuser

COPY --from=builder --chown=appuser:appgroup \
    /app/target/*.jar app.jar

USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

## 19.3 .dockerignore

```text
.git
.idea
.vscode
target/
*.log
.env
```

## 19.4 Build Image

```bash
docker build -t spring-app:1.0 .
```

## 19.5 Run Container

```bash
docker run -d \
  --name spring-app \
  -p 8080:8080 \
  --memory=1g \
  --cpus=1.0 \
  spring-app:1.0
```

## 19.6 Verify

```bash
docker ps
docker logs -f spring-app
docker stats spring-app
```

Test API:

```bash
curl http://localhost:8080/actuator/health
```

## 19.7 Docker Compose Example

```yaml
services:

  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/appdb
      SPRING_DATASOURCE_USERNAME: appuser
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
    depends_on:
      db:
        condition: service_healthy
    networks:
      - backend

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend

volumes:
  postgres-data:

networks:
  backend:
```

Start:

```bash
docker compose up --build -d
```

Check:

```bash
docker compose ps
docker compose logs -f
```

Stop:

```bash
docker compose down
```

---

# 20. Docker in a CI/CD Pipeline

Docker provides a consistent artifact that can be built, tested, scanned, stored, and deployed.

Typical CI/CD architecture:

```text
          Developer Push
                 |
                 v
             Git Repo
                 |
                 v
           CI Pipeline
                 |
          +------+------+
          |             |
          v             v
       Compile         Tests
          |             |
          +------+------+
                 |
                 v
             Docker Build
                 |
                 v
             Image Scan
                 |
                 v
            Docker Registry
               (ECR)
                 |
                 v
          Deployment Pipeline
                 |
          +------+------+
          |             |
          v             v
          ECS           EKS
          |              |
          v              v
      Containers        Pods
```

Typical stages:

1. Checkout source code.
2. Compile Java application.
3. Execute unit and integration tests.
4. Build Docker image.
5. Scan image for vulnerabilities.
6. Tag image with a unique version.
7. Push image to registry.
8. Deploy the image.
9. Verify application health.
10. Monitor production metrics and logs.

**Best practice:** Use immutable image tags, such as Git commit SHA or release version, rather than relying on a mutable `latest` tag.

---

# 21. Docker vs Kubernetes

Docker and Kubernetes solve different problems.

| Docker | Kubernetes |
|---|---|
| Builds and runs containers | Orchestrates containerized workloads |
| Provides images and container management | Schedules and manages application workloads |
| Provides local networking and volumes | Provides cluster networking and storage abstractions |
| Docker Compose manages multi-container applications | Manages distributed applications across cluster nodes |
| Commonly used in development and CI | Commonly used in production orchestration |

Important distinction:

Kubernetes does not require Docker Engine as its container runtime. It uses the Container Runtime Interface (CRI), with runtimes such as containerd and CRI-O.

Docker-built images generally remain compatible with Kubernetes because they follow OCI-compatible image standards.

**Interview question: Does Kubernetes replace Docker?**

No. Kubernetes orchestrates containers, while Docker is commonly used to build and manage container images and containers. Kubernetes can run OCI-compatible images using CRI-compatible container runtimes without requiring Docker Engine.

---

# 22. Common Docker Interview Questions and Answers

### Q1. What is Docker?

Docker is a containerization platform that packages an application and its dependencies into an image, which can be executed as an isolated container.

### Q2. What is the difference between a VM and a container?

A VM runs a separate guest operating system on virtualized hardware. A container shares the host kernel and isolates application processes using OS-level mechanisms. Containers generally have lower overhead and faster startup.

### Q3. What is Docker Engine?

Docker Engine is the platform that builds, runs, and manages Docker images, containers, networks, and volumes.

### Q4. What is Docker daemon?

The Docker daemon (`dockerd`) is the background service that manages Docker objects and communicates with container runtime components.

### Q5. What happens when you execute `docker run`?

Docker checks the image, pulls it if necessary, creates the container, configures its filesystem and networking, and starts the container's configured process.

### Q6. What is the difference between an image and a container?

An image is an immutable template. A container is an instance created from that image with its own runtime configuration and writable layer.

### Q7. What is a Dockerfile?

A Dockerfile is a declarative text file containing instructions for building a Docker image.

### Q8. What is Docker layer caching?

Docker reuses unchanged build layers to avoid repeating work during subsequent image builds. Correct instruction ordering improves build speed.

### Q9. What is Docker build context?

It is the set of files supplied to the Docker builder. The `.` in `docker build -t myapp .` specifies the current directory as the build context.

### Q10. What is the purpose of `.dockerignore`?

It excludes unnecessary or sensitive files from the build context, improving build efficiency and reducing accidental inclusion of files.

### Q11. What is the difference between RUN and CMD?

`RUN` executes commands during image building. `CMD` defines the default command or arguments used when a container starts.

### Q12. What is the difference between CMD and ENTRYPOINT?

`CMD` provides default runtime instructions that are easily overridden. `ENTRYPOINT` defines the main executable. They can be combined so that `CMD` supplies default arguments to `ENTRYPOINT`.

### Q13. What is a multi-stage Docker build?

It uses multiple build stages, typically compiling an application in one stage and copying only the required runtime artifact into a smaller final image.

### Q14. Why are Docker volumes required?

Containers are replaceable, and data in their writable layer is not a reliable persistence mechanism. Volumes store data independently of a container's lifecycle.

### Q15. What is the difference between a volume and a bind mount?

A volume is managed by Docker, while a bind mount maps a specific host filesystem path into a container.

### Q16. What is bridge networking?

Bridge networking connects containers through a virtual network on a Docker host. User-defined bridge networks support container-to-container communication using names.

### Q17. What is host networking?

Host networking allows a container to share the host's network namespace on supported Linux environments, reducing network isolation.

### Q18. What is Docker Compose?

Docker Compose defines and manages multi-container applications using a YAML file.

### Q19. What is a container registry?

A registry stores and distributes container images. Docker Hub and AWS ECR are examples.

### Q20. How do you push a Docker image to AWS ECR?

Build the image, authenticate using AWS CLI and ECR, tag it with the ECR repository address, and push it using `docker push`.

### Q21. Why should containers run as non-root?

Running as non-root follows the principle of least privilege and reduces the potential impact of application compromise.

### Q22. How do you scan a Docker image?

Use tools such as Trivy, Grype, Docker Scout, or registry-integrated scanning to identify known vulnerabilities in OS packages and application dependencies.

### Q23. How do you limit container CPU and memory?

```bash
docker run \
  --cpus=1.0 \
  --memory=512m \
  myapp:1.0
```

These limits help prevent resource exhaustion and noisy-neighbor problems.

### Q24. What is a Docker health check?

A health check periodically executes a configured command to report whether the application inside the container is healthy.

### Q25. What is the difference between health check and restart policy?

A health check reports application health. A restart policy determines how Docker responds when a container process exits. An unhealthy status alone does not automatically restart the container.

### Q26. What happens to data when a container is deleted?

Data in the container's writable layer is removed with the container. Data in separately managed volumes persists unless the volume is also removed.

### Q27. Can multiple containers use the same Docker image?

Yes. Multiple containers can be created from the same image, each with independent runtime configuration and writable layers.

### Q28. What is the difference between `docker stop` and `docker kill`?

`docker stop` requests graceful termination and waits for a configured timeout before forcing termination. `docker kill` sends a termination signal immediately, SIGKILL by default.

### Q29. What is the difference between EXPOSE and -p?

`EXPOSE` documents the intended container port in the image. `-p` publishes a container port to a host port.

### Q30. How would you debug a Docker container that keeps restarting?

I would inspect its state, exit code, logs, configuration, resource usage, and health-check results.

```bash
docker ps -a
docker logs container-name
docker inspect container-name
docker stats
```

Then I would investigate application startup errors, missing environment variables, invalid configuration, dependency failures, and memory limits.

---

# 23. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| VM | Separate guest OS |
| Container | Shares host kernel |
| Docker Engine | Container management platform |
| Docker daemon | Background management service |
| Docker client | CLI interface |
| Image | Immutable application template |
| Container | Runtime instance of an image |
| Dockerfile | Image build instructions |
| Image layer | Reusable filesystem layer |
| Layer caching | Reuses unchanged build steps |
| Build context | Files available to builder |
| `.dockerignore` | Excludes build context files |
| Volume | Docker-managed persistent storage |
| Bind mount | Maps host path into container |
| Bridge | Isolated container network |
| Host | Shares host network namespace |
| Compose | Multi-container configuration |
| Multi-stage build | Separate build and runtime images |
| Registry | Stores and distributes images |
| Docker Hub | General-purpose image registry |
| AWS ECR | AWS container registry |
| Non-root | Runs application with reduced privileges |
| Image scanning | Detects known vulnerabilities |
| cgroups | Resource controls |
| Namespaces | Isolation mechanisms |
| Health check | Reports container application health |
| Restart policy | Controls behavior after container exit |

## Most Important Docker Commands

```bash
# Images
docker images
docker pull nginx
docker build -t myapp:1.0 .
docker push myapp:1.0
docker rmi myapp:1.0

# Containers
docker run -d --name app -p 8080:8080 myapp:1.0
docker ps
docker ps -a
docker stop app
docker start app
docker restart app
docker rm app
docker exec -it app sh
docker logs -f app
docker inspect app
docker stats

# Volumes
docker volume create app-data
docker volume ls
docker volume inspect app-data
docker volume rm app-data

# Networks
docker network ls
docker network create app-network
docker network inspect app-network
docker network connect app-network app

# Compose
docker compose up -d
docker compose up --build -d
docker compose ps
docker compose logs -f
docker compose down

# Image analysis
docker history myapp:1.0
docker image inspect myapp:1.0
```

---

# 24. SDE-2 Practical Preparation Checklist

**Fundamentals**

- [ ] Explain VMs vs containers.
- [ ] Explain namespaces and cgroups.
- [ ] Explain Docker Engine architecture.
- [ ] Understand Docker client and daemon.
- [ ] Explain image vs container.
- [ ] Understand container lifecycle.

**Dockerfile and image building**

- [ ] Write a Dockerfile for Spring Boot.
- [ ] Explain FROM, RUN, COPY, WORKDIR, USER, CMD, ENTRYPOINT.
- [ ] Explain RUN vs CMD vs ENTRYPOINT.
- [ ] Explain image layers and caching.
- [ ] Explain build context and `.dockerignore`.
- [ ] Create a multi-stage Maven build.
- [ ] Optimize image size.

**Storage and networking**

- [ ] Create and inspect Docker volumes.
- [ ] Explain bind mounts vs volumes.
- [ ] Configure bridge networking.
- [ ] Explain host networking.
- [ ] Connect two containers using container DNS.
- [ ] Explain port publishing.

**Compose and registry**

- [ ] Create a Compose file with Spring Boot and PostgreSQL.
- [ ] Configure health checks and service dependencies.
- [ ] Build and push an image to Docker Hub.
- [ ] Explain AWS ECR authentication and image publishing.
- [ ] Understand immutable image tagging.

**Security and production**

- [ ] Run containers as non-root.
- [ ] Scan images using Trivy.
- [ ] Avoid embedding secrets in images.
- [ ] Understand Linux capabilities.
- [ ] Configure CPU and memory limits.
- [ ] Explain Docker health checks.
- [ ] Explain restart policies.
- [ ] Debug containers using logs, inspect, and stats.
- [ ] Explain Docker's role in CI/CD and Kubernetes.

**Final interview takeaway:** For an SDE-2 Java engineer, Docker knowledge means being able to package a Spring Boot microservice, build an optimized image, manage its configuration and persistent data, connect it to dependencies, apply resource and security controls, publish it to a registry such as AWS ECR, and troubleshoot it when running in production.

# 16.3 Kubernetes and Container Orchestration

## 1. Kubernetes Fundamentals

### What is Kubernetes?

Kubernetes (K8s) is an open-source container orchestration platform used to deploy, manage, scale, and maintain containerized applications.

Docker helps package and run containers. Kubernetes manages containers across multiple machines.

**Problems Kubernetes solves:**
- Container scheduling across multiple servers.
- Automatic application scaling.
- Container restart and self-healing.
- Service discovery and load balancing.
- Rolling deployments and rollbacks.
- Configuration and secret management.
- Persistent storage management.
- Resource allocation and workload isolation.

### Docker vs Kubernetes

| Docker | Kubernetes |
|---|---|
| Builds and runs containers | Orchestrates containers |
| Primarily works at container level | Manages workloads across a cluster |
| Docker Engine runs containers | Uses a container runtime |
| Manual scaling is possible | Supports automated scaling |
| Docker Compose manages multi-container applications on a host | Kubernetes manages distributed workloads |

**Interview answer:**

Docker packages an application and its dependencies into an image. Kubernetes deploys and manages those containers across a cluster, providing scheduling, scaling, service discovery, self-healing, and deployment management.

---

## 2. Kubernetes Architecture

A Kubernetes cluster consists of two major components:

1. Control Plane – manages the cluster.
2. Worker Nodes – execute application workloads.

### Architecture diagram

```text
                  Kubernetes Cluster
                          |
          +---------------+----------------+
          |                                |
     Control Plane                     Worker Nodes
          |                                |
   +------+-------+                 +------+-------+
   |              |                 |              |
 API Server   Scheduler          Node 1         Node 2
   |              |                 |              |
   |         Controller             |              |
   |          Manager               |              |
   |              |               Kubelet        Kubelet
   |              |                 |              |
   +---- etcd ----+              Kube-proxy     Kube-proxy
                                   |              |
                               Container      Container
                               Runtime        Runtime
                                   |              |
                                 Pods           Pods
```

### 2.1 Control Plane

The Control Plane manages the overall Kubernetes cluster.

Responsibilities:
- Accepts deployment and management requests.
- Maintains the desired cluster state.
- Schedules workloads onto worker nodes.
- Monitors cluster health.
- Reconciles actual state with desired state.

Example:

You deploy a Spring Boot application with three replicas.

The Control Plane ensures Kubernetes maintains three running replicas, replacing failed Pods when possible.

### 2.2 Worker Nodes

Worker nodes are machines where application containers execute.

A worker node typically contains:

- Kubelet.
- Kube-proxy or an equivalent networking implementation.
- Container runtime.
- Pods.

Example:

A production cluster might have multiple worker nodes running Spring Boot microservices, Kafka consumers, and background processing workloads.

### 2.3 Kubernetes API Server

The API Server is the central entry point for Kubernetes management operations.

Responsibilities:
- Receives requests from `kubectl`, applications, and internal components.
- Authenticates and authorizes requests.
- Validates Kubernetes objects.
- Processes admission controls.
- Reads and updates cluster state in etcd.

Example:

When you execute:

```bash
kubectl apply -f deployment.yaml
```

The request goes to the Kubernetes API Server.

The API Server validates the Deployment specification and persists the desired state.

**Important:** The API Server is the primary communication interface for Kubernetes components.

### 2.4 Scheduler

The Scheduler decides which worker node should run a newly created Pod.

It considers:
- Available CPU and memory.
- Pod resource requests.
- Node selectors.
- Node affinity and anti-affinity.
- Taints and tolerations.
- Pod topology constraints.
- Storage and scheduling constraints.

Example:

A Pod requests:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
```

The Scheduler searches for a suitable node with sufficient allocatable resources and compatible scheduling constraints.

**Important:** The Scheduler selects a node. The Kubelet on that node coordinates Pod execution.

### 2.5 Controller Manager

The Controller Manager runs controllers that continuously compare actual cluster state with desired state.

Examples:
- Deployment controller.
- ReplicaSet controller.
- Node controller.
- Job controller.
- EndpointSlice controller.

Example:

Desired state:

```text
Replicas = 3
```

Actual state:

```text
Running Pods = 2
```

The relevant controllers work through the API Server to create another Pod.

This process is called the **reconciliation loop**.

### 2.6 etcd

etcd is a distributed, strongly consistent key-value store used to persist Kubernetes cluster state.

It stores information such as:
- Deployments.
- Pods and their metadata.
- Services.
- ConfigMaps.
- Secrets.
- Cluster configuration.
- Resource definitions.

Important characteristics:
- Distributed key-value database.
- Uses the Raft consensus algorithm.
- Supports consistent reads and writes.
- Critical for cluster recovery.
- Requires reliable backup and disaster recovery.

**Important:** etcd is not an application database. It stores Kubernetes cluster state, not business data such as customer transactions.

If etcd becomes unavailable, cluster management operations can be affected even if already-running application containers continue executing.

### 2.7 Kubelet

Kubelet is an agent running on every worker node.

Responsibilities:
- Watches Pod assignments through the API Server.
- Ensures assigned Pods are running.
- Coordinates with the container runtime.
- Executes container health checks.
- Reports node and Pod status.

Example:

The Scheduler assigns a Spring Boot Pod to Node 1.

The Kubelet on Node 1 receives the assignment and coordinates with the container runtime to start the Pod's containers.

### 2.8 Kube-proxy

Kube-proxy implements Kubernetes Service networking on worker nodes in common cluster configurations.

Responsibilities:
- Implements Service virtual IP routing.
- Helps route traffic to eligible Pod endpoints.
- Uses networking mechanisms such as iptables or IPVS, depending on configuration.

Some Kubernetes networking implementations replace kube-proxy with their own dataplane.

Example:

A Service has three Spring Boot Pods as endpoints. Traffic addressed to the Service IP is routed to an eligible backend Pod.

### 2.9 Container Runtime

The container runtime is responsible for running containers.

Common runtimes:
- containerd.
- CRI-O.

Kubernetes communicates with the runtime through the Container Runtime Interface (CRI).

Responsibilities:
- Pull container images.
- Create and start containers.
- Stop and remove containers.
- Manage container execution.

**Interview distinction:**

- Docker is commonly used to build container images.
- Kubernetes does not require Docker Engine to run containers.
- containerd and CRI-O are common Kubernetes container runtimes.

---

## 3. Kubernetes Workloads

A workload represents an application or process running inside Kubernetes.

### 3.1 Pods

A Pod is the smallest deployable unit in Kubernetes.

A Pod contains one or more containers that share:
- Network namespace and IP address.
- Port space.
- Storage volumes.
- Lifecycle boundaries.

Example:

A Spring Boot application might run inside one Pod with one application container.

A Pod can also contain a sidecar container, such as a logging or proxy agent.

```text
Pod
 |
 +----------------------+
 |                      |
 | Spring Boot          |
 | Application          |
 |                      |
 | Logging Sidecar      |
 |                      |
 +----------------------+
       Shared Network
       Shared Volumes
```

Important:
- Containers inside a Pod communicate through `localhost`.
- Containers in a Pod share the same Pod IP.
- Pods are generally replaceable and ephemeral.
- A replacement Pod normally receives a different IP address.

**Interview question: Why don't we directly manage individual Pods in production?**

Because individual Pods do not provide the desired-state management and replacement behavior offered by higher-level controllers such as Deployments and StatefulSets.

### 3.2 ReplicaSets

A ReplicaSet maintains a specified number of running Pod replicas.

Example:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: payment-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment
  template:
    metadata:
      labels:
        app: payment
    spec:
      containers:
        - name: payment
          image: payment-service:1.0
```

If one Pod fails, the ReplicaSet attempts to create another Pod.

In most application deployments, we create Deployments rather than managing ReplicaSets directly.

### 3.3 Deployments

A Deployment manages stateless application workloads.

Responsibilities:
- Creates and manages ReplicaSets.
- Maintains desired replica count.
- Supports rolling updates.
- Supports rollbacks.
- Replaces unhealthy or deleted Pods through its controllers.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment
  template:
    metadata:
      labels:
        app: payment
    spec:
      containers:
        - name: payment
          image: payment-service:1.0
          ports:
            - containerPort: 8080
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

Check:

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods
```

**Real-world example:**

A telecom GRC platform has three Spring Boot application replicas. A Deployment ensures the desired number of replicas is maintained.

### 3.4 StatefulSets

StatefulSets manage applications that require stable identities and persistent storage associations.

Characteristics:
- Stable Pod names.
- Stable network identities when paired with a Headless Service.
- Ordered deployment and termination behavior by default.
- Persistent volume associations.
- Useful for stateful distributed applications.

Example Pod names:

```text
kafka-0
kafka-1
kafka-2
```

Unlike ordinary Deployment Pods, StatefulSet Pods have predictable identities.

Common use cases:
- Databases.
- Kafka brokers.
- Distributed storage systems.
- Stateful clustered applications.

**Important:** StatefulSets do not automatically make an application highly available. The application itself still needs replication, recovery, and consistency mechanisms.

### 3.5 DaemonSets

A DaemonSet ensures that a Pod runs on each eligible node.

Common use cases:
- Log collection agents.
- Monitoring agents.
- Node-level networking components.
- Security agents.

Example:

A logging agent such as Fluent Bit can run on every worker node to collect container logs.

```text
Node 1 -> Logging Pod
Node 2 -> Logging Pod
Node 3 -> Logging Pod
```

### 3.6 Jobs

A Job runs a task until it completes successfully according to its completion requirements.

Use cases:
- Database migration.
- Batch processing.
- Data import.
- One-time cleanup tasks.
- Report generation.

Example:

A Spring Boot batch application processes historical compliance records and exits after completion.

### 3.7 CronJobs

A CronJob creates Jobs on a recurring schedule.

Example:

Run a compliance report every day at 2 AM.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: compliance-report
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: compliance-report:1.0
```

Cron syntax:

```text
Minute Hour Day Month Weekday
```

Important considerations:
- Set appropriate concurrency policy.
- Configure job history limits.
- Make batch processing idempotent.
- Account for missed schedules and retries.
- Do not assume a CronJob guarantees exactly-once business execution.

### 3.8 Workload comparison

| Workload | Main purpose | Example |
|---|---|---|
| Pod | Smallest deployable unit | One application instance |
| ReplicaSet | Maintain replicas | Three Pods |
| Deployment | Manage stateless releases | Spring Boot API |
| StatefulSet | Stable identity and storage | Kafka broker |
| DaemonSet | Pod per eligible node | Monitoring agent |
| Job | Run to completion | Data migration |
| CronJob | Run on schedule | Daily report |

---

## 4. Kubernetes Networking and Configuration

### 4.1 Kubernetes Service

A Service provides a stable network endpoint for accessing a group of Pods.

Problem:

Pods are temporary. When a Pod is recreated, its IP address may change.

Solution:

A Service provides a stable virtual IP and DNS name, routing traffic to eligible endpoints.

Example:

```text
                 Payment Service
                  ClusterIP
                      |
             +--------+--------+
             |        |        |
           Pod 1    Pod 2    Pod 3
```

Example Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-service
spec:
  selector:
    app: payment
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

Here:
- `port` is the Service port.
- `targetPort` is the container port.
- `selector` identifies matching Pods.

### 4.2 ClusterIP

ClusterIP exposes a Service inside the Kubernetes cluster.

Characteristics:
- Default Service type.
- Accessible internally.
- Not directly exposed as a public endpoint.

Example:

The Order Service communicates with the Payment Service using:

```text
http://payment-service
```

### 4.3 NodePort

NodePort exposes a Service through a port on each eligible node.

Example:

```text
http://<node-ip>:30080
```

Typical default NodePort range:

```text
30000-32767
```

Use cases:
- Basic external access.
- Development and testing.
- Environments where an external load balancer is not available.

For production HTTP applications, an Ingress or LoadBalancer-based design is generally preferred.

### 4.4 LoadBalancer

LoadBalancer exposes a Service through an external load balancer, usually provisioned through cloud provider integration.

Example:

```text
Internet
   |
Cloud Load Balancer
   |
Kubernetes Service
   |
Application Pods
```

Common in:
- AWS.
- Azure.
- Google Cloud.

### 4.5 Ingress

Ingress defines HTTP/HTTPS routing rules for accessing Services from outside the cluster.

It supports:
- Host-based routing.
- Path-based routing.
- TLS termination, when configured.
- Routing to different Services.

Example:

```text
api.example.com/orders  -> Order Service
api.example.com/payments -> Payment Service
api.example.com/users   -> User Service
```

Example Ingress resource:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: application-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /payments
            pathType: Prefix
            backend:
              service:
                name: payment-service
                port:
                  number: 80
```

**Important:** An Ingress resource only defines routing rules. It requires an Ingress Controller to implement those rules.

### 4.6 Ingress Controller

An Ingress Controller watches Ingress resources and implements the configured routing behavior.

Examples:
- NGINX Ingress Controller.
- Traefik.
- Cloud-provider-specific ingress controllers.

Difference:

| Ingress | Ingress Controller |
|---|---|
| Kubernetes API resource | Running controller implementation |
| Defines routing rules | Implements routing |
| Configuration | Actual traffic handling |
| Does not independently route traffic | Processes traffic according to rules |

Note: The Kubernetes Ingress API is stable, but Gateway API is the more expressive option for many newer traffic-management use cases.

### 4.7 ConfigMaps

A ConfigMap stores non-sensitive application configuration.

Examples:
- Application environment.
- Service URLs.
- Feature flags.
- Log levels.
- Non-secret configuration files.

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: payment-config
data:
  SPRING_PROFILES_ACTIVE: "prod"
  PAYMENT_TIMEOUT: "3000"
```

Inject into a container:

```yaml
envFrom:
  - configMapRef:
      name: payment-config
```

Spring Boot can read these values through environment variables.

### 4.8 Secrets

Secrets store sensitive configuration, such as:
- Database passwords.
- API keys.
- TLS certificates.
- Authentication tokens.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret
type: Opaque
stringData:
  DB_USERNAME: app_user
  DB_PASSWORD: strong-password
```

Use it:

```yaml
envFrom:
  - secretRef:
      name: database-secret
```

**Security considerations:**
- Kubernetes Secret data is base64-encoded by default, not automatically encrypted simply because it is stored as a Secret.
- Enable encryption at rest for etcd.
- Apply least-privilege RBAC.
- Avoid printing secrets in logs.
- Restrict access by namespace and service account.
- Consider external secret-management systems such as AWS Secrets Manager or HashiCorp Vault.

### 4.9 Namespaces

Namespaces logically separate resources inside a cluster.

Example:

```text
Kubernetes Cluster
 |
 +-- dev
 |    +-- payment-service
 |    +-- order-service
 |
 +-- staging
 |    +-- payment-service
 |    +-- order-service
 |
 +-- production
      +-- payment-service
      +-- order-service
```

Benefits:
- Environment separation.
- Resource quotas.
- Access control.
- Organization of application resources.

Namespaces provide logical isolation, not complete security isolation by themselves.

### 4.10 Network Policies

Network Policies control network traffic between Pods and other network endpoints.

They can restrict:
- Incoming traffic (ingress).
- Outgoing traffic (egress).
- Pod-to-Pod communication.
- Communication with selected namespaces or IP ranges.

Example:

Only allow the Payment Service to receive traffic from Pods labelled `app: order`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-network-policy
spec:
  podSelector:
    matchLabels:
      app: payment
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: order
      ports:
        - protocol: TCP
          port: 8080
```

Important:
- Network Policy enforcement depends on the cluster networking plugin.
- Creating a policy without a supporting implementation may not enforce the expected restrictions.
- Policies should be designed carefully to avoid blocking DNS or required application traffic.

### 4.11 DNS inside Kubernetes

Kubernetes provides DNS-based service discovery.

Example:

A Service named `payment-service` in namespace `production` can be reached from another Pod using:

```text
payment-service
```

Within the same namespace, the short Service name is generally sufficient.

Across namespaces:

```text
payment-service.production
```

Fully qualified Service DNS name:

```text
payment-service.production.svc.cluster.local
```

Typical Service DNS format:

```text
<service-name>.<namespace>.svc.cluster.local
```

Pod DNS behavior can differ depending on configuration and whether the Pod has a dedicated hostname/subdomain.

**Interview scenario:**

Order Service cannot connect to Payment Service.

Check:
1. Service exists.
2. Service selector matches Pod labels.
3. Endpoints or EndpointSlices exist.
4. DNS resolves correctly.
5. Network Policies allow traffic.
6. Application listens on the expected port.

---

## 5. Kubernetes Storage

Containers are generally ephemeral. Data stored only in a container's writable filesystem may be lost when that container is replaced.

Kubernetes provides storage abstractions to preserve data independently of container lifecycles.

### 5.1 Persistent Volume (PV)

A Persistent Volume is a cluster storage resource made available to workloads.

It represents storage such as:
- AWS EBS.
- Azure Disk.
- Google Persistent Disk.
- NFS.
- Other supported storage systems.

### 5.2 Persistent Volume Claim (PVC)

A PVC is a request for persistent storage by an application.

Example:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: payment-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

A Pod can mount the PVC:

```yaml
volumes:
  - name: data-volume
    persistentVolumeClaim:
      claimName: payment-data

containers:
  - name: payment
    image: payment-service:1.0
    volumeMounts:
      - name: data-volume
        mountPath: /app/data
```

### 5.3 Storage Class

A StorageClass defines how storage can be dynamically provisioned.

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-storage
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
```

When a PVC requests this StorageClass, the storage provisioner can create an appropriate storage volume.

The exact provisioner and parameters depend on the Kubernetes environment.

### 5.4 Storage lifecycle

```text
Application Pod
      |
      v
Persistent Volume Claim
      |
      v
Storage Class
      |
      v
Storage Provisioner
      |
      v
Persistent Volume
      |
      v
Underlying Disk / Storage
```

Two common provisioning models:

**Static provisioning**
- An administrator creates PV resources.
- Applications request storage through PVCs.
- Kubernetes binds a compatible PV to the PVC.

**Dynamic provisioning**
- The application creates a PVC.
- The StorageClass and provisioner create storage automatically.

### 5.5 Stateful Storage

Stateful applications need persistent data and often stable identities.

Example:

A PostgreSQL database running in Kubernetes may use:
- StatefulSet.
- Headless Service.
- PVC.
- StorageClass.

```text
PostgreSQL StatefulSet
       |
       +-- postgres-0 -> PVC-0 -> Disk-0
       |
       +-- postgres-1 -> PVC-1 -> Disk-1
```

Important:
- StatefulSet manages identity and Pod lifecycle.
- PVC requests persistent storage.
- PV represents provisioned storage.
- StorageClass controls provisioning behavior.

A PVC does not automatically provide database replication, backup, or disaster recovery.

### 5.6 Access Modes

| Access mode | Meaning |
|---|---|
| ReadWriteOnce (RWO) | Read-write mounting by one node at a time |
| ReadOnlyMany (ROX) | Read-only mounting by multiple nodes |
| ReadWriteMany (RWX) | Read-write mounting by multiple nodes |
| ReadWriteOncePod (RWOP) | Read-write mounting by a single Pod, where supported |

Access mode support depends on the storage driver and underlying storage system.

**Important interview point:** RWO means one node, not necessarily one Pod. RWOP is the access mode intended to constrain mounting to a single Pod.

---

## 6. Kubernetes Scaling and Reliability

### 6.1 Horizontal Pod Autoscaler (HPA)

HPA automatically increases or decreases the number of Pod replicas based on observed metrics.

Common scaling metrics:
- CPU utilization.
- Memory utilization, when configured and supported.
- Custom application metrics.
- External metrics.

Example:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payment-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payment-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

If average CPU utilization exceeds the target, HPA may increase replicas.

Requirements:
- Metrics Server or another supported metrics source for resource metrics.
- CPU or memory resource requests for utilization-based calculations.
- Appropriate scale-up and scale-down policies.

**Important:** HPA changes Pod replica count. It does not itself add worker nodes.

### 6.2 Vertical Pod Autoscaler (VPA)

VPA recommends or adjusts CPU and memory resource requests for containers.

Example:

A Spring Boot service consistently needs more memory than its configured request.

VPA can recommend a higher memory request or apply an update depending on its configuration and update mode.

Common modes:
- Off: recommendation only.
- Initial: applies recommendations when Pods are created.
- Recreate: may evict and recreate Pods to apply new resource values.
- InPlaceOrRecreate: uses in-place resource updates where supported, otherwise recreates Pods.

**Important:** VPA and HPA can conflict when both independently control scaling based on CPU or memory utilization. Design their metrics and responsibilities carefully.

### 6.3 Cluster Autoscaler

Cluster Autoscaler adjusts the number of worker nodes based on scheduling demand and available capacity.

Example:

```text
Traffic increases
       |
       v
HPA increases replicas
       |
       v
New Pods cannot be scheduled
       |
       v
Cluster Autoscaler adds nodes
       |
       v
Pods get scheduled
```

Difference:

| Autoscaler | Responsibility |
|---|---|
| HPA | Adjust Pod replicas |
| VPA | Adjust container resource requests |
| Cluster Autoscaler | Adjust cluster node count |

### 6.4 Liveness Probe

Liveness Probe checks whether a container is still functioning.

If liveness checks repeatedly fail, Kubernetes restarts the container.

Example:

A Spring Boot application is stuck in an unrecoverable internal state.

The liveness probe fails and Kubernetes restarts the container.

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 20
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

### 6.5 Readiness Probe

Readiness Probe determines whether a container is ready to receive traffic.

If readiness fails:
- The Pod remains running.
- The Pod is removed from eligible Service endpoints.
- Traffic is not routed to that Pod through the Service.

Example:

A Spring Boot application has started but has not completed initialization.

Readiness remains false until the application can serve requests.

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

### 6.6 Startup Probe

Startup Probe gives slow-starting applications additional time to initialize.

Until the startup probe succeeds, Kubernetes does not run the configured liveness and readiness probes for that container.

Example:

A Java application takes 90 seconds to load configuration, initialize caches, and connect to dependencies.

```yaml
startupProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  periodSeconds: 10
  failureThreshold: 15
```

This allows approximately 150 seconds for startup checks, subject to probe behavior and configuration.

### 6.7 Probe comparison

| Probe | Purpose | Failure behavior |
|---|---|---|
| Liveness | Is the application functioning? | Container restart |
| Readiness | Can the application serve traffic? | Remove from eligible endpoints |
| Startup | Has startup completed? | Restart after configured failures |

**Interview question: Why should readiness and liveness be separate?**

Because an application can be alive but temporarily unable to serve traffic. Restarting it unnecessarily may make an incident worse. Readiness removes it from traffic without restarting it.

### 6.8 Resource Requests

Requests define the resources Kubernetes uses for scheduling and resource accounting.

Example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
```

Meaning:
- CPU request: 0.5 CPU core.
- Memory request: 512 MiB.

The Scheduler uses resource requests when deciding whether a node can accommodate a Pod.

### 6.9 Resource Limits

Limits define the maximum resource consumption allowed for a container.

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
```

Meaning:
- CPU request: 0.5 core.
- CPU limit: 1 core.
- Memory request: 512 MiB.
- Memory limit: 1 GiB.

### 6.10 CPU Throttling

CPU is a compressible resource.

When a container reaches its CPU limit, the Linux kernel can throttle its CPU usage.

Symptoms:
- Increased request latency.
- Reduced throughput.
- Slow background processing.
- CPU throttling metrics increase.

A container may show low observed CPU utilization while experiencing throttling because it is prevented from using more CPU.

Troubleshooting:
- Check CPU usage and throttling metrics.
- Inspect CPU requests and limits.
- Check application thread-pool configuration.
- Profile CPU-intensive code.
- Evaluate whether the CPU limit is unnecessarily restrictive.

### 6.11 Memory Limits and OOMKilled

Memory is a non-compressible resource.

If a container exceeds its memory limit, the kernel can terminate a process due to an out-of-memory condition.

Kubernetes may report:

```text
Reason: OOMKilled
Exit Code: 137
```

Possible causes:
- Memory leak.
- Excessive heap allocation.
- Large in-memory collections.
- Unbounded caches.
- Excessive concurrent requests.
- Native memory consumption.
- JVM heap configured too close to the container limit.

**Java/Spring Boot example:**

Container memory limit:

```text
1 GiB
```

Do not assume the JVM can safely use the full 1 GiB as heap.

Memory is also needed for:
- Metaspace.
- Thread stacks.
- Direct buffers.
- JIT and other JVM native allocations.
- Native libraries.
- Other processes in the container.

Configure heap sizing with container limits in mind, and monitor total process memory rather than heap alone.

Useful JVM options:

```bash
-XX:MaxRAMPercentage=65
-XX:+UseContainerSupport
```

These are examples, not universal production values. Validate them against the JVM version and workload.

### 6.12 Pod Eviction

Kubernetes may evict Pods when a node experiences resource pressure.

Common node conditions:
- MemoryPressure.
- DiskPressure.
- PIDPressure.

Eviction can happen when a node cannot safely sustain its workloads.

Kubernetes considers factors such as:
- Whether usage exceeds requests.
- Pod priority.
- Resource consumption.
- Available node resources.

**Difference:**

- OOMKilled: a process is killed due to an out-of-memory condition, often after exceeding a container memory limit.
- Evicted: Kubernetes terminates a Pod to protect node stability or respond to resource pressure.

### 6.13 Rolling Deployments

A Deployment can update application versions gradually without stopping the entire application.

Example:

```text
Version 1.0
   |
   v
3 Running Pods
   |
   v
Deploy Version 1.1
   |
   +-- Create new Pod
   |
   +-- Wait for readiness
   |
   +-- Remove old Pod
   |
   v
All Pods run Version 1.1
```

Deployment strategy:

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

Meaning:
- `maxSurge: 1`: temporarily allow one extra Pod above the desired count.
- `maxUnavailable: 0`: do not intentionally reduce the number of available replicas during the rollout.

Actual availability still depends on capacity, probes, application behavior, and cluster health.

### 6.14 Rollbacks

If a new version introduces problems, a Deployment can roll back to a previous revision.

Commands:

```bash
kubectl rollout history deployment/payment-service

kubectl rollout undo deployment/payment-service

kubectl rollout status deployment/payment-service
```

Rollback restores a previous Deployment revision.

**Important:** Rolling back application code does not automatically reverse database schema changes or business data modifications. Database migrations must be designed for compatibility and safe recovery.

### 6.15 Self-Healing

Kubernetes continuously works to restore the declared desired state.

Examples:
- Failed container gets restarted according to its restart policy and probe behavior.
- Missing Deployment replica is recreated.
- Pods may be rescheduled after node failure.
- Unready Pods are removed from eligible Service endpoints.

Self-healing does not mean every failure is automatically recoverable. Persistent application bugs, bad configuration, missing storage, and external dependency failures still require engineering intervention.

### 6.16 Pod Disruption Budget (PDB)

A Pod Disruption Budget limits the number of voluntary disruptions that can occur simultaneously.

It helps preserve application availability during:
- Node maintenance.
- Cluster upgrades.
- Voluntary node draining.

Example:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payment-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: payment
```

This requires at least two matching Pods to remain available during supported voluntary disruptions.

Important:
- PDBs do not prevent involuntary disruptions such as hardware failures.
- They do not replace replica management or application-level fault tolerance.
- An overly restrictive PDB can block maintenance operations.

---

## 7. Kubernetes Troubleshooting

Production troubleshooting is one of the most important Kubernetes skills for an SDE-2 engineer.

Follow a systematic approach:

```text
Identify the symptom
       |
       v
Check Pod status
       |
       v
Inspect Pod events
       |
       v
Check container logs
       |
       v
Check resources and probes
       |
       v
Check Service and endpoints
       |
       v
Check DNS and Network Policy
       |
       v
Identify root cause
       |
       v
Apply and verify fix
```

### 7.1 Essential kubectl commands

Cluster information:

```bash
kubectl cluster-info
kubectl get nodes
kubectl describe node <node-name>
```

List resources:

```bash
kubectl get pods
kubectl get deployments
kubectl get replicasets
kubectl get services
kubectl get ingress
kubectl get namespaces
```

Namespace-specific resources:

```bash
kubectl get pods -n production
kubectl get all -n production
```

Detailed Pod information:

```bash
kubectl describe pod <pod-name>
```

Logs:

```bash
kubectl logs <pod-name>

kubectl logs <pod-name> -c <container-name>

kubectl logs <pod-name> --previous

kubectl logs -f <pod-name>
```

Execute commands inside a container:

```bash
kubectl exec -it <pod-name> -- sh
```

Port forwarding:

```bash
kubectl port-forward pod/<pod-name> 8080:8080
```

Resource usage:

```bash
kubectl top nodes
kubectl top pods
```

Events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Deployment troubleshooting:

```bash
kubectl rollout status deployment/payment-service

kubectl rollout history deployment/payment-service

kubectl rollout undo deployment/payment-service
```

Configuration:

```bash
kubectl get configmap
kubectl get secrets
kubectl describe configmap <name>
```

Use caution when printing Secret values in shared terminals or logs.

### 7.2 CrashLoopBackOff

**Meaning:**

A container repeatedly crashes after starting. Kubernetes waits progressively longer before attempting another restart.

Possible causes:
- Application startup exception.
- Invalid configuration.
- Database connection failure.
- Incorrect environment variables.
- Missing secrets.
- Port binding error.
- Failed liveness probe.
- Out-of-memory termination.

Troubleshooting:

```bash
kubectl get pods

kubectl describe pod <pod-name>

kubectl logs <pod-name>

kubectl logs <pod-name> --previous
```

For Spring Boot:
- Inspect startup stack traces.
- Verify database URL and credentials.
- Verify active Spring profile.
- Check JVM memory.
- Verify application port.
- Inspect probe configuration.

### 7.3 ImagePullBackOff

**Meaning:**

Kubernetes cannot pull the required container image.

Possible causes:
- Incorrect image name.
- Invalid image tag.
- Private registry authentication failure.
- Image does not exist.
- Registry connectivity problems.
- Rate limiting.

Troubleshooting:

```bash
kubectl describe pod <pod-name>
```

Check:
- Image name and tag.
- Registry URL.
- ImagePullSecrets.
- Registry credentials.
- Network access.

### 7.4 Pending Pods

**Meaning:**

A Pod has not been scheduled onto a worker node.

Possible causes:
- Insufficient CPU.
- Insufficient memory.
- Node selector mismatch.
- Node taints.
- Unavailable persistent storage.
- Unmet affinity constraints.
- Resource quota restrictions.

Troubleshooting:

```bash
kubectl describe pod <pod-name>

kubectl get nodes

kubectl describe node <node-name>

kubectl get events --sort-by=.metadata.creationTimestamp
```

Look for scheduler messages such as:

```text
Insufficient cpu
Insufficient memory
node(s) had untolerated taint
```

### 7.5 Failed Scheduling

The Scheduler cannot find a suitable node for a Pod.

Example:

A Pod requests 8 CPU cores, but no eligible node has enough allocatable CPU.

Possible fixes:
- Reduce resource requests after profiling.
- Add worker-node capacity.
- Adjust node affinity.
- Configure required tolerations.
- Review taints and node selectors.
- Correct storage constraints.

Do not blindly reduce requests. Resource requests should reflect realistic workload requirements.

### 7.6 Service Connectivity Problems

Scenario:

Order Service cannot call Payment Service.

Troubleshooting sequence:

```bash
kubectl get svc -n production

kubectl get pods -n production --show-labels

kubectl get endpoints payment-service -n production

kubectl get endpointslices -n production
```

Check:
1. Does the Service exist?
2. Does the Service selector match Pod labels?
3. Are the Pods Ready?
4. Are endpoints populated?
5. Is the Service port correct?
6. Does `targetPort` match the application listening port?
7. Is a Network Policy blocking traffic?
8. Is the application listening on the correct interface?

**Common mistake:**

The Service uses:

```yaml
port: 80
targetPort: 8080
```

But the Spring Boot application listens on port 9090.

The Service forwards traffic to the wrong container port.

### 7.7 DNS Resolution Problems

Scenario:

Payment Service cannot resolve:

```text
order-service.production.svc.cluster.local
```

Debug from an application Pod or a temporary diagnostic Pod:

```bash
kubectl exec -it <pod-name> -- sh
```

Inside the container:

```bash
nslookup order-service.production.svc.cluster.local
```

Or:

```bash
getent hosts order-service.production.svc.cluster.local
```

Check:
- Service name.
- Namespace.
- CoreDNS Pod status.
- Pod DNS configuration.
- Network Policies.
- Cluster DNS Service.
- DNS search domains.

Check CoreDNS:

```bash
kubectl get pods -n kube-system
kubectl logs -n kube-system deployment/coredns
```

### 7.8 Node Failures

Scenario:

A worker node becomes unavailable.

Possible impact:
- Pods running on the node become unavailable.
- New Pods may be scheduled elsewhere.
- Stateful workloads may need storage recovery or reattachment.
- Application capacity may decrease.

Troubleshooting:

```bash
kubectl get nodes

kubectl describe node <node-name>

kubectl get pods -A -o wide
```

Investigate:
- Node conditions.
- Kubelet status.
- Disk and memory pressure.
- Network connectivity.
- Container runtime health.
- Cloud instance health.

Kubernetes may replace failed Deployment Pods on healthy nodes if sufficient capacity and scheduling constraints permit.

### 7.9 Memory Pressure

Symptoms:
- Pods are evicted.
- Containers are OOMKilled.
- Node reports MemoryPressure.
- Application restarts increase.

Commands:

```bash
kubectl top nodes

kubectl top pods

kubectl describe node <node-name>

kubectl describe pod <pod-name>
```

For Java:
- Inspect heap usage.
- Review GC logs.
- Inspect heap dumps when appropriate.
- Monitor native memory and direct buffers.
- Check thread count and stack usage.
- Review container memory limit.

### 7.10 CPU Pressure

Symptoms:
- Increased API latency.
- Lower throughput.
- High CPU usage.
- CPU throttling.
- Scheduling delays.

Commands:

```bash
kubectl top nodes

kubectl top pods

kubectl describe pod <pod-name>
```

Investigate:
- CPU request and limit.
- Node allocatable CPU.
- Thread-pool sizes.
- Hot methods.
- Expensive serialization.
- Excessive retries.
- Inefficient database query processing.

### 7.11 Logs and Events

Logs help identify application-level failures.

Events help identify Kubernetes-level failures.

| Source | Useful for |
|---|---|
| Application logs | Exceptions, startup failures, business errors |
| Container logs | Container process output |
| Pod events | Scheduling, image pull, probes, eviction |
| Node events | Node pressure and lifecycle problems |
| Kubernetes component logs | Cluster-level issues |

Useful commands:

```bash
kubectl logs <pod-name>

kubectl describe pod <pod-name>

kubectl get events -A --sort-by=.metadata.creationTimestamp
```

For production observability, centralize logs and correlate them with metrics and distributed traces.

### 7.12 Common Kubernetes Failure Summary

| Problem | Likely cause | First diagnostic action |
|---|---|---|
| CrashLoopBackOff | Application repeatedly crashes | `kubectl logs --previous` |
| ImagePullBackOff | Image or registry issue | `kubectl describe pod` |
| Pending | Scheduling or storage issue | `kubectl describe pod` |
| OOMKilled | Memory limit exceeded | Inspect Pod status and memory |
| Service unreachable | Service, selector, port, or network issue | Check Service and endpoints |
| DNS failure | DNS configuration or CoreDNS issue | Test DNS from a Pod |
| Node NotReady | Node or kubelet issue | `kubectl describe node` |
| High latency | CPU, memory, network, or application issue | Metrics, logs, traces |
| Readiness failure | Application cannot serve traffic | Inspect probe and application health |

---

## 8. Spring Boot Application Deployment on Kubernetes

### 8.1 Production Architecture

```text
                    Users
                      |
                      v
              Cloud Load Balancer
                      |
                      v
                Ingress Controller
                      |
                      v
               Kubernetes Service
                      |
           +----------+----------+
           |          |          |
           v          v          v
         Pod 1      Pod 2      Pod 3
           |          |          |
           +----------+----------+
                      |
                Spring Boot
                 Application
                      |
            +---------+---------+
            |                   |
            v                   v
         Kafka              PostgreSQL
```

### 8.2 Example Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment-service
  template:
    metadata:
      labels:
        app: payment-service
    spec:
      containers:
        - name: payment-service
          image: company/payment-service:1.0.0

          ports:
            - containerPort: 8080

          env:
            - name: SPRING_PROFILES_ACTIVE
              value: production

          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "1"
              memory: "1Gi"

          startupProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            periodSeconds: 10
            failureThreshold: 15

          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5

          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
```

Spring Boot Actuator health groups should be configured appropriately for the application's Spring Boot version and dependencies.

### 8.3 Example Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-service
  namespace: production
spec:
  selector:
    app: payment-service
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

### 8.4 Deployment flow

```text
Developer pushes code
         |
         v
CI/CD pipeline
         |
         v
Build Spring Boot JAR
         |
         v
Build Docker Image
         |
         v
Push image to registry
         |
         v
Update Kubernetes Deployment
         |
         v
Scheduler selects node
         |
         v
Kubelet starts containers
         |
         v
Startup and readiness checks
         |
         v
Service routes traffic
```

### 8.5 Production considerations

For a production Spring Boot microservice:

- Run multiple replicas where appropriate.
- Configure CPU and memory requests.
- Set safe memory limits.
- Configure startup, readiness, and liveness probes.
- Use ConfigMaps for non-sensitive configuration.
- Use Secrets or external secret managers for credentials.
- Expose application traffic through Services and Ingress or Gateway API.
- Configure autoscaling based on actual workload behavior.
- Use centralized logging and metrics.
- Configure graceful shutdown.
- Use rolling updates and rollback procedures.
- Ensure database migrations are backward compatible.
- Use Pod Disruption Budgets for important workloads.
- Apply RBAC and Network Policies.
- Use image scanning and non-root containers.

---

## 9. Kubernetes vs Docker Compose vs Virtual Machines

| Feature | Virtual Machines | Docker Compose | Kubernetes |
|---|---|---|---|
| Unit | VM | Container | Pod/workload |
| Scheduling | Hypervisor | Usually one host | Cluster-wide |
| Scaling | Infrastructure-based | Mostly manual | Automated options |
| Self-healing | Depends on platform | Limited | Built-in controllers |
| Service discovery | External configuration | Compose networking | Kubernetes DNS and Services |
| Rolling deployments | Platform-dependent | Limited | Deployment strategies |
| Persistent storage | Virtual disks | Volumes | PV/PVC/StorageClass |
| Typical use | Infrastructure isolation | Local development/small deployments | Distributed production workloads |

---

## 10. Real-World SDE-2 Scenarios

### Scenario 1: Spring Boot application crashes after deployment

**Problem:** New application Pods enter CrashLoopBackOff.

**Investigation:**
1. Inspect Pod events.
2. Read current and previous container logs.
3. Verify environment variables and secrets.
4. Check database connectivity.
5. Inspect JVM memory configuration.
6. Review startup and liveness probes.

**Possible root cause:** The liveness probe starts before the Spring Boot application has completed initialization.

**Solution:** Configure an appropriate startup probe and correct the health-check endpoint.

**Result:** Application gets sufficient startup time without unnecessary restarts.

### Scenario 2: API latency increases after scaling

**Problem:** HPA increases replicas, but API latency remains high.

**Investigation:**
1. Check CPU and memory.
2. Inspect CPU throttling.
3. Check database connection pool usage.
4. Inspect downstream API latency.
5. Check Kafka consumer lag if processing is asynchronous.
6. Review application thread pools.

**Possible root cause:** Every additional Pod creates a database connection pool, causing database connection exhaustion.

**Solution:** Tune connection pool sizes, database capacity, replica count, and concurrency limits together.

**Lesson:** Scaling application replicas does not automatically scale dependent services.

### Scenario 3: Pods are running, but Service requests fail

**Problem:** Payment Pods show Running, but Order Service cannot connect.

**Investigation:**
1. Check Pod readiness.
2. Inspect Service selector.
3. Check EndpointSlices.
4. Verify Service port and targetPort.
5. Test DNS.
6. Inspect Network Policies.

**Possible root cause:** Service selector does not match the Pod labels.

**Solution:** Correct the selector and verify that endpoints are populated.

### Scenario 4: Production Pod gets OOMKilled

**Problem:** A Java application container restarts repeatedly.

**Investigation:**
1. Inspect `kubectl describe pod`.
2. Check container memory usage.
3. Review heap and GC metrics.
4. Inspect heap dumps if available.
5. Examine native memory and thread counts.
6. Review recent traffic and deployment changes.

**Possible root causes:**
- Unbounded cache.
- Memory leak.
- Excessive concurrency.
- Heap configuration leaves insufficient memory for native allocations.

**Solution:** Fix the memory behavior, configure appropriate JVM sizing, and adjust requests and limits based on measured usage.

### Scenario 5: New release causes production errors

**Problem:** A rolling deployment introduces HTTP 500 errors.

**Investigation:**
1. Check rollout status.
2. Inspect new Pod logs.
3. Compare old and new application versions.
4. Check readiness probe behavior.
5. Review database and API compatibility.

**Solution:**

```bash
kubectl rollout undo deployment/payment-service
```

Then investigate the issue and deploy a corrected version.

**Lesson:** A rollback is a recovery mechanism, not a substitute for backward-compatible releases and database migration planning.

### Scenario 6: Worker node becomes unavailable

**Problem:** Several application Pods become unavailable after a node failure.

**Investigation:**
1. Check node status.
2. Identify affected Pods.
3. Inspect cluster capacity.
4. Check Pod scheduling constraints.
5. Check storage attachment requirements.
6. Verify application replicas on healthy nodes.

**Solution:** Restore node capacity or replace the failed node, then verify that controllers recreate required workloads.

**Lesson:** High availability requires multiple replicas, suitable topology distribution, sufficient spare capacity, and resilient dependencies.

---

## 11. Kubernetes Security Best Practices

1. Use RBAC with least privilege.
2. Avoid running containers as root.
3. Use read-only root filesystems where practical.
4. Drop unnecessary Linux capabilities.
5. Use image scanning and trusted registries.
6. Store credentials in Secrets or external secret managers.
7. Enable encryption at rest for sensitive cluster data.
8. Apply Network Policies.
9. Restrict privileged containers and host access.
10. Use resource quotas and LimitRanges.
11. Separate environments with namespaces and access controls.
12. Keep Kubernetes components and images patched.
13. Avoid embedding credentials in Docker images.
14. Use service accounts with only required permissions.
15. Audit privileged operations and sensitive resource access.

---

## 12. Important Kubernetes Comparisons

### Pod vs Container

| Pod | Container |
|---|---|
| Kubernetes deployable unit | Runtime execution unit |
| Can contain multiple containers | Runs an application process |
| Has a shared network namespace | Shares Pod network when inside a Pod |
| Can mount shared volumes | Uses configured mounts |

### Deployment vs StatefulSet

| Deployment | StatefulSet |
|---|---|
| Primarily stateless workloads | Stateful workloads |
| Replaceable Pod identities | Stable Pod identities |
| Pods generally interchangeable | Pods have ordered identities |
| Storage is not automatically tied to stable Pod identity | Supports stable PVC associations |

### Service vs Ingress

| Service | Ingress |
|---|---|
| Provides stable access to Pods | Defines HTTP/HTTPS routing |
| ClusterIP, NodePort, LoadBalancer | Host and path routing |
| Works at Service networking level | Requires an Ingress Controller |
| Used for internal and external exposure | Commonly used for external web access |

### ConfigMap vs Secret

| ConfigMap | Secret |
|---|---|
| Non-sensitive configuration | Sensitive configuration |
| Not designed for credentials | Designed to hold sensitive values |
| Plain configuration data | Encoded data by default |
| Can be mounted or injected | Can be mounted or injected |

### Liveness vs Readiness

| Liveness | Readiness |
|---|---|
| Determines whether restart is needed | Determines whether traffic is allowed |
| Failure can restart container | Failure removes Pod from eligible endpoints |
| Detects unhealthy application state | Detects inability to serve requests |

---

## 13. Common Kubernetes Interview Questions and Answers

**Q1. What is Kubernetes?**

Kubernetes is a container orchestration platform that automates deployment, scaling, scheduling, networking, and recovery of containerized applications.

**Q2. What is the difference between Control Plane and Worker Node?**

The Control Plane manages the cluster's desired state and scheduling decisions. Worker Nodes run the actual application Pods.

**Q3. What is etcd?**

etcd is a distributed, strongly consistent key-value store that persists Kubernetes cluster state.

**Q4. What is the role of the API Server?**

It is the central interface through which Kubernetes components and users interact with cluster resources.

**Q5. What is the difference between Scheduler and Controller Manager?**

The Scheduler chooses a suitable node for a Pod. Controllers continuously reconcile actual state with desired state.

**Q6. What is a Pod?**

A Pod is the smallest deployable Kubernetes unit. It contains one or more containers sharing networking and potentially storage.

**Q7. Why do we use Deployments?**

Deployments manage stateless application replicas and support rolling updates, rollbacks, and desired replica management.

**Q8. When do we use StatefulSets?**

When applications need stable identities, ordered lifecycle behavior, or persistent storage associations.

**Q9. What is the difference between Deployment and ReplicaSet?**

A ReplicaSet maintains a specified number of Pod replicas. A Deployment manages ReplicaSets and provides application rollout and rollback capabilities.

**Q10. What is a DaemonSet?**

A DaemonSet ensures that a Pod runs on each eligible worker node, such as a monitoring or logging agent.

**Q11. What is a Kubernetes Service?**

A Service provides a stable network endpoint and routes traffic to eligible Pods.

**Q12. What is the difference between ClusterIP, NodePort, and LoadBalancer?**

ClusterIP exposes a Service internally, NodePort exposes it through a port on nodes, and LoadBalancer integrates with an external load balancer.

**Q13. What is Ingress?**

Ingress is an API resource that defines external HTTP/HTTPS routing rules to Kubernetes Services. An Ingress Controller implements those rules.

**Q14. What is the difference between ConfigMap and Secret?**

ConfigMap stores non-sensitive configuration. Secret is intended for sensitive data, but requires appropriate access control and encryption configuration.

**Q15. What is a PVC?**

A Persistent Volume Claim is a request for persistent storage. Kubernetes binds it to a compatible Persistent Volume or dynamically provisions one through a StorageClass.

**Q16. What is HPA?**

Horizontal Pod Autoscaler adjusts the number of Pod replicas based on configured metrics.

**Q17. What is the difference between HPA and Cluster Autoscaler?**

HPA adjusts application Pod replicas. Cluster Autoscaler adjusts the number of worker nodes to provide cluster capacity.

**Q18. What happens when a liveness probe fails?**

After the configured failure threshold is reached, Kubernetes restarts the affected container.

**Q19. What happens when a readiness probe fails?**

The Pod is marked not ready and is removed from eligible Service endpoints. The container is not restarted solely because readiness fails.

**Q20. What is OOMKilled?**

It indicates that a process was terminated due to an out-of-memory condition, commonly because the container exceeded its memory limit.

**Q21. What is CrashLoopBackOff?**

It indicates that a container repeatedly fails and Kubernetes is progressively delaying restart attempts.

**Q22. How do you troubleshoot a Pending Pod?**

Run `kubectl describe pod` and inspect scheduling events for insufficient resources, taints, affinity constraints, storage issues, and quota restrictions.

**Q23. How do you troubleshoot a Service that is unreachable?**

Check Service existence, selectors, Pod readiness, EndpointSlices, ports, DNS, Network Policies, and application listening configuration.

**Q24. What is a Pod Disruption Budget?**

A PDB limits supported voluntary disruptions to help maintain application availability during operations such as node draining.

**Q25. Does Kubernetes guarantee zero downtime during deployments?**

No. It provides rolling deployment mechanisms, but actual availability depends on replica count, readiness probes, capacity, application behavior, and dependency compatibility.

**Q26. Does Kubernetes automatically recover application data after a Pod restart?**

Not necessarily. Persistent storage can preserve data across Pod replacement, but database backups, replication, and recovery must be designed separately.

---

## 14. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Kubernetes | Container orchestration |
| Control Plane | Cluster management |
| API Server | Central API interface |
| Scheduler | Selects worker node |
| Controller Manager | Reconciles desired state |
| etcd | Cluster state storage |
| Kubelet | Manages assigned Pods on a node |
| Kube-proxy | Implements Service networking in common configurations |
| Container Runtime | Runs containers |
| Pod | Smallest deployable unit |
| ReplicaSet | Maintains Pod replicas |
| Deployment | Manages stateless rollouts |
| StatefulSet | Stable identities and storage associations |
| DaemonSet | Pod on every eligible node |
| Job | Run-to-completion task |
| CronJob | Scheduled Job |
| ClusterIP | Internal Service |
| NodePort | Node-level port exposure |
| LoadBalancer | External load balancer |
| Ingress | HTTP routing rules |
| ConfigMap | Non-sensitive configuration |
| Secret | Sensitive configuration |
| Namespace | Logical resource separation |
| Network Policy | Pod traffic restrictions |
| PV | Persistent storage resource |
| PVC | Storage request |
| StorageClass | Storage provisioning configuration |
| HPA | Scale Pod count |
| VPA | Adjust resource requests |
| Cluster Autoscaler | Scale worker nodes |
| Liveness | Restart unhealthy container |
| Readiness | Control traffic eligibility |
| Startup | Protect slow startup |
| Requests | Scheduling and resource reservation |
| Limits | Maximum resource usage |
| CPU throttling | CPU usage constrained by limit |
| OOMKilled | Process killed due to memory exhaustion |
| PDB | Limit voluntary disruptions |
| CrashLoopBackOff | Repeated container crashes |
| ImagePullBackOff | Image cannot be pulled |
| Pending | Pod not yet scheduled or initialized |

---

## 15. SDE-2 Kubernetes Interview Preparation Checklist

### Architecture
- [ ] Explain Kubernetes architecture.
- [ ] Explain API Server, Scheduler, Controller Manager, and etcd.
- [ ] Explain Kubelet, Kube-proxy, and container runtime.
- [ ] Explain desired state and reconciliation loops.

### Workloads
- [ ] Explain Pod, ReplicaSet, and Deployment.
- [ ] Compare Deployment and StatefulSet.
- [ ] Explain DaemonSet, Job, and CronJob.
- [ ] Understand Pod lifecycle and restart behavior.

### Networking and configuration
- [ ] Explain ClusterIP, NodePort, and LoadBalancer.
- [ ] Explain Ingress and Ingress Controller.
- [ ] Understand Service selectors and EndpointSlices.
- [ ] Explain ConfigMaps, Secrets, and Namespaces.
- [ ] Understand Kubernetes DNS and Network Policies.

### Storage
- [ ] Explain PV, PVC, and StorageClass.
- [ ] Understand dynamic provisioning.
- [ ] Understand StatefulSet storage associations.
- [ ] Explain storage access modes and recovery limitations.

### Scaling and reliability
- [ ] Compare HPA, VPA, and Cluster Autoscaler.
- [ ] Explain startup, readiness, and liveness probes.
- [ ] Understand CPU requests, limits, and throttling.
- [ ] Understand memory limits and OOMKilled.
- [ ] Explain eviction and node pressure.
- [ ] Explain rolling deployments and rollbacks.
- [ ] Understand Pod Disruption Budgets.

### Troubleshooting
- [ ] Troubleshoot CrashLoopBackOff.
- [ ] Troubleshoot ImagePullBackOff.
- [ ] Debug Pending Pods and failed scheduling.
- [ ] Debug Service connectivity and DNS.
- [ ] Investigate node failures.
- [ ] Analyze CPU and memory pressure.
- [ ] Use `kubectl logs`, `describe`, `exec`, `get events`, and `top`.

### Practical SDE-2 expectation

You should be able to explain this end-to-end scenario without memorizing commands:

**"A Spring Boot microservice is deployed on Kubernetes. Traffic increases, latency rises, Pods restart, and some requests fail. How would you investigate and resolve it?"**

A strong answer should cover:
1. Inspect Deployment, Pod status, and events.
2. Check application logs and previous container logs.
3. Inspect CPU, memory, throttling, and OOM events.
4. Verify startup, readiness, and liveness probes.
5. Check HPA behavior and node capacity.
6. Inspect Service selectors, EndpointSlices, DNS, and Network Policies.
7. Check downstream database, Kafka, and API dependencies.
8. Identify the actual bottleneck before scaling.
9. Apply the fix and validate latency, error rate, and recovery.
10. Document the root cause and add monitoring or preventive controls.

**Final interview takeaway:** Kubernetes is not just a platform for running Docker containers. It is a declarative orchestration system. For an SDE-2 engineer, the key is understanding how application deployments, scheduling, networking, storage, resource management, health checks, and failure recovery work together in production.


# 16.4 CI/CD Engineering

## 1. CI/CD Fundamentals

CI/CD is a set of engineering practices and automation processes used to build, test, package, and deploy software reliably.

It reduces manual deployment work, catches defects early, and enables frequent, controlled software releases.

### 1.1 Continuous Integration (CI)

Continuous Integration means developers frequently integrate their code changes into a shared repository.

Whenever code is pushed or a Pull Request is created, an automated pipeline runs.

Typical CI activities:
- Compile source code.
- Resolve dependencies.
- Run unit tests.
- Run integration tests.
- Perform static code analysis.
- Check code quality and security.
- Build application artifacts.
- Publish build results.

Example:

A developer pushes Java code to GitHub.

```text
Developer pushes code
        |
        v
Git repository
        |
        v
CI pipeline triggered
        |
        v
Compile Java application
        |
        v
Run JUnit tests
        |
        v
Run SonarQube analysis
        |
        v
Build JAR
        |
        v
Publish artifact
```

**Benefits:**
- Detect integration problems early.
- Reduce merge conflicts.
- Improve code quality.
- Provide fast feedback.
- Prevent broken code from reaching later stages.

### 1.2 Continuous Delivery

Continuous Delivery means every successfully validated change is prepared for release.

The application can be deployed to production at any time, but production deployment generally requires a deliberate approval or release decision.

Example:

```text
Code Push
   |
   v
Build
   |
   v
Automated Tests
   |
   v
Security and Quality Checks
   |
   v
Package Artifact
   |
   v
Deploy to Staging
   |
   v
Production Approval
   |
   v
Production Deployment
```

The production release may be triggered manually.

### 1.3 Continuous Deployment

Continuous Deployment automatically releases every change that successfully passes the required pipeline checks into production.

Example:

```text
Code Push
   |
   v
Build
   |
   v
Automated Tests
   |
   v
Security Checks
   |
   v
Deploy to Production
   |
   v
Monitor Application
```

No manual production approval is required in the normal successful path.

### 1.4 CI vs Continuous Delivery vs Continuous Deployment

| Practice | Meaning | Production deployment |
|---|---|---|
| Continuous Integration | Integrate and validate code frequently | Not necessarily |
| Continuous Delivery | Keep changes ready for release | Usually requires approval or release action |
| Continuous Deployment | Automatically release validated changes | Automatic |

**Interview answer:**

CI focuses on frequently integrating and validating code. Continuous Delivery ensures that validated code is always ready for production release. Continuous Deployment goes one step further by automatically deploying every successful change to production.

---

## 2. Git Workflow and Branching Strategies

Git is a distributed version control system used to track source-code changes and coordinate development.

A Git workflow defines how developers create branches, commit code, collaborate, review changes, and merge code.

### 2.1 Basic Git Workflow

```text
Developer
    |
    v
Create Feature Branch
    |
    v
Write Code
    |
    v
Commit Changes
    |
    v
Push to Remote Repository
    |
    v
Create Pull Request
    |
    v
Code Review
    |
    v
CI Pipeline
    |
    v
Merge into Main Branch
```

Common commands:

```bash
git clone <repository-url>

git checkout -b feature/payment-api

git status

git add .

git commit -m "Add payment API"

git push origin feature/payment-api

git pull origin main

git merge main

git log --oneline
```

Modern Git also supports:

```bash
git switch -c feature/payment-api
git switch main
```

### 2.2 Feature Branches

A feature branch is a separate branch created to implement a specific feature or bug fix.

Example:

```text
main
 |
 +-- feature/payment-api
 |
 +-- feature/user-authentication
 |
 +-- bugfix/payment-timeout
```

Workflow:
1. Developer creates a feature branch.
2. Implements the feature.
3. Adds tests.
4. Pushes changes.
5. Creates a Pull Request.
6. Reviewers inspect the changes.
7. CI pipeline validates the code.
8. Changes are merged into the main branch.

Benefits:
- Isolates development work.
- Reduces interference between developers.
- Supports code review.
- Enables automated validation before merging.

**Best practice:** Keep feature branches short-lived. Long-running branches create merge conflicts and integration risks.

### 2.3 GitFlow

GitFlow is a branching model that uses dedicated branches for development, releases, and production fixes.

Typical branches:

| Branch | Purpose |
|---|---|
| `main` | Production-ready code |
| `develop` | Integration branch for ongoing development |
| `feature/*` | New features |
| `release/*` | Release preparation |
| `hotfix/*` | Urgent production fixes |

Architecture:

```text
main
 |
 +---------------------------+
 |                           |
release/1.0               hotfix/1.0.1
 |
develop
 |
 +-- feature/payment
 |
 +-- feature/auth
```

Workflow:
1. Developers create feature branches from `develop`.
2. Features merge into `develop`.
3. A release branch is created when the release is ready.
4. Release fixes are applied.
5. Release is merged into `main` and back into `develop`.
6. Hotfix branches are created from `main` for urgent production corrections.

Advantages:
- Clear release management.
- Useful for scheduled releases.
- Separates production fixes from regular development.

Disadvantages:
- More branches to maintain.
- More merge complexity.
- Can slow down continuous integration if branches live too long.

### 2.4 Trunk-Based Development

Trunk-Based Development is a branching strategy where developers integrate small changes into a shared main branch frequently.

Developers may:
- Commit directly to the trunk in controlled environments.
- Use very short-lived feature branches.
- Merge small Pull Requests frequently.
- Use feature flags for incomplete functionality.

Architecture:

```text
Developer A ----\
                 \
Developer B ------> main/trunk
                 /
Developer C ----/
```

Advantages:
- Frequent integration.
- Fewer merge conflicts.
- Faster feedback.
- Supports Continuous Delivery and Deployment.
- Encourages small, incremental changes.

Disadvantages:
- Requires reliable automated testing.
- Requires disciplined code reviews.
- Incomplete features must be safely isolated.

### 2.5 GitFlow vs Trunk-Based Development

| Feature | GitFlow | Trunk-Based |
|---|---|---|
| Branches | Multiple long-lived branches | One primary long-lived branch |
| Integration | Often less frequent | Very frequent |
| Release process | Release branches | Usually release from trunk |
| Merge complexity | Can be higher | Usually lower |
| Feature isolation | Feature branches | Short-lived branches and flags |
| Best suited for | Scheduled release workflows | Continuous delivery workflows |

**SDE-2 interview point:** The branching strategy should support the team's release frequency and risk profile. Trunk-based development is common in teams targeting frequent releases, but it requires strong CI checks and disciplined engineering.

### 2.6 Pull Requests (PRs)

A Pull Request is a request to merge changes from one branch into another.

A PR provides a place for:
- Code review.
- Discussion.
- Automated CI checks.
- Security and quality validation.
- Approval before merging.

Typical PR checks:
- Compilation succeeds.
- Unit tests pass.
- Integration tests pass.
- SonarQube quality gate passes.
- No prohibited secrets are detected.
- Required reviewers approve.

### 2.7 Code Review

Code review is the process of examining another developer's changes before merging them.

Review checklist:

**Correctness**
- Does the implementation solve the requirement?
- Are edge cases handled?
- Are exceptions handled properly?

**Design**
- Is responsibility separated correctly?
- Is the implementation maintainable?
- Are unnecessary abstractions avoided?

**Performance**
- Are database queries efficient?
- Are unnecessary loops or allocations introduced?
- Are external calls appropriately controlled?

**Security**
- Is user input validated?
- Are credentials protected?
- Are authorization checks correct?
- Is sensitive data excluded from logs?

**Testing**
- Are unit tests included?
- Are failure scenarios covered?
- Are integration tests necessary?

Example:

A developer adds a Spring Boot payment endpoint.

During review, another developer notices that the endpoint accepts duplicate payment requests without idempotency protection.

The reviewer requests an idempotency mechanism before approving the PR.

---

## 3. Build Pipelines

A build pipeline automates the process of converting source code into a deployable artifact.

### 3.1 Typical Java/Spring Boot Build Pipeline

```text
Git Push
   |
   v
Checkout Source Code
   |
   v
Install / Resolve Dependencies
   |
   v
Compile Java
   |
   v
Run Unit Tests
   |
   v
Run Integration Tests
   |
   v
Static Code Analysis
   |
   v
Security and Dependency Scan
   |
   v
Package Spring Boot JAR
   |
   v
Publish Artifact
```

### 3.2 Build Tools

Common Java build tools:

- Maven.
- Gradle.

Maven commands:

```bash
mvn clean
mvn compile
mvn test
mvn verify
mvn package
```

Common lifecycle phases:
- `validate`: Validate project configuration.
- `compile`: Compile source code.
- `test`: Run unit tests.
- `package`: Create the package, such as a JAR.
- `verify`: Run additional checks and verification.
- `install`: Install the artifact in the local Maven repository.
- `deploy`: Publish the artifact to a configured remote Maven repository.

Example:

```bash
mvn clean verify
```

Gradle commands:

```bash
./gradlew clean
./gradlew test
./gradlew build
```

### 3.3 Automated Testing

Automated tests verify application behavior without requiring manual execution for every release.

Testing stages:

| Test type | Purpose | Example |
|---|---|---|
| Unit testing | Test individual methods/classes | JUnit + Mockito |
| Integration testing | Test component interactions | Spring Boot + Testcontainers |
| API testing | Validate REST endpoints | REST Assured |
| Contract testing | Validate service contracts | Pact |
| UI testing | Validate frontend behavior | Playwright |
| Performance testing | Measure throughput and latency | JMeter |
| Security testing | Identify vulnerabilities | SAST, DAST, dependency scanning |

Example Spring Boot unit test:

```java
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {

    @Mock
    private PaymentRepository repository;

    @InjectMocks
    private PaymentService service;

    @Test
    void shouldReturnPayment() {
        Payment payment = new Payment();
        payment.setId(100L);

        when(repository.findById(100L))
            .thenReturn(Optional.of(payment));

        Payment result = service.getPayment(100L);

        assertEquals(100L, result.getId());
    }
}
```

### 3.4 Static Code Analysis

Static code analysis examines source code without executing the application.

It identifies:
- Code smells.
- Potential bugs.
- Security vulnerabilities.
- Duplicated code.
- Maintainability problems.
- Complexity issues.

Common tool:

**SonarQube**

Example pipeline:

```text
Source Code
    |
    v
SonarQube Scanner
    |
    v
Code Analysis
    |
    v
Quality Gate
    |
    +-- Pass --> Continue Pipeline
    |
    +-- Fail --> Stop Pipeline
```

### 3.5 SonarQube Quality Gate

A Quality Gate defines conditions that code must satisfy before progressing.

Possible conditions:
- New code coverage threshold.
- No new critical vulnerabilities.
- No new blocker bugs.
- Duplication below a configured threshold.
- Reliability and maintainability ratings.

Example:

A team requires adequate test coverage on new code and zero newly introduced critical security issues.

If the Quality Gate fails, the pipeline stops.

**Important:** SonarQube coverage depends on test reports being generated and imported correctly. SonarQube does not automatically execute all tests itself.

---

## 4. Artifact Management

### 4.1 What is a Build Artifact?

A build artifact is the output generated by the build process.

Examples:
- Java JAR.
- WAR file.
- Docker image.
- Frontend build bundle.
- Helm chart.
- Deployment package.

Example:

```text
Source Code
    |
    v
Maven Build
    |
    v
payment-service-1.0.0.jar
```

### 4.2 Artifact Repository

An artifact repository stores and manages build outputs so they can be reused across environments.

Common tools:
- Nexus Repository.
- JFrog Artifactory.
- GitHub Packages.
- GitLab Package Registry.
- Cloud container registries such as Amazon ECR.

Benefits:
- Centralized artifact storage.
- Version management.
- Dependency caching.
- Access control.
- Artifact traceability.
- Reproducible deployments.

### 4.3 Nexus Repository

Nexus Repository is a repository manager used to store software artifacts and dependencies.

Common use cases:
- Store Maven artifacts.
- Proxy external Maven repositories.
- Cache dependencies.
- Host internal libraries.
- Manage artifact versions.

Example:

```text
Developer
   |
   v
Maven Build
   |
   v
Nexus Repository
   |
   +-- payment-service-1.0.0.jar
   |
   +-- common-library-2.0.0.jar
```

### 4.4 JFrog Artifactory

JFrog Artifactory is an artifact management platform that supports storing, managing, and distributing software packages.

Common capabilities:
- Maven repository management.
- Docker image storage.
- Generic artifact storage.
- Build information and traceability.
- Integration with CI/CD tools.
- Repository access controls.

### 4.5 Nexus vs Artifactory

| Feature | Nexus | JFrog Artifactory |
|---|---|---|
| Artifact management | Yes | Yes |
| Maven repositories | Yes | Yes |
| Docker image repositories | Yes | Yes |
| Dependency proxying | Yes | Yes |
| Build traceability | Supported capabilities | Extensive build metadata capabilities |
| Ecosystem | Sonatype | JFrog |

Both can serve as centralized artifact repositories. The choice depends on organizational needs, integrations, licensing, and ecosystem.

### 4.6 Artifact Versioning

Every build should have an identifiable version.

Examples:

```text
payment-service:1.0.0
payment-service:1.0.1
payment-service:1.1.0
```

Semantic versioning:

```text
MAJOR.MINOR.PATCH
```

- MAJOR: Breaking changes.
- MINOR: Backward-compatible functionality.
- PATCH: Backward-compatible fixes.

In CI/CD, avoid relying exclusively on mutable tags such as `latest`.

Prefer immutable version identifiers, build numbers, or image digests.

### 4.7 Docker Image Publishing

After building the application, CI/CD can package it into a Docker image.

Example Dockerfile:

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/payment-service.jar app.jar

USER 10001

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build:

```bash
docker build -t payment-service:1.0.0 .
```

Tag:

```bash
docker tag payment-service:1.0.0 \
  registry.example.com/payment-service:1.0.0
```

Push:

```bash
docker push registry.example.com/payment-service:1.0.0
```

Typical pipeline:

```text
Build JAR
   |
   v
Build Docker Image
   |
   v
Scan Image
   |
   v
Tag Image
   |
   v
Push to Registry
   |
   v
Deploy to Kubernetes
```

### 4.8 Artifact Immutability

An immutable artifact should not be modified after it is published.

Example:

Build image:

```text
payment-service:build-105
```

The same image should be promoted through:
- Development.
- QA.
- Staging.
- Production.

Do not rebuild a different image for every environment if the intention is to deploy the same tested application artifact.

Instead, inject environment-specific configuration during deployment.

Benefits:
- Consistent releases.
- Better traceability.
- Easier rollback.
- Reduced environment differences.
- More reliable incident investigation.

**Important:** Image digests provide a content-based identity for the exact image. They are stronger deployment references than mutable tags.

---

## 5. Deployment Pipelines and Environment Management

### 5.1 Deployment Pipeline

A deployment pipeline automates moving a validated artifact through different environments.

Typical flow:

```text
              CI Pipeline
                  |
                  v
             Build Artifact
                  |
                  v
            Publish Artifact
                  |
                  v
              Development
                  |
                  v
                   QA
                  |
                  v
                Staging
                  |
                  v
           Approval Gate
                  |
                  v
              Production
                  |
                  v
           Health Monitoring
```

### 5.2 Environment Management

Applications commonly have separate environments.

| Environment | Purpose |
|---|---|
| Development | Developer testing and integration |
| QA | Functional and integration testing |
| Staging | Production-like validation |
| Production | Real customer traffic |

Each environment can have different:
- Database endpoints.
- Kafka brokers.
- Credentials.
- Resource sizes.
- Feature flags.
- External API endpoints.
- Monitoring configuration.

### 5.3 Configuration Separation

Avoid hardcoding environment-specific configuration in source code or Docker images.

Spring Boot example:

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

Environment variables can provide values:

```bash
DB_URL=jdbc:postgresql://db-host:5432/payments
DB_USERNAME=payment_user
DB_PASSWORD=<injected-secret>
```

In Kubernetes:
- ConfigMaps can hold non-sensitive configuration.
- Secrets or external secret systems can provide sensitive values.

### 5.4 Approval Gates

An approval gate prevents deployment from progressing until required conditions are satisfied.

Common approval points:
- QA approval.
- Security approval.
- Change-management approval.
- Production release approval.
- Business owner approval.

Example:

```text
Staging Deployment
       |
       v
Automated Smoke Tests
       |
       v
Manual Production Approval
       |
       v
Production Deployment
```

Approval gates are especially useful in regulated enterprise environments.

### 5.5 Release Management

Release management controls how software versions are prepared and delivered.

Important concepts:
- Release versioning.
- Release notes.
- Deployment scheduling.
- Change approvals.
- Database migrations.
- Rollback plans.
- Release monitoring.
- Incident communication.

A release should be traceable to:
- Source commit.
- Build number.
- Artifact version.
- Docker image digest.
- Test results.
- Deployment environment.
- Approval history.

### 5.6 Build Pipeline vs Deployment Pipeline

| Build pipeline | Deployment pipeline |
|---|---|
| Converts source into artifacts | Deploys artifacts into environments |
| Compiles and tests code | Performs deployment operations |
| Runs static analysis | Runs smoke and deployment tests |
| Packages JAR/image | Updates infrastructure or application |
| Publishes artifacts | Promotes artifact across environments |

---

## 6. Deployment Strategies

A deployment strategy defines how a new application version replaces an existing version.

The right strategy depends on:
- Downtime tolerance.
- Infrastructure cost.
- Application architecture.
- Traffic volume.
- Release risk.
- Database compatibility.
- Rollback requirements.

### 6.1 Rolling Deployment

A rolling deployment gradually replaces old application instances with new ones.

Example:

```text
Initial:
V1   V1   V1

During rollout:
V2   V1   V1

Next:
V2   V2   V1

Final:
V2   V2   V2
```

Advantages:
- Gradual rollout.
- No need for a complete duplicate environment.
- Supports controlled replacement.

Disadvantages:
- Old and new versions coexist temporarily.
- Requires backward-compatible APIs and database changes.
- Rollback can require another rollout.

Kubernetes example:

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

### 6.2 Blue-Green Deployment

Blue-Green deployment maintains two application environments:

- Blue: Current production version.
- Green: New application version.

Workflow:

```text
                 Load Balancer
                       |
                       v
                 Blue Environment
                    Version 1
                       |
                  Current Traffic

Green Environment
    Version 2
       |
   Test Green
       |
   Switch Traffic
       |
       v
Green becomes production
```

After validation, traffic is switched from Blue to Green.

Advantages:
- Fast traffic switching.
- Easy application rollback by switching back.
- New version can be tested before receiving production traffic.

Disadvantages:
- Requires additional infrastructure.
- Both environments may need to coexist.
- Database compatibility must be handled.
- Stateful workloads make switching more complex.

### 6.3 Canary Deployment

Canary deployment releases a new version to a small percentage of production traffic first.

Example:

```text
Total Traffic = 100%

Version 1 = 95%
Version 2 = 5%
```

If metrics are healthy, gradually increase the new version's traffic.

```text
5% -> 10% -> 25% -> 50% -> 100%
```

Monitor:
- Error rate.
- Request latency.
- CPU and memory.
- Business transaction failures.
- Downstream dependency health.

Advantages:
- Limits the impact of defects.
- Uses real production traffic.
- Supports progressive validation.

Disadvantages:
- Requires traffic splitting.
- Requires good observability.
- Can be complicated when sessions or data formats are incompatible.

### 6.4 Recreate Deployment

Recreate deployment stops the old application version before starting the new version.

Workflow:

```text
Old Version Running
        |
        v
Stop Old Version
        |
        v
Deploy New Version
        |
        v
New Version Running
```

Advantages:
- Simple.
- Avoids old and new versions running simultaneously.

Disadvantages:
- Causes downtime.
- Not suitable for applications requiring continuous availability.

Use cases:
- Development environments.
- Applications that cannot safely run two versions simultaneously.
- Maintenance releases with accepted downtime.

### 6.5 Deployment Strategy Comparison

| Strategy | Downtime | Infrastructure | Rollback |
|---|---|---|---|
| Rolling | Usually avoidable | Moderate | Usually another rollout |
| Blue-Green | Usually minimal during traffic switch | Higher | Switch traffic back |
| Canary | Usually avoidable | Moderate to higher | Reduce or stop new-version traffic |
| Recreate | Expected | Lower | Redeploy old version |

No strategy guarantees zero downtime automatically. Health checks, capacity, load balancing, and dependency compatibility determine actual availability.

### 6.6 Feature Flags

Feature flags allow teams to enable or disable functionality without deploying new code.

Example:

A new payment workflow is deployed but initially disabled.

```java
if (featureFlagService.isEnabled("new-payment-flow")) {
    return newPaymentService.process(request);
}

return legacyPaymentService.process(request);
```

Feature flags can support:
- Gradual feature releases.
- Internal testing.
- User-based rollout.
- Emergency feature disabling.
- A/B experiments.

Advantages:
- Separates deployment from feature release.
- Reduces release risk.
- Supports progressive delivery.

Risks:
- Unused flags create technical debt.
- Poorly managed flags create complex conditional logic.
- Flag configuration requires access control and auditability.

### 6.7 Progressive Delivery

Progressive Delivery combines controlled release strategies with automated analysis and feedback.

It can include:
- Canary deployments.
- Blue-Green deployments.
- Feature flags.
- Automated metric evaluation.
- Gradual traffic shifting.
- Automatic rollback.

Example:

```text
Deploy Version 2
       |
       v
Send 5% Traffic
       |
       v
Evaluate Error Rate
       |
       +---- Healthy ----> Increase Traffic
       |
       +---- Unhealthy --> Stop / Roll Back
```

Tools such as Argo Rollouts and Flagger can help implement progressive delivery with Kubernetes.

### 6.8 Rollback Strategy

Rollback means returning to a previously known-good application version or configuration.

Possible rollback mechanisms:
- Kubernetes Deployment rollback.
- Blue-Green traffic switch.
- Canary traffic reduction.
- Previous container image redeployment.
- Feature flag disablement.

A strong rollback plan should identify:
1. Which version is known to be stable?
2. Which deployment artifact should be restored?
3. How will traffic be redirected?
4. What happens to in-flight requests?
5. Are database changes backward compatible?
6. How will recovery be verified?

**Important:** Application rollback does not necessarily roll back database schema changes or external side effects.

Use backward-compatible database migration patterns such as expand-and-contract:

```text
Release 1:
Add new nullable column

Release 2:
Application supports old and new columns

Release 3:
Backfill data and switch reads/writes

Release 4:
Remove old column after compatibility is confirmed
```

### 6.9 Zero-Downtime Deployment

Zero-downtime deployment aims to keep the application available while a new version is released.

Common techniques:
- Multiple replicas.
- Rolling updates.
- Readiness probes.
- Load balancers.
- Backward-compatible APIs.
- Graceful shutdown.
- Connection draining.
- Database migration compatibility.
- Sufficient spare capacity.

Example:

Three Spring Boot replicas are running. Kubernetes creates a new Pod, waits until readiness succeeds, and then makes it eligible for traffic before terminating an old Pod.

However, zero downtime cannot be guaranteed by the deployment strategy alone.

It also depends on:
- Database availability.
- External dependencies.
- Network stability.
- Application startup behavior.
- Session management.
- In-flight request handling.

### 6.10 Graceful Shutdown

Graceful shutdown allows an application to stop accepting new work and complete existing work before termination.

In Spring Boot, configure graceful shutdown where appropriate:

```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

In Kubernetes, configure an appropriate termination grace period and lifecycle behavior.

Important considerations:
- Stop receiving new traffic.
- Allow endpoint removal and connection draining.
- Complete in-flight requests.
- Stop background consumers safely.
- Commit or recover message processing correctly.
- Close database and other connections.

For Kafka consumers, graceful shutdown should avoid acknowledging work before it is safely processed.

---

## 7. CI/CD Tools

### 7.1 Jenkins

Jenkins is an automation server commonly used to implement CI/CD pipelines.

Capabilities:
- Build automation.
- Automated testing.
- Pipeline orchestration.
- Plugin ecosystem.
- Artifact publishing.
- Deployment automation.
- Integration with Git, Maven, Docker, Kubernetes, and SonarQube.

Architecture:

```text
Developer
    |
    v
Git Repository
    |
    v
Jenkins Controller
    |
    v
Build Agent
    |
    +-- Compile
    +-- Test
    +-- SonarQube
    +-- Build JAR
    +-- Build Docker Image
    +-- Publish Image
    +-- Deploy
```

Important components:
- Controller: Manages jobs, configuration, and scheduling.
- Agent: Executes pipeline steps.
- Pipeline: Defines automated workflow.
- Plugins: Integrate external systems.
- Credentials: Securely store pipeline credentials.

### 7.2 Jenkins Pipeline

A Jenkins Pipeline defines automation as code.

Example Jenkinsfile:

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven-3'
        jdk 'JDK-21'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t payment-service:${BUILD_NUMBER} .'
            }
        }
    }

    post {
        always {
            junit 'target/surefire-reports/*.xml'
        }
    }
}
```

This is a simplified example. A production pipeline should avoid running tests twice unnecessarily, securely authenticate with registries, publish versioned artifacts, scan images, and deploy through controlled mechanisms.

Important Jenkins concepts:
- Declarative Pipeline.
- Scripted Pipeline.
- Stages and steps.
- Agents.
- Environment variables.
- Credentials.
- Parameters.
- Shared Libraries.
- Post actions.
- Parallel execution.

### 7.3 GitHub Actions

GitHub Actions is an automation platform integrated with GitHub repositories.

It uses workflow YAML files stored under:

```text
.github/workflows/
```

Example:

```yaml
name: Java CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven

      - name: Build and Test
        run: mvn clean verify
```

Important concepts:
- Workflow: Complete automation definition.
- Event: Trigger such as push or pull request.
- Job: Group of steps executed on a runner.
- Step: Individual action or command.
- Runner: Machine that executes the job.
- Action: Reusable automation component.
- Secrets: Securely stored credentials.

### 7.4 GitLab CI/CD

GitLab CI/CD provides integrated pipeline automation within GitLab.

Pipeline configuration:

```text
.gitlab-ci.yml
```

Example:

```yaml
stages:
  - build
  - test
  - package

build:
  stage: build
  image: maven:3.9-eclipse-temurin-21
  script:
    - mvn clean compile

test:
  stage: test
  image: maven:3.9-eclipse-temurin-21
  script:
    - mvn test

package:
  stage: package
  image: maven:3.9-eclipse-temurin-21
  script:
    - mvn package -DskipTests
  artifacts:
    paths:
      - target/*.jar
```

Important concepts:
- Stages.
- Jobs.
- Runners.
- Artifacts.
- Cache.
- Variables.
- Environments.
- Deployment approvals.
- Protected branches and environments.

### 7.5 Jenkins vs GitHub Actions vs GitLab CI/CD

| Feature | Jenkins | GitHub Actions | GitLab CI/CD |
|---|---|---|---|
| Deployment model | Commonly self-hosted | Hosted or self-hosted runners | Hosted or self-managed runners |
| Pipeline definition | Jenkinsfile | YAML workflows | `.gitlab-ci.yml` |
| Integration | Broad plugin ecosystem | Strong GitHub integration | Strong GitLab integration |
| Extensibility | Plugins and shared libraries | Actions and reusable workflows | Components and templates |
| Administration | Often requires more operational management | Depends on runner model | Depends on deployment model |
| Typical use | Enterprise CI/CD | GitHub-centric development | GitLab-centric DevOps |

**Interview answer:**

All three tools automate CI/CD. Jenkins is highly extensible through plugins and is often self-managed. GitHub Actions integrates naturally with GitHub repositories. GitLab CI/CD provides source control and pipeline automation within the GitLab platform.

### 7.6 Argo CD

Argo CD is a declarative GitOps continuous delivery tool for Kubernetes.

It continuously compares:
- Desired state stored in Git.
- Actual state running in Kubernetes.

If the states differ, Argo CD can identify the drift and synchronize the cluster with the declared configuration according to its configuration and policies.

Architecture:

```text
Git Repository
      |
      v
Kubernetes Manifests
      |
      v
    Argo CD
      |
      v
Kubernetes API Server
      |
      v
Cluster Resources
```

Important concepts:
- Application.
- Repository.
- Desired state.
- Live state.
- Sync.
- Health status.
- Drift detection.
- Automated synchronization.
- Rollback through Git history or application revision management.

**Important distinction:**

Jenkins, GitHub Actions, and GitLab CI/CD commonly build and validate application artifacts. Argo CD commonly handles Kubernetes deployment by reconciling the cluster with Git-defined configuration.

### 7.7 Helm

Helm is a package manager for Kubernetes.

It allows teams to define reusable Kubernetes deployment templates.

A Helm chart can package:
- Deployment.
- Service.
- Ingress.
- ConfigMap.
- Secret references.
- HPA.
- Other Kubernetes resources.

Typical chart structure:

```text
payment-service/
 |
 +-- Chart.yaml
 |
 +-- values.yaml
 |
 +-- templates/
       |
       +-- deployment.yaml
       +-- service.yaml
       +-- ingress.yaml
       +-- hpa.yaml
```

Example `values.yaml`:

```yaml
replicaCount: 3

image:
  repository: company/payment-service
  tag: "1.0.0"

service:
  type: ClusterIP
  port: 80

containerPort: 8080
```

Common commands:

```bash
helm create payment-service

helm lint ./payment-service

helm template payment-service ./payment-service

helm install payment-service ./payment-service

helm upgrade payment-service ./payment-service

helm history payment-service

helm rollback payment-service 1

helm uninstall payment-service
```

Benefits:
- Reusable deployment templates.
- Environment-specific values.
- Release version management.
- Simplified Kubernetes deployments.

Example:

```text
values-dev.yaml
values-qa.yaml
values-prod.yaml
```

The same Helm chart can be used across environments with different values.

### 7.8 SonarQube

SonarQube performs automated source-code quality and security analysis.

It helps detect:
- Bugs.
- Vulnerabilities.
- Code smells.
- Duplicated code.
- Maintainability issues.

Typical integration:

```text
Git Push
   |
   v
CI Pipeline
   |
   v
Maven Build and Tests
   |
   v
SonarQube Scanner
   |
   v
Quality Gate
   |
   +-- Pass --> Continue
   |
   +-- Fail --> Stop
```

### 7.9 Nexus Repository

Nexus manages software dependencies and build artifacts.

Example:
- Download internal Java libraries.
- Cache Maven dependencies.
- Publish application JAR files.
- Manage versioned packages.

### 7.10 JFrog Artifactory

Artifactory manages software artifacts across different package formats and integrates with CI/CD pipelines.

It can store:
- Maven packages.
- Docker images.
- Generic files.
- Helm charts.
- Other supported package formats.

### 7.11 Tool Responsibilities at a Glance

| Tool | Primary responsibility |
|---|---|
| Jenkins | CI/CD pipeline automation |
| GitHub Actions | GitHub-integrated workflow automation |
| GitLab CI/CD | GitLab-integrated CI/CD |
| Argo CD | GitOps-based Kubernetes delivery |
| Helm | Kubernetes application packaging |
| SonarQube | Code quality and static analysis |
| Nexus | Artifact and dependency management |
| JFrog Artifactory | Artifact and package management |

---

## 8. GitOps and CI/CD Architecture

### 8.1 What is GitOps?

GitOps is an operational model where Git acts as the source of truth for declarative infrastructure and application deployment configuration.

Instead of manually changing cluster resources, teams update configuration in Git.

A GitOps controller reconciles the cluster with the desired configuration.

### 8.2 CI vs CD with GitOps

A common architecture separates application build automation from Kubernetes deployment automation.

```text
                Application Repository
                         |
                         v
                   CI Pipeline
                         |
          +--------------+--------------+
          |              |              |
       Build           Test          Scan Code
          |              |              |
          +--------------+--------------+
                         |
                         v
                  Build Docker Image
                         |
                         v
                  Push to Registry
                         |
                         v
              Update Deployment Git Repo
                         |
                         v
                    Argo CD
                         |
                         v
                Kubernetes Cluster
```

### 8.3 Push-Based vs Pull-Based Deployment

**Push-based deployment:**

A CI/CD system directly connects to the target environment and applies deployment changes.

Example:

```bash
kubectl apply -f deployment.yaml
```

**Pull-based deployment:**

A GitOps controller inside or connected to the cluster watches Git and reconciles the cluster to match the declared state.

Example: Argo CD.

| Push-based | Pull-based |
|---|---|
| Pipeline sends changes to cluster | Controller observes Git |
| CI system needs deployment access | Controller manages synchronization |
| Credentials are often held by CI | Cluster-side access can be more tightly scoped |
| Common traditional CD model | Common GitOps model |

---

## 9. Complete Enterprise CI/CD Architecture

Consider a telecom GRC platform with multiple Spring Boot microservices.

Example services:
- User Service.
- Compliance Service.
- Control Tower Service.
- Audit Service.
- Notification Service.

Each service is independently built and deployed.

### 9.1 End-to-End Architecture

```text
Developer
   |
   v
Feature Branch
   |
   v
Pull Request
   |
   v
Code Review
   |
   v
Git Repository
   |
   v
CI Pipeline
   |
   +-- Compile
   |
   +-- Unit Tests
   |
   +-- Integration Tests
   |
   +-- SonarQube
   |
   +-- Dependency Scan
   |
   v
Build JAR
   |
   v
Build Docker Image
   |
   v
Image Security Scan
   |
   v
Push to Container Registry
   |
   v
Update Helm / Kubernetes Git Repository
   |
   v
Argo CD
   |
   v
Development Environment
   |
   v
QA Environment
   |
   v
Staging Environment
   |
   v
Approval Gate
   |
   v
Production Environment
   |
   v
Monitoring and Observability
```

### 9.2 Example Real-World Release

A developer implements a new compliance-control API.

**Step 1: Code development**

Developer creates:

```text
feature/compliance-control-api
```

**Step 2: Pull Request**

Developer creates a PR into `main`.

**Step 3: CI validation**

Pipeline:
- Compiles Java 21 code.
- Runs JUnit and Mockito tests.
- Runs integration tests.
- Runs SonarQube analysis.
- Performs dependency scanning.

**Step 4: Artifact creation**

Maven produces:

```text
compliance-service-2.1.0.jar
```

**Step 5: Containerization**

Docker image:

```text
company/compliance-service:2.1.0
```

**Step 6: Artifact publishing**

The image is pushed to Amazon ECR or another container registry.

**Step 7: Deployment configuration update**

The Helm values file is updated with the new image version.

**Step 8: Deployment**

Argo CD detects the Git change and synchronizes the Kubernetes environment.

**Step 9: Validation**

- Pods become ready.
- Smoke tests pass.
- API health checks succeed.
- Error rate and latency are monitored.

**Step 10: Production release**

After the required approval, the production deployment proceeds using the selected rollout strategy.

---

## 10. CI/CD Security and Best Practices

### 10.1 Pipeline Security

CI/CD pipelines have access to source code, build systems, artifacts, and deployment environments. They are important security boundaries.

Best practices:

1. Store credentials in secure secret managers.
2. Never hardcode passwords or API keys.
3. Use least-privilege service accounts.
4. Restrict who can modify production pipelines.
5. Protect important Git branches.
6. Require code reviews and status checks.
7. Scan dependencies for vulnerabilities.
8. Scan Docker images.
9. Use trusted base images.
10. Generate and retain build provenance where supported.
11. Use immutable artifact references.
12. Audit production deployment activity.
13. Restrict deployment permissions.
14. Pin third-party pipeline actions and dependencies to trusted versions or immutable references.

### 10.2 Supply Chain Security

Software supply chain security protects the software delivery process from compromised dependencies, build systems, and artifacts.

Important concepts:
- Software Composition Analysis (SCA).
- Software Bill of Materials (SBOM).
- Artifact signing.
- Image scanning.
- Build provenance.
- Trusted base images.
- Dependency pinning.
- Least-privilege CI credentials.

Example:

A Spring Boot application uses a vulnerable third-party library.

Dependency scanning detects the vulnerable version before the artifact is released.

The team upgrades the dependency and reruns the pipeline.

### 10.3 Pipeline Reliability

A production-grade pipeline should have:
- Clear stage boundaries.
- Deterministic builds.
- Test reports.
- Pipeline logs.
- Timeouts.
- Controlled retries.
- Artifact retention policies.
- Deployment verification.
- Rollback procedures.
- Notifications on failure.

Avoid retrying every failed step blindly. A retry can help with transient infrastructure failures, but it cannot reliably fix deterministic test failures or broken application code.

### 10.4 Pipeline Performance Optimization

Ways to reduce build time:
- Cache Maven or Gradle dependencies.
- Run independent tests in parallel.
- Use incremental builds where reliable.
- Avoid unnecessary image layers.
- Reuse validated build artifacts.
- Avoid duplicate test execution.
- Use appropriately sized build agents.
- Separate fast PR checks from slower release checks.

### 10.5 Pipeline Observability

Monitor:
- Build success rate.
- Deployment frequency.
- Pipeline duration.
- Test failure rate.
- Change failure rate.
- Deployment recovery time.
- Artifact publishing failures.
- Release rollback frequency.

Four useful DORA metrics:

| Metric | Meaning |
|---|---|
| Deployment Frequency | How frequently changes are deployed |
| Lead Time for Changes | Time from code commit to production |
| Change Failure Rate | Percentage of deployments causing failures or requiring remediation |
| Failed Deployment Recovery Time | Time required to recover from a failed deployment |

Use these metrics to identify bottlenecks and improve delivery performance, not to encourage unsafe release frequency.

---

## 11. Common CI/CD Interview Questions and Answers

**Q1. What is CI/CD?**

CI/CD automates the process of integrating, validating, packaging, and delivering software. It helps teams release software faster and more reliably.

**Q2. What is the difference between Continuous Delivery and Continuous Deployment?**

Continuous Delivery keeps validated code ready for release, typically with a manual production approval. Continuous Deployment automatically deploys every successful change to production.

**Q3. What happens when a developer creates a Pull Request?**

The PR triggers automated checks such as compilation, unit tests, integration tests, static analysis, security scans, and code review. After required approvals and checks pass, the changes can be merged.

**Q4. What is the difference between GitFlow and Trunk-Based Development?**

GitFlow uses multiple long-lived branches and dedicated release branches. Trunk-Based Development integrates small changes frequently into one primary branch.

**Q5. What is a build artifact?**

A build artifact is the output of a build process, such as a JAR, WAR, Docker image, or frontend bundle.

**Q6. Why do we need Nexus or Artifactory?**

They provide centralized storage and management for build artifacts and dependencies, improving version control, reuse, traceability, and security.

**Q7. What is SonarQube?**

SonarQube is a code quality and security analysis platform that detects bugs, vulnerabilities, code smells, and duplication.

**Q8. What is a Quality Gate?**

A Quality Gate defines conditions that must pass before a pipeline can proceed, such as coverage and security requirements.

**Q9. What is the difference between Jenkins and Argo CD?**

Jenkins is a general-purpose automation server commonly used for building and testing applications and orchestrating deployment steps. Argo CD is a GitOps continuous delivery tool that reconciles Kubernetes resources with Git-defined desired state.

**Q10. What is Helm?**

Helm is a Kubernetes package manager that uses charts and values files to template, package, and manage Kubernetes applications.

**Q11. What is GitOps?**

GitOps is an approach where Git stores the desired state of infrastructure and applications, and an automated controller reconciles the actual environment with that state.

**Q12. What is a rolling deployment?**

A rolling deployment gradually replaces old application instances with new ones while maintaining available capacity.

**Q13. What is Blue-Green deployment?**

Blue-Green deployment maintains two environments and switches production traffic from the old environment to the new one after validation.

**Q14. What is Canary deployment?**

Canary deployment exposes a new version to a small percentage of production traffic, monitors its behavior, and gradually increases traffic if healthy.

**Q15. What is the difference between Blue-Green and Canary deployment?**

Blue-Green switches traffic between two environments. Canary gradually shifts a portion of production traffic to the new version.

**Q16. What are feature flags?**

Feature flags control whether functionality is enabled without requiring another deployment.

**Q17. How do you implement zero-downtime deployment?**

Use multiple replicas, readiness checks, rolling or blue-green deployment, graceful shutdown, backward-compatible database changes, sufficient capacity, and traffic management.

**Q18. How do you roll back a Kubernetes deployment?**

For example:

```bash
kubectl rollout undo deployment/payment-service
```

Then verify the rollout and application health.

**Q19. Why should the same Docker image be promoted across environments?**

It ensures the exact tested artifact is deployed to each environment, reducing differences between development, staging, and production.

**Q20. How do you handle secrets in CI/CD?**

Use a secure credential store or external secret manager, restrict access through least privilege, avoid printing secrets in logs, and rotate credentials periodically.

**Q21. What happens if tests pass but production deployment fails?**

Inspect deployment logs and events, identify whether the failure is related to configuration, image pulling, scheduling, probes, dependencies, or infrastructure. Restore the last known-good version if necessary, then correct and validate the issue.

**Q22. How do you deploy multiple Spring Boot microservices independently?**

Maintain separate build and deployment pipelines for each service, publish versioned artifacts, and update the corresponding Kubernetes Deployment or Helm release independently.

**Q23. What is the difference between CI and CD pipelines?**

CI validates and packages source code into artifacts. CD deploys validated artifacts into target environments.

**Q24. What is a release approval gate?**

It is a controlled checkpoint that requires an authorized person or process to approve a release before it proceeds.

**Q25. What is the biggest challenge in achieving zero downtime?**

It is maintaining compatibility across application versions, databases, dependencies, and in-flight requests while the deployment is in progress.

---

## 12. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| CI | Frequently integrate and validate code |
| Continuous Delivery | Keep software ready for production release |
| Continuous Deployment | Automatically deploy successful changes |
| Git | Version control |
| Feature Branch | Isolated feature development |
| GitFlow | Feature, develop, release, hotfix branches |
| Trunk-Based | Frequent integration into main |
| Pull Request | Review and merge request |
| Code Review | Validate correctness, design, security, and tests |
| Build Pipeline | Compile, test, analyze, package |
| Automated Testing | Validate application behavior |
| SonarQube | Static code quality and security analysis |
| Quality Gate | Conditions required to proceed |
| Artifact | JAR, WAR, image, package |
| Nexus | Artifact repository |
| Artifactory | Artifact management |
| Docker Registry | Container image storage |
| Deployment Pipeline | Move artifact through environments |
| Approval Gate | Controlled release approval |
| Release Management | Versioning, scheduling, validation, recovery |
| Rolling | Gradually replace instances |
| Blue-Green | Switch between two environments |
| Canary | Release to a small traffic percentage |
| Recreate | Stop old, start new |
| Feature Flag | Enable or disable functionality |
| Progressive Delivery | Gradually release with automated feedback |
| Rollback | Restore a known-good version |
| Zero Downtime | Maintain availability during release |
| Jenkins | Pipeline automation |
| GitHub Actions | GitHub workflow automation |
| GitLab CI/CD | GitLab pipeline automation |
| Argo CD | GitOps Kubernetes deployment |
| Helm | Kubernetes package manager |
| DORA Metrics | Measure software delivery performance |

---

## 13. SDE-2 CI/CD Interview Preparation Checklist

### Git and collaboration
- [ ] Explain Git workflow.
- [ ] Compare GitFlow and Trunk-Based Development.
- [ ] Explain feature branches and Pull Requests.
- [ ] Describe a strong code review process.
- [ ] Explain branch protection and merge checks.

### CI engineering
- [ ] Explain a Java/Maven build pipeline.
- [ ] Understand unit and integration test execution.
- [ ] Explain static code analysis.
- [ ] Explain SonarQube Quality Gates.
- [ ] Understand artifact creation and versioning.
- [ ] Explain Docker image publishing.

### CD engineering
- [ ] Explain environment promotion.
- [ ] Understand approval gates.
- [ ] Explain release management.
- [ ] Compare Rolling, Blue-Green, Canary, and Recreate deployments.
- [ ] Explain feature flags and progressive delivery.
- [ ] Understand rollback and zero-downtime requirements.

### Tools
- [ ] Write a basic Jenkinsfile.
- [ ] Understand GitHub Actions workflows.
- [ ] Understand GitLab CI/CD stages and jobs.
- [ ] Explain Argo CD and GitOps.
- [ ] Understand Helm charts and values files.
- [ ] Explain Nexus and Artifactory.
- [ ] Understand SonarQube integration.

### Production engineering
- [ ] Secure pipeline credentials.
- [ ] Use immutable artifact versions.
- [ ] Understand image and dependency scanning.
- [ ] Explain backward-compatible database migrations.
- [ ] Understand graceful shutdown.
- [ ] Monitor deployment health.
- [ ] Explain DORA metrics.

### Practical SDE-2 expectation

Be prepared to answer this scenario:

**"You have developed a Spring Boot microservice. Explain how you would take it from a developer's machine to production using CI/CD."**

A strong answer:

1. Push code to a Git feature branch.
2. Create a Pull Request.
3. Perform code review and branch validation.
4. Trigger CI through Jenkins, GitHub Actions, or GitLab.
5. Compile the Java application using Maven or Gradle.
6. Run unit and integration tests.
7. Execute SonarQube and dependency security checks.
8. Package the application into a versioned JAR.
9. Build and scan a Docker image.
10. Publish the image to a registry such as Amazon ECR.
11. Update Helm deployment configuration.
12. Deploy to development and QA.
13. Run smoke, integration, and acceptance tests.
14. Obtain required production approval.
15. Deploy through a rolling, blue-green, or canary strategy.
16. Monitor application health, latency, error rates, and resource usage.
17. Roll back if the release violates defined health criteria.

**Final interview takeaway:** CI/CD is not simply automating a Jenkins build. It is an end-to-end software delivery discipline covering source control, code review, testing, security, artifact management, deployment, release governance, observability, and recovery. For an SDE-2 engineer, understand the complete path from Git commit to a healthy production release.


# 16.5 Infrastructure as Code (IaC)

## 1. What Is Infrastructure as Code?

**Infrastructure as Code (IaC)** is the practice of provisioning, configuring, and managing infrastructure using machine-readable definition files instead of manually creating resources through cloud consoles or command-line operations.

Traditionally, engineers manually create:
- Virtual machines.
- Networks and subnets.
- Load balancers.
- Databases.
- Security groups.
- Kubernetes clusters.
- Storage buckets.

With IaC, these resources are defined in code and provisioned automatically.

### Example: Manual vs IaC

**Manual approach:**
1. Open AWS Console.
2. Create a VPC.
3. Create subnets.
4. Configure route tables.
5. Create security groups.
6. Launch EC2 instances.
7. Configure load balancing.

**IaC approach:**
1. Write Terraform configuration.
2. Run `terraform init`.
3. Run `terraform plan`.
4. Run `terraform apply`.
5. Terraform provisions the infrastructure.

### Example Terraform configuration

```hcl
resource "aws_instance" "app_server" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"

  tags = {
    Name = "application-server"
  }
}
```

This configuration describes an AWS EC2 instance.

Terraform compares the desired configuration with its current state and determines which infrastructure changes are required.

---

## 2. Infrastructure as Code Principles

IaC follows several important engineering principles.

### 2.1 Declarative Infrastructure

In declarative IaC, developers describe the desired final state rather than specifying every operation required to achieve it.

Example:

```hcl
resource "aws_s3_bucket" "application_bucket" {
  bucket = "company-application-data"
}
```

You declare that an S3 bucket should exist. Terraform determines how to create or update it.

**Declarative vs imperative:**

| Declarative | Imperative |
|---|---|
| Describes desired state | Describes execution steps |
| Tool determines required actions | Developer defines the actions |
| Easier to maintain desired state | Requires more procedural logic |
| Terraform is primarily declarative | Shell scripts are typically imperative |

### 2.2 Idempotency

An operation is idempotent when executing it multiple times produces the same intended final state.

Example:

If an EC2 instance already exists with the required configuration, applying the same Terraform configuration should not create another instance unnecessarily.

Idempotency is important because:
- Pipelines can be rerun safely.
- Configuration management becomes predictable.
- Accidental duplicate infrastructure is reduced.

### 2.3 Version Control

Infrastructure definitions should be stored in Git.

Benefits:
- Track infrastructure changes.
- Review modifications through pull requests.
- Identify who changed infrastructure.
- Revert configuration changes.
- Maintain separate environments.

Example repository:

```text
infrastructure/
├── modules/
│   ├── network/
│   ├── database/
│   └── application/
├── environments/
│   ├── dev/
│   ├── staging/
│   └── production/
└── README.md
```

### 2.4 Reusability

Reusable modules allow teams to define infrastructure once and use it across multiple environments.

For example, one reusable Terraform module can create an application server in development, staging, and production.

### 2.5 Automation

IaC integrates with CI/CD pipelines.

Example:

```text
Developer creates Terraform change
              |
              v
         Git Pull Request
              |
              v
      Terraform Formatting
              |
              v
       Terraform Validation
              |
              v
        Security Scanning
              |
              v
         Terraform Plan
              |
              v
        Approval Process
              |
              v
         Terraform Apply
              |
              v
       Infrastructure Ready
```

### 2.6 Reproducibility

The same infrastructure configuration can be used to create consistent environments.

For example:
- Development environment.
- Testing environment.
- Staging environment.
- Production environment.

The configuration can be parameterized to account for differences in instance sizes, networking, and scaling.

---

## 3. Benefits of Infrastructure as Code

| Benefit | Explanation |
|---|---|
| Automation | Reduces manual infrastructure creation |
| Consistency | Creates standardized environments |
| Reproducibility | Recreates infrastructure using code |
| Version control | Tracks infrastructure changes |
| Scalability | Provisions resources quickly |
| Reliability | Reduces manual configuration errors |
| Auditability | Provides a history of changes |
| Disaster recovery | Helps rebuild infrastructure |
| Collaboration | Allows infrastructure changes to be reviewed |
| Cost management | Helps identify unnecessary resources |

### Enterprise example

Suppose an enterprise telecom platform contains:
- Five Spring Boot microservices.
- Three Kafka brokers.
- PostgreSQL databases.
- Redis cache.
- AWS S3 buckets.
- Kubernetes clusters.
- Application load balancers.

Instead of manually provisioning every component, the infrastructure team defines reusable Terraform modules.

The same infrastructure architecture can be deployed across development, staging, and production with environment-specific configurations.

---

# 4. Terraform Fundamentals

## 4.1 What Is Terraform?

**Terraform** is an open-source Infrastructure as Code tool developed by HashiCorp.

It allows developers to provision and manage infrastructure across cloud providers and other platforms.

Terraform supports providers such as:
- AWS.
- Microsoft Azure.
- Google Cloud Platform.
- Kubernetes.
- GitHub.
- Cloudflare.

Terraform uses HashiCorp Configuration Language (HCL).

### Important characteristics

- Declarative configuration.
- Infrastructure provisioning.
- Dependency management.
- Infrastructure state management.
- Reusable modules.
- Execution planning.
- Multi-cloud support.

### Terraform architecture

```text
              Terraform Configuration
                    (.tf files)
                         |
                         v
                  Terraform CLI
                         |
                         v
                  Terraform Core
                         |
             +-----------+-----------+
             |                       |
             v                       v
       Dependency Graph        State Management
             |
             v
       Provider Plugins
             |
       +-----+------+
       |            |
       v            v
      AWS          Azure
       |            |
       v            v
   EC2, S3,      VMs, Storage,
   RDS, VPC      Networks
```

Terraform Core:
- Reads configuration files.
- Loads provider plugins.
- Compares configuration with state.
- Builds a dependency graph.
- Generates an execution plan.
- Coordinates infrastructure operations.

Provider plugins communicate with external infrastructure APIs.

---

## 5. Terraform Installation and Basic Commands

After installing Terraform, verify the installation:

```bash
terraform version
```

Useful commands:

| Command | Purpose |
|---|---|
| `terraform init` | Initializes the working directory |
| `terraform fmt` | Formats Terraform files |
| `terraform validate` | Validates configuration syntax and structure |
| `terraform plan` | Previews infrastructure changes |
| `terraform apply` | Applies infrastructure changes |
| `terraform destroy` | Destroys managed infrastructure |
| `terraform show` | Displays current state or a saved plan |
| `terraform state list` | Lists resources in the state |
| `terraform output` | Displays configured outputs |
| `terraform providers` | Shows provider requirements |
| `terraform graph` | Generates dependency graph information |
| `terraform workspace list` | Lists workspaces |

---

# 6. Terraform Configuration Files

Terraform configuration is usually written in `.tf` files.

Common files:

| File | Purpose |
|---|---|
| `main.tf` | Main resource definitions |
| `providers.tf` | Provider configuration |
| `variables.tf` | Input variables |
| `outputs.tf` | Output definitions |
| `terraform.tfvars` | Variable values |
| `versions.tf` | Terraform and provider version constraints |
| `backend.tf` | Remote state backend configuration |

These are organizational conventions. Terraform does not require these exact filenames.

### Example project

```text
terraform-project/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── versions.tf
```

---

# 7. Terraform Providers

## 7.1 What Is a Provider?

A **provider** is a plugin that allows Terraform to interact with an external platform or service.

Examples:
- AWS provider manages AWS infrastructure.
- AzureRM provider manages Azure infrastructure.
- Google provider manages GCP infrastructure.
- Kubernetes provider manages Kubernetes resources.

Terraform itself does not directly know how to create every cloud resource. Providers implement the platform-specific operations.

### Example: AWS provider

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

The configuration:
- Declares the AWS provider.
- Specifies the provider source.
- Restricts the acceptable provider version.
- Configures the AWS region.

The exact version constraint should be selected based on the provider version approved by your project.

### Provider authentication

Terraform can authenticate using:
- AWS environment variables.
- AWS shared credentials/configuration.
- IAM roles.
- Instance profiles.
- Workload identity mechanisms where supported.

Example using environment variables:

```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="ap-south-1"
```

**Production recommendation:** Prefer IAM roles or workload identity and short-lived credentials instead of hardcoding access keys in Terraform files.

Never commit credentials to Git.

### Multiple providers

Terraform can configure multiple provider instances.

```hcl
provider "aws" {
  region = "ap-south-1"
}

provider "aws" {
  alias  = "singapore"
  region = "ap-southeast-1"
}
```

A resource can use an aliased provider:

```hcl
resource "aws_s3_bucket" "backup" {
  provider = aws.singapore
  bucket   = "company-backup-storage"
}
```

This is useful for multi-region deployments.

---

# 8. Terraform Resources

## 8.1 What Is a Resource?

A **resource** is an infrastructure object managed by Terraform.

Examples:
- EC2 instance.
- S3 bucket.
- RDS database.
- VPC.
- Security group.
- Load balancer.
- Kubernetes deployment.

### Resource syntax

```hcl
resource "RESOURCE_TYPE" "LOCAL_NAME" {
  argument = "value"
}
```

Example:

```hcl
resource "aws_s3_bucket" "application_data" {
  bucket = "company-app-data-bucket"

  tags = {
    Environment = "production"
    Application = "telecom-platform"
  }
}
```

Here:

- `aws_s3_bucket` is the resource type.
- `application_data` is the Terraform local name.
- `bucket` specifies the bucket name.
- `tags` contains metadata.

### Resource references

A resource can reference another resource.

```hcl
resource "aws_security_group" "app_sg" {
  name = "application-security-group"
}

resource "aws_instance" "app_server" {
  ami                    = var.ami_id
  instance_type          = "t3.micro"
  vpc_security_group_ids = [
    aws_security_group.app_sg.id
  ]
}
```

Terraform understands that the security group must exist before the EC2 instance can use it.

This creates an implicit dependency.

### Explicit dependency

Sometimes Terraform cannot infer a dependency from resource references.

Use `depends_on` when a real dependency exists but is not represented through an attribute reference.

```hcl
resource "aws_instance" "app_server" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  depends_on = [
    aws_security_group.app_sg
  ]
}
```

Avoid unnecessary `depends_on` declarations because they can reduce Terraform's ability to execute independent operations in parallel.

### Resource lifecycle

Terraform supports lifecycle customization.

```hcl
resource "aws_instance" "app_server" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
    prevent_destroy       = true
  }
}
```

Important lifecycle options:

| Option | Purpose |
|---|---|
| `create_before_destroy` | Creates replacement before destroying the old resource when possible |
| `prevent_destroy` | Prevents Terraform from planning destruction while the rule is present |
| `ignore_changes` | Ignores selected attribute changes during planning |
| `replace_triggered_by` | Triggers replacement when referenced resources or attributes change |

`prevent_destroy` is not a complete protection against all deletion paths. Removing the resource configuration also removes its lifecycle rule from Terraform's configuration.

---

# 9. Terraform Variables

## 9.1 What Are Variables?

Variables allow Terraform configurations to accept dynamic values.

Instead of hardcoding values, we define reusable input parameters.

### variables.tf

```hcl
variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "ap-south-1"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
}
```

### main.tf

```hcl
provider "aws" {
  region = var.aws_region
}

resource "aws_instance" "app_server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Environment = var.environment
  }
}
```

The `ami_id` variable must also be declared or supplied through another valid input mechanism.

### Assigning variable values

Using `terraform.tfvars`:

```hcl
aws_region    = "ap-south-1"
instance_type = "t3.medium"
environment   = "production"
ami_id        = "ami-12345678"
```

Using command line:

```bash
terraform apply -var="environment=production"
```

Using environment variables:

```bash
export TF_VAR_environment="production"
```

### Variable types

Terraform supports:
- `string`
- `number`
- `bool`
- `list`
- `set`
- `map`
- `object`
- `tuple`
- `any`

Example:

```hcl
variable "application_config" {
  type = object({
    instance_type = string
    replicas      = number
    enabled       = bool
  })
}
```

Example value:

```hcl
application_config = {
  instance_type = "t3.medium"
  replicas      = 3
  enabled       = true
}
```

### Variable validation

Input validation prevents invalid configurations.

```hcl
variable "environment" {
  type = string

  validation {
    condition = contains(
      ["dev", "staging", "production"],
      var.environment
    )

    error_message = "Environment must be dev, staging, or production."
  }
}
```

### Sensitive variables

```hcl
variable "database_password" {
  type      = string
  sensitive = true
}
```

Sensitive marking controls normal display of values in Terraform output. It does not encrypt or automatically remove secrets from state files.

Use a secret manager for production credentials and protect state files carefully.

---

# 10. Terraform Outputs

## 10.1 What Are Outputs?

Outputs expose useful values generated by Terraform.

Examples:
- EC2 public IP.
- Load balancer DNS.
- Database endpoint.
- S3 bucket name.
- Kubernetes cluster endpoint.

### outputs.tf

```hcl
output "instance_public_ip" {
  description = "Public IP of the application server"
  value       = aws_instance.app_server.public_ip
}
```

After applying the configuration:

```bash
terraform output
```

To get a specific output:

```bash
terraform output instance_public_ip
```

### Sensitive outputs

```hcl
output "database_password" {
  value     = var.database_password
  sensitive = true
}
```

Sensitive outputs are redacted in normal CLI display, but their values can still exist in Terraform state. Avoid exposing secrets through outputs unless there is a strong reason.

### Why outputs are useful

Outputs help:
- Share resource details between modules.
- Provide connection information to deployment pipelines.
- Pass infrastructure information to other systems.
- Display useful values after deployment.

---

# 11. Terraform State Files

## 11.1 What Is Terraform State?

Terraform state is a record that maps resources defined in Terraform configuration to actual infrastructure objects.

By default, Terraform stores state locally in:

```text
terraform.tfstate
```

Example conceptual state:

```json
{
  "resources": [
    {
      "type": "aws_s3_bucket",
      "name": "application_data",
      "instances": [
        {
          "attributes": {
            "bucket": "company-app-data-bucket"
          }
        }
      ]
    }
  ]
}
```

This is a simplified illustration, not the complete Terraform state schema.

### Why does Terraform need state?

Terraform needs to understand:
1. Which resources it manages.
2. Which real infrastructure objects correspond to those resources.
3. Which attributes were last recorded.
4. What changes are required to reach the desired configuration.

### Terraform planning process

```text
Terraform Configuration
          |
          v
      State File
          |
          v
  Refresh/Read Resource Data
          |
          v
 Compare Desired and Observed State
          |
          v
     Generate Plan
          |
          v
    Apply Changes
          |
          v
     Update State
```

Modern Terraform planning refreshes managed resources by default, subject to the command and refresh settings used.

### Important state commands

```bash
terraform state list
```

Lists resources tracked in the state.

```bash
terraform state show aws_instance.app_server
```

Displays information about a specific resource.

```bash
terraform state mv \
  aws_instance.old_name \
  aws_instance.new_name
```

Changes the resource address in state.

```bash
terraform state rm aws_instance.app_server
```

Removes the resource from Terraform state without destroying the real infrastructure object.

### Important state security considerations

Terraform state may contain:
- Database passwords.
- Connection strings.
- API tokens.
- Resource identifiers.
- Sensitive configuration attributes.

Therefore:
- Never commit state files to public Git repositories.
- Restrict state access.
- Enable encryption at rest.
- Use secure remote state.
- Enable versioning and recovery.
- Protect state access with IAM policies.

Add local state files to `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
crash.log
```

Also review whether variable files contain secrets before committing them.

---

# 12. Remote State

## 12.1 What Is Remote State?

Remote state stores Terraform state in a centralized backend instead of on an individual developer's machine.

Examples:
- Amazon S3.
- Terraform Cloud.
- Azure Blob Storage.
- Google Cloud Storage.

### Why remote state is needed

Imagine five engineers managing the same production infrastructure.

If everyone uses an independent local state file:
- Each engineer has a different view of infrastructure.
- Changes can overwrite or conflict with other changes.
- State can become inconsistent.
- Collaboration becomes risky.

Remote state provides a shared state location.

### AWS S3 backend example

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "production/application/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

This is an example of an S3 backend using S3 lockfile-based state locking. Backend configuration must match the Terraform version and backend capabilities approved for the project.

The S3 bucket should be created and secured before initializing this backend.

### Remote state architecture

```text
       Developer A
            |
            v
       Terraform CLI
            |
            |
       Developer B
            |
            v
       Terraform CLI
            |
            +-------------------+
                                |
                                v
                         Remote Backend
                            (S3)
                                |
                       +--------+--------+
                       |                 |
                       v                 v
                  State File        Lock File
```

### Benefits

- Shared state.
- Centralized management.
- Better collaboration.
- State recovery through versioning.
- Access control.
- Encryption.
- Reduced risk of local state loss.

### Remote state data sharing

One Terraform configuration can consume outputs from another configuration.

Example:

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"

  config = {
    bucket = "company-terraform-state"
    key    = "production/network/terraform.tfstate"
    region = "ap-south-1"
  }
}
```

Access an output:

```hcl
vpc_id = data.terraform_remote_state.network.outputs.vpc_id
```

Be careful: access to remote state may expose more information than just the outputs. Protect backend permissions accordingly.

---

# 13. State Locking

## 13.1 What Is State Locking?

State locking prevents multiple Terraform operations from modifying the same state simultaneously.

### Example problem without locking

Two engineers execute Terraform apply at the same time.

```text
Developer A                  Developer B
     |                            |
     v                            v
terraform apply             terraform apply
     |                            |
     v                            v
Read State                  Read Same State
     |                            |
     v                            v
Modify Infrastructure       Modify Infrastructure
     |                            |
     v                            v
Write State                 Write State
     |                            |
     +-------------+--------------+
                   |
                   v
             State Conflict
```

This can cause:
- Lost updates.
- State corruption.
- Conflicting resource operations.
- Unexpected infrastructure changes.

### With locking

```text
Developer A
     |
     v
Acquire State Lock
     |
     v
Run Terraform Apply
     |
     v
Update State
     |
     v
Release Lock

Developer B
     |
     v
Wait Until Lock Is Available
     |
     v
Acquire Lock
     |
     v
Run Terraform Apply
```

### Important points

- Locking is generally provided by the backend.
- Not every backend supports locking.
- Use a backend that supports appropriate locking for your team.
- Avoid manually deleting lock records unless you have verified that no active Terraform operation owns the lock.
- `terraform force-unlock` should only be used after confirming that the lock is stale and no operation is running.

Example:

```bash
terraform force-unlock LOCK_ID
```

### S3 locking note

Modern Terraform S3 backend configurations can use:

```hcl
use_lockfile = true
```

DynamoDB-based locking was historically used with the S3 backend, but it is deprecated in current Terraform documentation. Follow the backend locking mechanism supported by your Terraform version.

---

# 14. Terraform Modules

## 14.1 What Is a Module?

A Terraform module is a reusable collection of Terraform configuration files that defines related infrastructure resources.

Every Terraform configuration has a root module. Additional modules can be called from the root module or from other modules.

### Why modules?

Suppose every microservice requires:
- EC2 or compute resources.
- Security groups.
- IAM roles.
- Monitoring.
- Networking.

Instead of duplicating this configuration for every application, create a reusable module.

### Module structure

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    │
    ├── ec2/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    └── s3/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### Example module

`modules/ec2/main.tf`:

```hcl
resource "aws_instance" "server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = var.server_name
  }
}
```

`modules/ec2/variables.tf`:

```hcl
variable "ami_id" {
  type = string
}

variable "instance_type" {
  type = string
}

variable "server_name" {
  type = string
}
```

`modules/ec2/outputs.tf`:

```hcl
output "instance_id" {
  value = aws_instance.server.id
}
```

### Calling the module

Root `main.tf`:

```hcl
module "application_server" {
  source = "./modules/ec2"

  ami_id        = var.ami_id
  instance_type = "t3.medium"
  server_name   = "telecom-app-server"
}
```

Access module output:

```hcl
output "application_instance_id" {
  value = module.application_server.instance_id
}
```

### Module sources

Modules can come from:
- Local directories.
- Git repositories.
- Terraform Registry.
- Supported remote module sources.

Example:

```hcl
module "network" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"

  name = "application-vpc"
  cidr = "10.0.0.0/16"
}
```

Use a version compatible with your project and verify the module's requirements before adopting it.

### Module best practices

- Keep modules focused.
- Use meaningful variable names.
- Define outputs explicitly.
- Validate inputs.
- Pin module versions.
- Avoid unnecessary complexity.
- Document expected inputs and outputs.
- Avoid hardcoding environment-specific values.

### Root module vs child module

| Root module | Child module |
|---|---|
| Main Terraform working directory | Reusable module called by another module |
| Entry point for Terraform commands | Defines a component of infrastructure |
| Uses provider/backend configuration | Usually receives provider configuration from caller |
| Connects infrastructure components | Encapsulates reusable resources |

---

# 15. Terraform Workspaces

## 15.1 What Are Workspaces?

Terraform workspaces allow multiple state instances to be maintained for the same configuration.

For example:

```text
default
dev
staging
production
```

Each workspace has its own state.

### Workspace commands

Create a workspace:

```bash
terraform workspace new dev
```

List workspaces:

```bash
terraform workspace list
```

Select a workspace:

```bash
terraform workspace select production
```

Show current workspace:

```bash
terraform workspace show
```

Delete a workspace:

```bash
terraform workspace delete dev
```

### Using workspace in configuration

```hcl
resource "aws_s3_bucket" "application_data" {
  bucket = "company-app-${terraform.workspace}-data"
}
```

The resulting bucket name changes according to the active workspace.

### Workspaces vs separate directories

| Terraform Workspaces | Separate Environment Directories |
|---|---|
| Same configuration | May have different configurations |
| Separate state per workspace | Separate state per environment |
| Convenient for similar environments | Better for substantial environment differences |
| Easier to share common logic | More explicit environment isolation |
| Can be risky if used as the only production isolation mechanism | Easier to apply distinct policies and permissions |

**Important:** Workspaces are not a complete environment security boundary. For critical production environments, separate configurations, backend keys, accounts, and permissions may provide stronger isolation.

---

# 16. Terraform Plan and Apply

These are two of the most important Terraform commands.

## 16.1 Terraform Plan

The `terraform plan` command previews the infrastructure changes Terraform intends to make.

```bash
terraform plan
```

It compares:
- Desired configuration.
- Current state.
- Observed infrastructure information from provider refresh operations.

It generates a proposed execution plan.

### Typical plan symbols

| Symbol | Meaning |
|---|---|
| `+` | Create resource |
| `-` | Destroy resource |
| `~` | Update resource in place |
| `-/+` | Destroy and recreate resource |
| `<=` | Read data source |

Example:

```text
Terraform will perform the following actions:

  # aws_s3_bucket.application_data will be created
  + resource "aws_s3_bucket" "application_data" {
      + bucket = "company-app-data"
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

### Save a plan

```bash
terraform plan -out=tfplan
```

This stores the generated plan.

## 16.2 Terraform Apply

The `terraform apply` command executes the planned infrastructure changes.

```bash
terraform apply
```

To apply a previously saved plan:

```bash
terraform apply tfplan
```

Applying a saved plan executes the reviewed plan rather than creating a new interactive plan. However, teams should still validate that the plan is appropriate for the current deployment context and has not become stale.

### Recommended production workflow

```text
Developer updates Terraform
            |
            v
      Pull Request
            |
            v
       terraform fmt
            |
            v
      terraform validate
            |
            v
       terraform plan
            |
            v
     Security/Policy Checks
            |
            v
       Human Approval
            |
            v
       terraform apply
            |
            v
    Verify Infrastructure
            |
            v
       Monitor Services
```

### Terraform destroy

```bash
terraform destroy
```

Destroys resources managed by the active Terraform configuration and state, subject to lifecycle rules and provider behavior.

Use this carefully. Production infrastructure should have strong deletion controls and approval processes.

---

# 17. Drift Detection

## 17.1 What Is Infrastructure Drift?

**Infrastructure drift** occurs when the actual infrastructure differs from the desired configuration defined in Terraform.

### Example

Terraform defines:

```hcl
resource "aws_instance" "app_server" {
  ami           = var.ami_id
  instance_type = "t3.medium"
}
```

An administrator manually changes the EC2 instance type to `t3.large` through AWS Console.

Now:

```text
Terraform Configuration
       t3.medium
            |
            v
      Desired State

Actual AWS Infrastructure
       t3.large
            |
            v
       Drift Exists
```

### How to detect drift

Run:

```bash
terraform plan
```

Terraform refreshes managed resource information by default and compares it with the configuration and state.

It may show that the instance needs to be updated to match the configuration.

### Refresh-only plan

```bash
terraform plan -refresh-only
```

This previews state updates based on the observed infrastructure without proposing configuration changes to make infrastructure match the desired configuration.

Apply a reviewed refresh-only plan when you intentionally want Terraform state to record external changes.

### How to resolve drift

There are two possible approaches.

**Approach 1: Restore desired configuration**

If the manual change was unauthorized, allow Terraform to reconcile the resource with the configuration.

**Approach 2: Update Terraform configuration**

If the manual change was intentional, update the Terraform configuration to reflect the approved new state.

### Drift prevention

- Avoid manual infrastructure changes.
- Use Terraform for infrastructure modifications.
- Restrict console permissions.
- Run scheduled Terraform plans.
- Review infrastructure changes through Git.
- Monitor cloud configuration changes.
- Use policy-as-code controls.

### Important interview point

Drift detection and drift correction are different.

- Detection identifies differences.
- Correction reconciles infrastructure or configuration.
- A plan does not automatically fix drift; applying an approved plan performs the proposed changes.

---

# 18. Ansible Fundamentals

## 18.1 What Is Ansible?

**Ansible** is an automation and configuration management tool used to configure servers, install software, deploy applications, and execute operational tasks.

Terraform primarily provisions infrastructure.

Ansible primarily configures the operating systems and software running on that infrastructure.

### Example

Terraform creates:
- EC2 instances.
- VPCs.
- Security groups.
- Load balancers.

Ansible configures:
- Java installation.
- Nginx installation.
- Linux users.
- Application configuration.
- Service startup.
- Log rotation.

### Terraform vs Ansible

| Terraform | Ansible |
|---|---|
| Infrastructure provisioning | Configuration management and automation |
| Primarily declarative | Uses declarative modules and task sequences |
| Uses HCL | Uses YAML playbooks |
| Manages infrastructure resources | Configures systems and applications |
| Maintains infrastructure state | Generally agentless and does not use Terraform-style state |
| Commonly uses provider APIs | Commonly connects using SSH or WinRM |
| Creates EC2, VPC, RDS | Installs Java, configures Nginx, deploys services |

They are complementary rather than direct replacements.

---

## 19. Ansible Architecture

Ansible typically uses a control node to execute automation against managed nodes.

```text
             Ansible Control Node
                     |
                     |
               Playbook (YAML)
                     |
                     v
               Ansible Engine
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Server 1   Server 2   Server 3
          |          |          |
          v          v          v
       Install    Configure   Deploy
       Java       Nginx       App
```

### Main components

| Component | Purpose |
|---|---|
| Control node | Machine running Ansible |
| Managed node | Server being configured |
| Inventory | List of managed hosts |
| Playbook | YAML file defining automation |
| Task | Individual operation |
| Module | Performs a specific operation |
| Role | Reusable organization of automation |
| Handler | Runs when notified by a task |
| Facts | Information collected about managed hosts |
| Variables | Dynamic configuration values |

### Agentless architecture

Ansible generally does not require a dedicated agent on managed Linux hosts.

It commonly uses:
- SSH for Linux/Unix systems.
- WinRM or other supported connection mechanisms for Windows.

This reduces the need to install and manage an additional agent on every server.

---

# 20. Ansible Inventory

Inventory defines which machines Ansible manages.

Example `inventory.ini`:

```ini
[application]
app-server-1 ansible_host=10.0.1.10
app-server-2 ansible_host=10.0.1.11

[database]
db-server-1 ansible_host=10.0.2.10
```

Run a command against all application servers:

```bash
ansible application -i inventory.ini -m ping
```

Ansible's `ping` module checks Ansible connectivity and Python availability on managed hosts; it is not an ICMP network ping.

---

# 21. Ansible Playbooks

## 21.1 What Is a Playbook?

An Ansible playbook is a YAML file that defines automation tasks.

Example: Install Java.

`install-java.yml`:

```yaml
---
- name: Install Java on application servers
  hosts: application
  become: true

  tasks:
    - name: Install OpenJDK
      ansible.builtin.apt:
        name: openjdk-17-jdk
        state: present
        update_cache: true
```

Run the playbook:

```bash
ansible-playbook -i inventory.ini install-java.yml
```

### Explanation

- `hosts`: Target inventory group.
- `become`: Uses privilege escalation.
- `tasks`: Defines operations.
- `apt`: Uses the package manager on Debian-based systems.
- `state: present`: Ensures the package is installed.

For Red Hat-based distributions, an appropriate package module such as `ansible.builtin.dnf` may be used instead.

### Install and start Nginx

```yaml
---
- name: Configure web server
  hosts: application
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

This ensures:
- Nginx is installed.
- Nginx is running.
- Nginx starts automatically after reboot.

---

# 22. Ansible Idempotency

Idempotency is a key concept in configuration management.

Example:

```yaml
- name: Ensure Java is installed
  ansible.builtin.package:
    name: openjdk-17-jdk
    state: present
```

If Java is already installed, running the playbook again should not reinstall it unnecessarily.

Ansible modules are generally designed to describe desired conditions.

However, arbitrary shell commands are not automatically idempotent.

Example of a less desirable task:

```yaml
- name: Create directory
  ansible.builtin.shell: mkdir /opt/application
```

This can fail if the directory already exists.

Better:

```yaml
- name: Ensure application directory exists
  ansible.builtin.file:
    path: /opt/application
    state: directory
    mode: "0755"
```

Prefer purpose-built Ansible modules over shell commands when available.

---

# 23. Ansible Variables and Templates

Variables make playbooks reusable.

Example:

```yaml
---
- name: Configure Java application
  hosts: application

  vars:
    java_version: "17"
    application_port: 8080

  tasks:
    - name: Display Java version
      ansible.builtin.debug:
        msg: "Application uses Java {{ java_version }}"
```

Ansible uses Jinja2-style variable expressions.

### Templates

Templates help generate configuration files dynamically.

Example `application.properties.j2`:

```properties
server.port={{ application_port }}
spring.application.name={{ application_name }}
```

Playbook task:

```yaml
- name: Deploy application configuration
  ansible.builtin.template:
    src: application.properties.j2
    dest: /opt/application/application.properties
    owner: appuser
    group: appgroup
    mode: "0640"
```

This allows the same template to generate different configuration files for different environments.

---

# 24. Ansible Handlers

Handlers execute only when notified by a task.

Example:

```yaml
---
- name: Configure Nginx
  hosts: application
  become: true

  tasks:
    - name: Copy Nginx configuration
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Restart Nginx

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

If the configuration changes, Ansible notifies the handler.

The handler executes at the appropriate handler execution point, generally once per play even if notified multiple times.

This avoids unnecessary service restarts.

---

# 25. Ansible Roles

## 25.1 What Is a Role?

An Ansible role organizes automation into reusable directories.

Example:

```text
roles/
└── java_application/
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── templates/
    │   └── application.properties.j2
    ├── files/
    ├── vars/
    │   └── main.yml
    ├── defaults/
    │   └── main.yml
    └── meta/
        └── main.yml
```

### Why roles?

- Reusability.
- Separation of concerns.
- Better organization.
- Easier maintenance.
- Standardized automation.

Example:

```yaml
---
- name: Deploy enterprise application
  hosts: application

  roles:
    - java_application
    - nginx
    - monitoring_agent
```

A role can be reused across multiple application servers and environments.

---

# 26. Configuration Management

## 26.1 What Is Configuration Management?

Configuration management is the practice of maintaining systems in a consistent, predictable, and desired configuration.

It includes:
- Installing software.
- Managing packages.
- Creating users and groups.
- Managing permissions.
- Configuring services.
- Maintaining environment variables.
- Managing application configuration.
- Applying security policies.
- Managing system updates.

### Example enterprise application

Suppose an organization runs 100 Java microservice instances.

Each server requires:
- Java 17.
- Standard Linux users.
- Application directories.
- Log directories.
- Monitoring agents.
- Required certificates.
- Standard security configurations.

Manually configuring 100 servers is error-prone.

Ansible can automate the configuration consistently.

### Configuration management lifecycle

```text
      Define Desired Configuration
                  |
                  v
          Store in Version Control
                  |
                  v
          Execute Automation
                  |
                  v
          Configure Managed Nodes
                  |
                  v
          Verify Actual State
                  |
                  v
          Detect Configuration Drift
                  |
                  v
          Reconcile Differences
```

### Common configuration management tools

| Tool | Primary purpose |
|---|---|
| Ansible | Agentless configuration management and automation |
| Puppet | Configuration management |
| Chef | Infrastructure and configuration automation |
| Salt | Configuration management and remote execution |
| Terraform | Infrastructure provisioning and lifecycle management |

### Configuration management vs provisioning

| Provisioning | Configuration Management |
|---|---|
| Creates infrastructure | Configures existing infrastructure |
| Creates VM or cloud resources | Installs software and configures services |
| Terraform is widely used | Ansible is widely used |
| Focuses on infrastructure lifecycle | Focuses on system configuration |

---

# 27. Terraform and Ansible Together

In enterprise environments, Terraform and Ansible are often used together.

### Example: Provision and configure a Spring Boot application server

```text
             Git Repository
                   |
                   v
              CI/CD Pipeline
                   |
                   v
                Terraform
                   |
          +--------+--------+
          |        |        |
          v        v        v
         VPC      EC2      Security
                          Groups
                   |
                   v
             Infrastructure Ready
                   |
                   v
                 Ansible
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Install   Configure  Create
       Java      Nginx      Users
                   |
                   v
             Deploy Application
                   |
                   v
             Start Spring Boot
                   |
                   v
             Health Verification
```

### Example deployment responsibilities

**Terraform:**
- Create VPC.
- Create subnets.
- Create EC2 instances.
- Configure security groups.
- Create S3 buckets.
- Provision RDS.

**Ansible:**
- Install Java.
- Configure operating system.
- Create application users.
- Deploy configuration files.
- Install monitoring agents.
- Start application services.

### When should you use which tool?

Use Terraform when you need to create or manage infrastructure resources.

Use Ansible when you need to configure operating systems, install packages, deploy software, or perform operational automation.

For Kubernetes-native workloads, Terraform may provision the cluster and supporting infrastructure, while Kubernetes manifests, Helm, or GitOps tools manage application workloads.

---

# 28. Immutable Infrastructure

## 28.1 What Is Immutable Infrastructure?

Immutable infrastructure is an approach in which existing infrastructure instances are not modified in place after deployment.

When a change is required, a new instance or image is created and deployed. The old instance is replaced after the new one is verified.

### Mutable infrastructure

In mutable infrastructure:
- An existing server is modified.
- Packages are upgraded in place.
- Configuration files are edited.
- Application binaries are replaced.
- The server continues running with accumulated changes.

Problem: Over time, servers may become different from one another.

### Immutable infrastructure

In immutable infrastructure:
- Build a new machine image or container image.
- Deploy the new version.
- Verify its health.
- Route traffic to the new version.
- Remove the old version.

### Architecture comparison

**Mutable approach:**

```text
Existing Server
      |
      v
Install Java Update
      |
      v
Change Configuration
      |
      v
Replace Application
      |
      v
Same Server Continues
```

**Immutable approach:**

```text
       Build New Image
              |
              v
       Deploy New Instance
              |
              v
       Health Verification
              |
              v
        Switch Traffic
              |
              v
        Remove Old Instance
```

### Benefits

- Consistent environments.
- Predictable deployments.
- Easier rollback.
- Reduced configuration drift.
- Better reproducibility.
- Easier scaling.
- Lower risk of server-specific differences.

### Challenges

- Requires image-building automation.
- Requires deployment orchestration.
- May increase temporary infrastructure costs.
- Requires careful stateful data management.
- Requires proper health checks and traffic switching.

### Immutable infrastructure and Docker

Docker images are immutable artifacts in the deployment model.

Instead of modifying a running container manually, build a new image:

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/application.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build:

```bash
docker build -t telecom-service:v2 .
```

Deploy the new version using Kubernetes or another orchestrator.

Do not treat a running container as the place to maintain permanent application changes.

### Immutable infrastructure and Kubernetes

Kubernetes Deployments support controlled replacement of application Pods.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: telecom-service
spec:
  replicas: 3

  selector:
    matchLabels:
      app: telecom-service

  template:
    metadata:
      labels:
        app: telecom-service

    spec:
      containers:
        - name: telecom-service
          image: telecom-service:v2
          ports:
            - containerPort: 8080
```

Updating the image allows Kubernetes to perform a rollout according to the Deployment strategy.

### Important distinction

Immutable infrastructure does not mean that data must be immutable.

For example:
- Application containers can be replaced.
- Database storage must persist.
- S3 objects must remain available.
- Persistent volumes must be managed separately.
- External configuration and secrets must be supplied safely.

Separate application lifecycle from persistent data lifecycle.

---

# 29. Terraform vs Ansible vs Docker vs Kubernetes

These tools solve different problems.

| Tool | Main responsibility | Example |
|---|---|---|
| Terraform | Infrastructure provisioning | Create AWS EC2 and RDS |
| Ansible | Configuration management | Install Java and configure Linux |
| Docker | Containerization | Package Spring Boot application |
| Kubernetes | Container orchestration | Deploy and scale application Pods |
| Helm | Kubernetes package management | Install reusable application charts |
| Jenkins/GitHub Actions | CI/CD automation | Build, test, and deploy application |

### How they work together

```text
             Developer
                 |
                 v
             Git Commit
                 |
                 v
           CI/CD Pipeline
                 |
        +--------+--------+
        |                 |
        v                 v
    Terraform           Docker
        |                 |
        v                 v
  Provision Cloud     Build Image
        |                 |
        v                 v
  Kubernetes Cluster  Image Registry
        |                 |
        +--------+--------+
                 |
                 v
             Kubernetes
                 |
                 v
          Deploy Application
                 |
                 v
          Monitor Application
```

Ansible may also be used to configure hosts or perform deployment automation where needed.

---

# 30. Production Best Practices for Terraform and Ansible

## 30.1 Terraform Best Practices

1. Store infrastructure configuration in Git.
2. Use remote state for team-managed infrastructure.
3. Enable state locking where supported.
4. Encrypt remote state.
5. Restrict state access through IAM.
6. Use separate environments and appropriate isolation.
7. Pin Terraform and provider versions.
8. Use reusable modules.
9. Run `terraform fmt` and `terraform validate`.
10. Review every production plan.
11. Avoid hardcoding credentials.
12. Use secret managers.
13. Avoid unnecessary `depends_on`.
14. Protect critical resources from accidental deletion.
15. Monitor infrastructure drift.
16. Keep modules focused and documented.
17. Use policy-as-code and security scanning.
18. Test infrastructure changes before production.

## 30.2 Ansible Best Practices

1. Use roles for reusable automation.
2. Prefer built-in modules over shell commands.
3. Keep playbooks idempotent.
4. Store playbooks in Git.
5. Separate development and production inventories.
6. Use Ansible Vault or a dedicated secret manager for sensitive data.
7. Use meaningful variable names.
8. Use handlers for controlled service restarts.
9. Test playbooks before production.
10. Use check mode where supported.
11. Limit privilege escalation.
12. Keep tasks small and understandable.
13. Use tags for selective execution.
14. Collect and review execution logs.
15. Validate the final server configuration.

---

# 31. Enterprise Scenario: Deploying a Telecom GRC Platform

Consider an enterprise GRC platform with:
- Spring Boot microservices.
- React frontend.
- Kafka.
- PostgreSQL.
- Redis.
- AWS S3.
- Kubernetes.
- Prometheus and Grafana.

The platform needs separate development, staging, and production environments.

### Infrastructure architecture

```text
                 Git Repository
                       |
                       v
                 CI/CD Pipeline
                       |
              +--------+--------+
              |                 |
              v                 v
          Terraform           Docker
              |                 |
              v                 v
       AWS Infrastructure    Image Build
              |                 |
              v                 v
          VPC / EKS          ECR Registry
              |                 |
              +--------+--------+
                       |
                       v
                  Kubernetes
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
   Spring Boot       Kafka         React UI
   Microservices     Cluster
        |
        +---------------------+
        |                     |
        v                     v
    PostgreSQL              Redis
        |
        v
       AWS S3

              Monitoring
                  |
                  v
           Prometheus/Grafana
```

### Tool responsibilities

| Activity | Tool |
|---|---|
| Create AWS networking | Terraform |
| Provision EKS | Terraform |
| Provision RDS | Terraform |
| Create S3 buckets | Terraform |
| Configure EC2 hosts | Ansible |
| Build Spring Boot image | Docker |
| Store images | Amazon ECR |
| Deploy microservices | Kubernetes |
| Package Kubernetes resources | Helm |
| Automate pipeline | Jenkins/GitHub Actions |
| Monitor workloads | Prometheus/Grafana |

### Example deployment workflow

1. Developer pushes application code.
2. CI pipeline compiles Java code using Maven.
3. Unit and integration tests execute.
4. Docker image is created.
5. Image is pushed to Amazon ECR.
6. Terraform provisions or updates required infrastructure.
7. Kubernetes deploys the new image.
8. Health checks validate the deployment.
9. Monitoring verifies application behavior.
10. Rollback is initiated if deployment validation fails.

**SDE-2 perspective:** Infrastructure code is production code. It needs code review, testing, security controls, versioning, observability, and rollback planning just like application code.

---

# 32. Common Interview Questions and Answers

## Q1. What is Infrastructure as Code?

Infrastructure as Code is a practice where infrastructure is defined and managed using code instead of manually creating resources through cloud consoles. It improves automation, consistency, reproducibility, and auditability.

## Q2. What is Terraform?

Terraform is an IaC tool that uses declarative HCL configuration to provision and manage infrastructure through providers.

## Q3. What is a Terraform provider?

A provider is a plugin that enables Terraform to communicate with an external platform such as AWS, Azure, GCP, or Kubernetes.

## Q4. What is a Terraform resource?

A resource represents an infrastructure object managed by Terraform, such as an EC2 instance, S3 bucket, VPC, or database.

## Q5. What is the difference between variables and outputs?

Variables provide input values to Terraform configurations. Outputs expose useful values generated by the configuration, such as resource IDs and endpoints.

## Q6. Why does Terraform need a state file?

Terraform state maps configuration resources to actual infrastructure objects. It helps Terraform understand what it manages and determine which changes are required.

## Q7. Why should we use remote state?

Remote state provides a centralized state location for teams. It improves collaboration, recovery, and consistency compared with separate local state files.

## Q8. What is state locking?

State locking prevents concurrent Terraform operations from modifying the same state simultaneously, reducing the risk of conflicting updates.

## Q9. What is a Terraform module?

A module is a reusable collection of Terraform configuration files. It helps teams standardize infrastructure and avoid duplication.

## Q10. What is a Terraform workspace?

A workspace maintains a separate state instance for the same Terraform configuration. It is useful for managing similar environments, although it is not a complete security boundary.

## Q11. What is the difference between Terraform plan and apply?

`terraform plan` previews proposed infrastructure changes. `terraform apply` executes the changes.

## Q12. What is infrastructure drift?

Infrastructure drift occurs when actual infrastructure differs from the desired Terraform configuration. Terraform can identify differences through planning and refresh operations.

## Q13. What is Ansible?

Ansible is an automation and configuration management tool used to configure servers, install packages, manage services, and deploy applications.

## Q14. What is the difference between Terraform and Ansible?

Terraform primarily provisions infrastructure resources, while Ansible primarily configures operating systems and software on managed systems.

## Q15. What is Ansible idempotency?

It means that repeatedly running a playbook should maintain the same desired configuration without introducing unnecessary changes.

## Q16. What is an Ansible playbook?

A playbook is a YAML file containing plays and tasks that define automation to execute against managed hosts.

## Q17. What is an Ansible role?

A role organizes reusable automation into directories containing tasks, handlers, variables, templates, and other supporting files.

## Q18. What is immutable infrastructure?

Immutable infrastructure is an approach where deployed infrastructure instances are replaced rather than modified in place. A new version is created, validated, and deployed.

## Q19. Can Terraform and Ansible be used together?

Yes. Terraform can provision EC2 instances and networking, while Ansible installs Java, configures operating systems, deploys configuration files, and starts services.

## Q20. What happens if someone manually changes an AWS resource managed by Terraform?

Terraform may detect the difference during a plan. Depending on the configuration and provider behavior, the plan may propose restoring the declared configuration or replacing the resource. The team should review the difference and decide whether to restore the original configuration or update Terraform to reflect the approved change.

## Q21. What happens if a Terraform state file is lost?

Terraform may lose its mapping between configuration and existing resources. The team should restore the state from a secure backup or remote backend version where possible. If necessary, existing resources can be imported into state using Terraform import workflows. Avoid blindly running apply because Terraform may attempt to recreate existing resources.

## Q22. Is Terraform an immutable infrastructure tool?

Terraform supports infrastructure replacement and lifecycle management, but it does not automatically make every deployment immutable. Immutable infrastructure is an architectural and operational approach that must be implemented through image-based deployment, replacement strategies, and proper data separation.

## Q23. Does Terraform automatically detect every manual change?

No. Terraform detects drift for resources and attributes that its provider can observe and that are represented in its configuration/state. Some external changes, computed attributes, or unsupported fields may not be detected as expected.

## Q24. How do you protect Terraform state?

Use a secure remote backend, encryption at rest, strict access controls, locking, versioning, and secure secret management. Avoid committing state to Git because it can contain sensitive values.

---

# 33. Practical Commands Cheat Sheet

## Terraform

```bash
# Check version
terraform version

# Initialize providers and backend
terraform init

# Format configuration
terraform fmt

# Validate configuration
terraform validate

# Preview changes
terraform plan

# Save execution plan
terraform plan -out=tfplan

# Apply saved plan
terraform apply tfplan

# Apply interactively
terraform apply

# Display outputs
terraform output

# List managed resources
terraform state list

# Inspect a resource
terraform state show RESOURCE_ADDRESS

# List workspaces
terraform workspace list

# Select workspace
terraform workspace select dev

# Destroy managed infrastructure
terraform destroy

# Refresh-only planning
terraform plan -refresh-only
```

## Ansible

```bash
# Check Ansible version
ansible --version

# Test inventory connectivity
ansible all -i inventory.ini -m ping

# Run a playbook
ansible-playbook -i inventory.ini playbook.yml

# Check syntax
ansible-playbook --syntax-check playbook.yml

# Dry-run where supported
ansible-playbook --check playbook.yml

# Run against a specific group
ansible-playbook -i inventory.ini playbook.yml --limit application

# Run selected tags
ansible-playbook playbook.yml --tags deploy

# List inventory hosts
ansible-inventory -i inventory.ini --list
```

---

# 34. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| IaC | Manage infrastructure using code |
| Terraform | Infrastructure provisioning |
| HCL | Terraform configuration language |
| Provider | Connects Terraform to a platform |
| Resource | Infrastructure object |
| Variable | Input to configuration |
| Output | Exposes useful result |
| State | Maps configuration to real resources |
| Remote state | Centralized state storage |
| State locking | Prevents concurrent state modifications |
| Module | Reusable Terraform configuration |
| Workspace | Separate state instance |
| Plan | Preview infrastructure changes |
| Apply | Execute infrastructure changes |
| Drift | Actual infrastructure differs from desired configuration |
| Ansible | Configuration management and automation |
| Inventory | Managed hosts |
| Playbook | YAML automation definition |
| Task | Individual operation |
| Role | Reusable automation structure |
| Handler | Executes when notified |
| Idempotency | Repeated execution maintains desired state |
| Immutable infrastructure | Replace instead of modifying deployed instances |

---

# 35. SDE-2 Interview Preparation Checklist

You should be able to explain and demonstrate the following:

- [ ] Explain Infrastructure as Code and its benefits.
- [ ] Explain declarative vs imperative infrastructure.
- [ ] Explain Terraform architecture and providers.
- [ ] Write a Terraform resource definition.
- [ ] Use variables, outputs, and validation.
- [ ] Explain Terraform state and why it matters.
- [ ] Explain local state vs remote state.
- [ ] Explain state locking and concurrent execution.
- [ ] Create and use reusable Terraform modules.
- [ ] Explain workspaces and environment isolation.
- [ ] Understand `terraform init`, `fmt`, `validate`, `plan`, and `apply`.
- [ ] Explain how Terraform detects infrastructure drift.
- [ ] Explain Ansible architecture and agentless execution.
- [ ] Write a basic Ansible inventory and playbook.
- [ ] Explain Ansible idempotency.
- [ ] Understand variables, templates, handlers, and roles.
- [ ] Explain Terraform vs Ansible.
- [ ] Explain mutable vs immutable infrastructure.
- [ ] Describe an end-to-end infrastructure deployment for a Spring Boot microservice.
- [ ] Explain how IaC fits into CI/CD and Kubernetes deployment workflows.

## What to prioritize for a 5-year Java full-stack / SDE-2 role

**Highest priority:**
1. Terraform fundamentals and resource creation.
2. Variables, outputs, modules, and remote state.
3. State locking and drift detection.
4. Terraform plan/apply workflow.
5. Terraform vs Ansible.
6. Docker/Kubernetes integration.
7. Immutable infrastructure and deployment strategies.

**Practical hands-on exercise:**

Build a small Terraform project that:
- Creates an AWS VPC.
- Creates a subnet and security group.
- Provisions an EC2 instance.
- Uses variables for environment and instance type.
- Exposes the instance IP through an output.
- Stores state remotely.
- Uses a reusable module.

Then write an Ansible playbook to:
- Connect to the EC2 instance.
- Install Java 17.
- Create an application user.
- Create an application directory.
- Deploy a Spring Boot JAR.
- Configure the application as a systemd service.
- Start the service and verify its health endpoint.

If you can explain and demonstrate this workflow, you will have a solid practical foundation in Infrastructure as Code for SDE-2 interviews.

# 16.6 AWS Cloud Engineering

## 1. Introduction to AWS Cloud Engineering

**Amazon Web Services (AWS)** is a cloud computing platform that provides infrastructure, storage, databases, networking, security, messaging, serverless computing, monitoring, and application deployment services.

Instead of purchasing and maintaining physical servers, organizations can provision cloud resources on demand.

### Traditional infrastructure vs AWS

| Traditional infrastructure | AWS cloud |
|---|---|
| Purchase physical servers | Provision EC2 instances |
| Maintain physical networking | Configure VPC and subnets |
| Purchase storage hardware | Use S3 and EBS |
| Maintain database servers | Use RDS and Aurora |
| Manually configure load balancers | Use Elastic Load Balancing |
| Maintain messaging infrastructure | Use SQS and SNS |
| Manually scale servers | Use Auto Scaling |
| Maintain physical data centers | AWS manages underlying facilities |

### Why organizations use AWS

- Scalability.
- High availability.
- Global infrastructure.
- Pay-as-you-go pricing.
- Managed databases.
- Serverless computing.
- Security and access management.
- Disaster recovery.
- Automation and DevOps integration.

### AWS architecture for a Java microservices application

```text
                       Internet
                          |
                          v
                     Route 53
                          |
                          v
                      CloudFront
                          |
                          v
                    Application Load
                       Balancer
                          |
                 +--------+--------+
                 |                 |
                 v                 v
             ECS / EKS          API Gateway
                 |                 |
          +------+-----+           v
          |            |         Lambda
          v            v
       Service A    Service B
          |            |
          +------+-----+
                 |
       +---------+----------+
       |         |          |
       v         v          v
      RDS      Redis       SQS
       |         |          |
       v         v          v
    Database   Cache     Background
                         Processing

       S3: Object storage
       CloudWatch: Monitoring
       CloudTrail: Auditing
       IAM: Access control
       KMS: Encryption
```

---

# 2. AWS Global Infrastructure

AWS operates a global cloud infrastructure that allows applications to run across geographically distributed locations.

The main concepts are:

1. Regions.
2. Availability Zones.
3. Data centers.
4. Edge locations.
5. Regional edge caches.

## 2.1 AWS Regions

A **Region** is a separate geographic area where AWS operates infrastructure.

Examples include:
- Asia Pacific (Mumbai): `ap-south-1`
- Asia Pacific (Singapore): `ap-southeast-1`
- Asia Pacific (Tokyo): `ap-northeast-1`
- US East (N. Virginia): `us-east-1`
- Europe (Ireland): `eu-west-1`

### Why are regions important?

Regions help organizations:
- Deploy applications closer to users.
- Meet data residency requirements.
- Implement disaster recovery.
- Isolate workloads geographically.
- Improve availability through multi-region architecture.

Example:

An Indian enterprise may deploy its primary application in Mumbai and maintain disaster recovery infrastructure in another AWS Region.

The correct region depends on latency, compliance, service availability, and disaster recovery requirements.

## 2.2 Availability Zones (AZs)

An Availability Zone is an isolated location within an AWS Region, consisting of one or more data centers with independent infrastructure.

A region typically contains multiple Availability Zones.

Example:

```text
                AWS Mumbai Region
                     |
          +----------+----------+
          |          |          |
          v          v          v
         AZ-a       AZ-b       AZ-c
          |          |          |
          v          v          v
        EC2        EC2        EC2
        RDS        RDS        RDS
```

### Why use multiple Availability Zones?

Suppose an application runs only in one AZ.

If that AZ experiences a failure, the application may become unavailable.

With multiple AZs:
- Application instances can run in multiple AZs.
- Load balancers distribute traffic.
- Databases can use Multi-AZ configurations.
- Auto Scaling can replace unhealthy instances.

### Region vs Availability Zone

| Region | Availability Zone |
|---|---|
| Geographic AWS area | Isolated location within a region |
| Contains multiple AZs | Belongs to one region |
| Used for geographic distribution | Used for fault isolation |
| Supports multi-region disaster recovery | Supports high availability within a region |

## 2.3 Edge Locations

Edge locations are AWS infrastructure locations used by services such as CloudFront to deliver content closer to users.

Example:

A user in Bengaluru requests a static React application.

Instead of downloading every asset from the origin server, CloudFront may serve cached files from a nearby edge location.

Benefits:
- Lower latency.
- Faster content delivery.
- Reduced origin load.
- Improved user experience.

## 2.4 High Availability vs Disaster Recovery

**High availability (HA):** Keeps an application operational despite certain infrastructure failures.

**Disaster recovery (DR):** Restores application functionality after a major disruption.

| Concept | Example |
|---|---|
| Multi-AZ | Application instances across multiple AZs |
| Multi-region | Primary Mumbai, recovery Singapore |
| Backup | Database snapshots |
| Replication | Replicate database data |
| Failover | Switch traffic to healthy infrastructure |

---

# 3. AWS Identity and Access Management (IAM)

## 3.1 What Is IAM?

AWS IAM is a service used to control who can access AWS resources and what actions they can perform.

It provides:
- Authentication.
- Authorization.
- User management.
- Role management.
- Permission policies.
- Cross-account access.

### IAM components

| Component | Explanation |
|---|---|
| IAM User | Identity for a person or application requiring long-term credentials |
| IAM Group | Collection of IAM users |
| IAM Role | Identity with permissions that can be assumed |
| IAM Policy | JSON document defining permissions |
| Access Key | Programmatic credential |
| MFA | Additional authentication factor |
| Permission Boundary | Maximum permissions an identity policy can grant |

### IAM architecture

```text
               AWS Account
                    |
                    v
                   IAM
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Users     Groups     Roles
          |         |         |
          +---------+---------+
                    |
                    v
                 Policies
                    |
                    v
             AWS Resource Access
```

## 3.2 IAM Policy

An IAM policy defines which actions are allowed or denied on which AWS resources.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-data-bucket/*"
    }
  ]
}
```

This policy allows reading objects from a specific S3 bucket.

### Policy structure

| Field | Purpose |
|---|---|
| `Version` | Policy language version |
| `Statement` | Collection of permission statements |
| `Effect` | Allow or Deny |
| `Action` | AWS operations |
| `Resource` | Target AWS resources |
| `Condition` | Optional conditions for access |

## 3.3 IAM Roles

An IAM role provides temporary credentials to an entity that assumes the role.

Common use cases:
- EC2 accessing S3.
- Lambda accessing DynamoDB.
- ECS tasks accessing Secrets Manager.
- EKS workloads accessing AWS services.
- CI/CD pipelines deploying infrastructure.

### Example: Spring Boot application accessing S3

```text
Spring Boot Application
         |
         v
Running on EC2
         |
         v
EC2 Instance Profile
         |
         v
IAM Role
         |
         v
Temporary AWS Credentials
         |
         v
Amazon S3
```

The application does not need hardcoded access keys.

AWS SDK credential provider chains can retrieve temporary credentials automatically when the workload is configured appropriately.

## 3.4 IAM Best Practices

1. Follow least privilege.
2. Prefer IAM roles over long-lived access keys.
3. Enable MFA for privileged users.
4. Avoid using root account credentials for daily operations.
5. Rotate credentials when long-lived credentials are unavoidable.
6. Use separate IAM roles for applications.
7. Review unused permissions.
8. Use IAM Access Analyzer where appropriate.
9. Restrict production access.
10. Audit IAM activity using CloudTrail.

### Interview question: What is the difference between an IAM user and an IAM role?

An IAM user is an identity that can have long-term credentials. An IAM role is an identity that is assumed to obtain temporary credentials. Roles are generally preferred for applications running on AWS because they avoid embedding long-lived credentials.

---

# 4. Amazon VPC

## 4.1 What Is a VPC?

**Amazon Virtual Private Cloud (VPC)** is a logically isolated virtual network in AWS where you launch resources such as EC2 instances, databases, and load balancers.

A VPC allows you to control:
- IP address ranges.
- Subnets.
- Routing.
- Internet connectivity.
- Network security.
- Network segmentation.

### Example

```text
                 AWS VPC
              10.0.0.0/16
                    |
          +---------+---------+
          |                   |
          v                   v
      Public Subnet       Private Subnet
      10.0.1.0/24         10.0.2.0/24
          |                   |
          v                   v
      Load Balancer        EC2 App
                              |
                              v
                          RDS Database
```

### Why VPC?

Without network isolation and controls, application resources could be unnecessarily exposed.

A VPC provides control over the network environment and allows teams to separate public-facing and internal resources.

---

# 5. Subnets

## 5.1 What Is a Subnet?

A subnet is a range of IP addresses inside a VPC.

Subnets divide a VPC network into smaller logical networks.

Example:

VPC CIDR:

```text
10.0.0.0/16
```

Subnets:

```text
Public Subnet A:  10.0.1.0/24
Public Subnet B:  10.0.2.0/24

Private Subnet A: 10.0.11.0/24
Private Subnet B: 10.0.12.0/24
```

### Public subnet

A subnet is commonly called public when its route table provides a route to an Internet Gateway.

Typical resources:
- Internet-facing Application Load Balancer.
- Internet-facing Network Load Balancer.
- NAT Gateway.

### Private subnet

A private subnet generally does not have a direct route to an Internet Gateway.

Typical resources:
- Spring Boot application instances.
- RDS databases.
- Redis clusters.
- Internal services.

### Public vs private subnet

| Public subnet | Private subnet |
|---|---|
| Has a route to Internet Gateway | No direct Internet Gateway route |
| Can host internet-facing resources | Hosts internal resources |
| May support direct internet connectivity | Uses NAT or private endpoints for required outbound access |
| Example: public ALB | Example: RDS |

**Important:** A public subnet does not automatically make every resource publicly reachable. The resource also needs appropriate addressing, security rules, and other network configuration.

---

# 6. Route Tables

## 6.1 What Is a Route Table?

A route table determines where network traffic is sent.

Each route contains:
- Destination CIDR.
- Target.

Example:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | Local |
| `0.0.0.0/0` | Internet Gateway |

A private subnet may use:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | Local |
| `0.0.0.0/0` | NAT Gateway |

### Public subnet routing

```text
Public Subnet
      |
      v
Route Table
      |
      +---- 10.0.0.0/16 ---> Local VPC
      |
      +---- 0.0.0.0/0 ----> Internet Gateway
```

### Private subnet routing

```text
Private Subnet
      |
      v
Route Table
      |
      +---- 10.0.0.0/16 ---> Local VPC
      |
      +---- 0.0.0.0/0 ----> NAT Gateway
```

Route tables decide routing destinations. Security groups and network ACLs separately control whether traffic is permitted.

---

# 7. Internet Gateway (IGW)

## 7.1 What Is an Internet Gateway?

An Internet Gateway enables communication between a VPC and the public internet.

It must be attached to the VPC.

For a resource to communicate directly with the internet, additional requirements generally include:
- A route to the Internet Gateway.
- A public IPv4 address or appropriate IPv6 configuration.
- Security group permission.
- Network ACL permission.

### Architecture

```text
             Internet
                 |
                 v
          Internet Gateway
                 |
                 v
               VPC
                 |
                 v
           Public Subnet
                 |
                 v
            EC2 Instance
```

### Important point

An Internet Gateway is not a NAT Gateway.

- IGW enables internet connectivity for appropriately configured public resources.
- NAT Gateway enables private IPv4 resources to initiate outbound internet connections without being directly reachable through that NAT path.

---

# 8. NAT Gateway

## 8.1 What Is a NAT Gateway?

A NAT Gateway allows resources in private subnets to initiate outbound IPv4 internet connections without exposing those resources to direct inbound internet connections through the NAT Gateway.

Example:

A private EC2 instance needs to download a software package.

It cannot directly access the public internet through an IGW because its subnet does not have a direct IGW route.

A NAT Gateway provides outbound connectivity.

### Architecture

```text
                 Internet
                     |
                     v
              Internet Gateway
                     |
                     v
                NAT Gateway
                     |
                     v
              Private Subnet
                     |
                     v
                EC2 Instance
                     |
                     v
              Download Package
```

### NAT Gateway requirements

- NAT Gateway is generally deployed in a public subnet.
- It uses an Elastic IP for public IPv4 connectivity.
- Private subnet route tables point to it.
- It provides outbound connectivity for supported traffic.

### NAT Gateway vs Internet Gateway

| NAT Gateway | Internet Gateway |
|---|---|
| Enables outbound IPv4 connectivity for private resources | Enables internet connectivity for VPC resources |
| Deployed in a public subnet | Attached to a VPC |
| Uses NAT translation | Provides VPC internet connectivity |
| Private subnet route targets NAT | Public subnet route targets IGW |
| Does not provide direct unsolicited inbound access to private instances | Supports public-resource connectivity when other conditions are met |

NAT Gateways have availability and data-processing costs. For highly available architectures, deploy NAT Gateways across the required Availability Zones and route each AZ's private subnets appropriately.

For AWS service access, consider VPC endpoints where appropriate to reduce dependence on internet routing.

---

# 9. Security Groups

## 9.1 What Is a Security Group?

A Security Group is a stateful virtual firewall associated with supported AWS network interfaces and resources.

It controls inbound and outbound traffic.

### Example

A Spring Boot application runs on port 8080.

Security group rules:

| Direction | Protocol | Port | Source |
|---|---|---:|---|
| Inbound | TCP | 8080 | Application Load Balancer security group |
| Outbound | TCP | 443 | Approved destinations |

A database security group might allow PostgreSQL traffic only from the application security group.

### Security group architecture

```text
        Internet
            |
            v
      Application LB
            |
      ALB Security Group
            |
            v
       EC2 Application
            |
      App Security Group
            |
            v
       RDS Database
            |
      DB Security Group
```

### Important characteristics

- Stateful.
- Supports allow rules.
- No explicit deny rules.
- Rules can reference other security groups.
- Applied at the resource/network-interface level.

### Stateful meaning

If inbound traffic is allowed, response traffic is automatically allowed by the security group.

You do not need a separate outbound rule solely for the response packet.

---

# 10. Network ACLs (NACLs)

## 10.1 What Is a Network ACL?

A Network Access Control List is a firewall applied at the subnet level.

It controls inbound and outbound traffic for a subnet.

### Characteristics

- Stateless.
- Supports allow and deny rules.
- Rules are evaluated in ascending rule-number order.
- Return traffic must be explicitly permitted.
- Applies to traffic entering or leaving the subnet.

### Security Group vs Network ACL

| Security Group | Network ACL |
|---|---|
| Resource/network-interface level | Subnet level |
| Stateful | Stateless |
| Allow rules only | Allow and deny rules |
| Return traffic automatically allowed | Return traffic must be permitted |
| All applicable allow rules are evaluated together | Rules evaluated by rule number |
| Commonly used as primary workload firewall | Useful as an additional subnet-level control |

### Example

Suppose an EC2 instance communicates with a database.

- Security Group: Allows TCP 5432 from the application security group.
- Network ACL: Must permit the request and the corresponding return traffic, including required ephemeral ports.

### When to use which?

Security groups are usually the primary security mechanism for controlling workload access.

Network ACLs provide an additional subnet-level security layer.

---

# 11. Amazon EC2

## 11.1 What Is EC2?

Amazon Elastic Compute Cloud (EC2) provides virtual machines in AWS.

You can launch EC2 instances to run:
- Spring Boot applications.
- React static hosting.
- Kafka brokers.
- Background workers.
- Nginx.
- Monitoring agents.
- Custom services.

### EC2 components

| Component | Purpose |
|---|---|
| AMI | Machine image used to launch an instance |
| Instance type | CPU, memory, networking capacity |
| EBS | Persistent block storage |
| Security group | Network firewall |
| Key pair | SSH access authentication for supported configurations |
| IAM role | AWS API permissions |
| User data | Bootstrap scripts during launch |
| Elastic IP | Static public IPv4 address |
| ENI | Elastic Network Interface |

### EC2 launch flow

```text
          Select AMI
              |
              v
        Select Instance Type
              |
              v
        Configure VPC/Subnet
              |
              v
        Configure Security Group
              |
              v
        Attach IAM Role
              |
              v
        Configure Storage
              |
              v
        Launch Instance
              |
              v
        Install/Start Application
```

### Example: Spring Boot deployment on EC2

```text
                  Internet
                     |
                     v
              Application LB
                     |
                     v
                EC2 Instance
                     |
                     v
             Java 17 Runtime
                     |
                     v
           Spring Boot Application
                     |
              +------+------+
              |             |
              v             v
             RDS           Redis
```

### EC2 user data

User data can execute bootstrap scripts when an instance launches.

Example:

```bash
#!/bin/bash

dnf install -y java-17-amazon-corretto

mkdir -p /opt/application
```

The exact package command depends on the operating system and AMI.

### EC2 instance families

Common categories:

| Family | Typical purpose |
|---|---|
| General purpose | Balanced CPU and memory |
| Compute optimized | CPU-intensive applications |
| Memory optimized | In-memory processing and large databases |
| Storage optimized | High storage throughput and IOPS |
| Accelerated computing | GPU and specialized hardware workloads |

Choose an instance type based on performance testing and workload characteristics, not only CPU count.

---

# 12. Auto Scaling Groups (ASG)

## 12.1 What Is an Auto Scaling Group?

An Auto Scaling Group automatically maintains and adjusts the number of EC2 instances based on configured capacity and scaling policies.

It supports:
- Automatic replacement of unhealthy instances.
- Horizontal scaling.
- Capacity management.
- High availability across Availability Zones.

### Architecture

```text
              Application Load Balancer
                         |
              +----------+----------+
              |          |          |
              v          v          v
             EC2        EC2        EC2
              \          |          /
               \         |         /
                Auto Scaling Group
                         |
                         v
                 Scaling Policies
                         |
                 CPU / Metrics /
                  Schedules
```

### Important configuration

| Property | Meaning |
|---|---|
| Minimum capacity | Minimum number of instances |
| Desired capacity | Target number of instances |
| Maximum capacity | Maximum number of instances |
| Launch template | Defines instance configuration |
| Health check | Identifies unhealthy instances |
| Scaling policy | Defines when capacity changes |

### Scaling policies

**Target tracking:** Maintains a target metric, such as average CPU utilization.

**Step scaling:** Adds or removes capacity based on metric thresholds and adjustment steps.

**Scheduled scaling:** Adjusts capacity at predetermined times.

**Predictive scaling:** Uses historical patterns to forecast capacity requirements.

### Example

An application usually runs on two EC2 instances.

During a large traffic spike, CPU utilization increases.

The Auto Scaling Group launches additional instances based on the scaling policy.

When traffic decreases, instances can be removed while respecting minimum capacity and scaling behavior.

### Horizontal vs vertical scaling

| Horizontal scaling | Vertical scaling |
|---|---|
| Add more instances | Increase instance size |
| Improves distribution and fault tolerance | Increases capacity of one machine |
| Common with ASG | Requires instance resizing or replacement |
| Often preferred for stateless services | Useful for workloads that need larger individual machines |

---

# 13. Elastic Load Balancing (ELB)

## 13.1 What Is Elastic Load Balancing?

Elastic Load Balancing automatically distributes incoming traffic across multiple registered targets.

Targets can include:
- EC2 instances.
- Containers.
- IP addresses.
- Lambda functions, depending on load balancer type.

### Why load balancing?

Without a load balancer:

```text
User Requests
      |
      v
Single EC2 Instance
```

If the instance fails or becomes overloaded, users may experience service disruption.

With a load balancer:

```text
                 Users
                   |
                   v
              Load Balancer
                   |
          +--------+--------+
          |        |        |
          v        v        v
         EC2      EC2      EC2
          A        B        C
```

Benefits:
- Traffic distribution.
- Health checks.
- High availability.
- Scalability.
- Improved fault tolerance.
- TLS termination, depending on configuration.

## 13.2 Types of Elastic Load Balancers

AWS provides three major load balancer types:

1. Application Load Balancer (ALB).
2. Network Load Balancer (NLB).
3. Gateway Load Balancer (GWLB).

---

# 14. ALB vs NLB

## 14.1 Application Load Balancer (ALB)

ALB operates at Layer 7 of the OSI model: the application layer.

It supports HTTP and HTTPS traffic and can make routing decisions based on application-level information.

Examples:
- URL path.
- Hostname.
- HTTP headers.
- Query strings.
- HTTP methods, through supported listener rules.

### ALB architecture

```text
                 User
                   |
                   v
             Application LB
                   |
          +--------+--------+
          |                 |
          v                 v
       /users             /orders
          |                 |
          v                 v
     User Service       Order Service
```

Example routing:

| Request | Target |
|---|---|
| `/users/*` | User Service |
| `/orders/*` | Order Service |
| `api.company.com` | Backend API |
| `admin.company.com` | Admin Service |

### Common use cases

- REST APIs.
- Microservices.
- Web applications.
- HTTP/HTTPS routing.
- Containerized applications.

## 14.2 Network Load Balancer (NLB)

NLB primarily operates at Layer 4.

It handles TCP, TLS, UDP, and other supported network-level traffic patterns.

It is designed for high performance, low latency, and large-scale connection handling.

### NLB architecture

```text
                Client
                   |
                   v
             Network LB
                   |
          +--------+--------+
          |        |        |
          v        v        v
         TCP      TCP      TCP
          |        |        |
          v        v        v
        Server   Server   Server
           A       B        C
```

### Common use cases

- TCP applications.
- High-throughput network traffic.
- Low-latency workloads.
- Static IP requirements.
- Protocols not based on HTTP.

## 14.3 ALB vs NLB comparison

| Feature | ALB | NLB |
|---|---|---|
| OSI layer | Layer 7 | Layer 4 |
| Main protocols | HTTP/HTTPS | TCP, TLS, UDP and supported L4 protocols |
| Routing | Content-based | Network-level |
| Path routing | Yes | No |
| Host routing | Yes | No |
| Static IP | Not generally per-AZ static IP in the same way as NLB | Supports static IPs per enabled AZ |
| WebSocket | Supports | Supports TCP-based connections |
| Use case | Web applications and APIs | High-performance network workloads |
| TLS handling | Listener TLS termination | Supports TLS listeners and pass-through patterns depending on configuration |

### Interview answer

ALB is used when we need application-level routing, such as routing `/users` to the user microservice and `/orders` to the order microservice.

NLB is used when we need high-performance Layer 4 load balancing, TCP/UDP traffic handling, or static IP addresses.

---

# 15. Amazon S3

## 15.1 What Is Amazon S3?

Amazon Simple Storage Service (S3) is an object storage service used to store and retrieve files and unstructured data.

Examples:
- Images.
- Videos.
- Documents.
- Reports.
- CSV files.
- Application logs.
- Backups.
- ML datasets.
- Generated AI files.

### S3 concepts

| Component | Explanation |
|---|---|
| Bucket | Container for objects |
| Object | Stored file and its metadata |
| Key | Unique object identifier within a bucket |
| Region | Location where bucket is created |
| Versioning | Keeps multiple versions of objects |
| Lifecycle policy | Automates object transitions and expiration |
| Storage class | Determines storage and access characteristics |
| Bucket policy | Resource-based access policy |

### S3 architecture

```text
             Spring Boot Application
                       |
                       v
                   AWS SDK
                       |
                       v
                  S3 Bucket
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Reports       Images       Documents
        CSV           PNG           PDF
```

### Upload file using Spring Boot

A simplified AWS SDK for Java example:

```java
@Service
public class S3StorageService {

    private final S3Client s3Client;

    public S3StorageService(S3Client s3Client) {
        this.s3Client = s3Client;
    }

    public void upload(
            String bucket,
            String key,
            Path filePath) {

        PutObjectRequest request = PutObjectRequest.builder()
                .bucket(bucket)
                .key(key)
                .build();

        s3Client.putObject(
                request,
                RequestBody.fromFile(filePath)
        );
    }
}
```

The AWS SDK client should use an appropriate credential provider, such as an IAM role, rather than hardcoded credentials.

### S3 presigned URLs

A presigned URL allows a client to upload or download an object for a limited period without making the bucket public.

Typical flow:

```text
React Application
       |
       v
Spring Boot API
       |
       v
Generate Presigned URL
       |
       v
Return URL to React
       |
       v
React Uploads Directly to S3
       |
       v
S3 Stores Object
```

Benefits:
- Reduces backend bandwidth.
- Supports large file uploads.
- Avoids exposing permanent credentials.
- Provides time-limited access.

### S3 storage classes

| Storage class | Typical use |
|---|---|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Data with changing or unpredictable access |
| S3 Standard-IA | Infrequently accessed data |
| S3 One Zone-IA | Infrequent access where single-AZ storage is acceptable |
| S3 Glacier Instant Retrieval | Archive data requiring immediate retrieval |
| S3 Glacier Flexible Retrieval | Archive data with retrieval delay |
| S3 Glacier Deep Archive | Long-term archival with longer retrieval times |

### S3 security

- Block Public Access.
- Use IAM and bucket policies.
- Enable encryption.
- Use KMS when customer-managed key control is needed.
- Enable versioning for recovery.
- Use lifecycle policies.
- Enable access logging or suitable audit controls.
- Apply least-privilege permissions.

### Important S3 interview point

S3 is object storage, not a traditional filesystem or block storage device.

---

# 16. Amazon RDS

## 16.1 What Is RDS?

Amazon Relational Database Service (RDS) is a managed relational database service.

AWS manages many operational responsibilities such as:
- Database provisioning.
- Automated backups.
- Software patching options.
- Monitoring integration.
- Maintenance operations.
- Multi-AZ deployment options.

Supported database engines include:
- PostgreSQL.
- MySQL.
- MariaDB.
- Oracle.
- Microsoft SQL Server.
- Db2.

### RDS architecture

```text
          Spring Boot Services
                   |
                   v
              RDS Endpoint
                   |
                   v
            Primary Database
                   |
           +-------+-------+
           |               |
           v               v
       Storage         Standby AZ
                           |
                           v
                     High Availability
```

The exact architecture depends on the selected RDS deployment configuration.

### RDS Multi-AZ

Multi-AZ improves database availability.

In a typical Multi-AZ DB instance deployment:
- Primary database runs in one AZ.
- Standby replica is maintained in another AZ.
- Synchronous replication is used for the supported deployment model.
- AWS can perform failover when the primary becomes unavailable.

Applications connect using the database endpoint and should be designed to handle connection interruptions during failover.

### Read replicas

Read replicas help scale read workloads.

```text
             Application
                  |
                  v
             Primary RDS
                  |
           Asynchronous Replication
              /         \
             v           v
        Read Replica  Read Replica
```

Applications can send:
- Writes to the primary.
- Suitable reads to read replicas.

Replication lag means a read replica may not immediately reflect the latest write.

### Multi-AZ vs Read Replica

| Multi-AZ | Read Replica |
|---|---|
| Primarily high availability | Primarily read scaling |
| Supports failover | Can serve read traffic |
| Typically synchronous in traditional Multi-AZ DB instance deployments | Generally asynchronous replication |
| Standby generally not used for normal read traffic | Read replicas can accept read traffic |
| Protects against certain AZ failures | Helps distribute read workload |

RDS also offers newer Multi-AZ deployment options with different architecture and performance characteristics. Understand the specific deployment type when designing a system.

### Spring Boot connection example

```yaml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST}:5432/grcdb
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 20
```

Store credentials in Secrets Manager or another approved secret store rather than committing them to configuration files.

---

# 17. Amazon Aurora

## 17.1 What Is Amazon Aurora?

Amazon Aurora is a relational database service compatible with PostgreSQL and MySQL.

It is designed for high availability, performance, and distributed storage.

### Aurora architecture

```text
             Spring Boot Application
                       |
                       v
                 Aurora Endpoint
                       |
                       v
                  Writer Node
                       |
                       v
                Distributed Storage
                       |
            +----------+----------+
            |                     |
            v                     v
       Reader Node 1          Reader Node 2
```

Aurora separates compute from its distributed storage layer.

### Aurora components

- DB cluster.
- Writer instance.
- Reader instances.
- Cluster endpoint.
- Reader endpoint.
- Distributed storage.

### Writer endpoint

Used for write operations and reads directed to the writer.

### Reader endpoint

Distributes connections across available Aurora reader instances.

### Aurora vs RDS

| RDS | Aurora |
|---|---|
| Managed relational database service | Managed relational database engine |
| Supports multiple database engines | MySQL-compatible and PostgreSQL-compatible |
| Uses engine-specific storage and architecture | Uses distributed cluster storage architecture |
| Multi-AZ and read replicas supported depending on engine | Cluster-based writer and reader architecture |
| Suitable for many relational workloads | Useful for workloads needing Aurora's performance and availability characteristics |

**Important:** Aurora is part of the Amazon RDS family of managed database services, but it has a distinct storage and cluster architecture.

---

# 18. Amazon DynamoDB

## 18.1 What Is DynamoDB?

Amazon DynamoDB is a fully managed NoSQL key-value and document database.

It is designed for low-latency access at scale.

### DynamoDB characteristics

- NoSQL database.
- Managed service.
- Partition-based storage.
- Flexible item attributes.
- Primary key-based access.
- Secondary indexes.
- On-demand and provisioned capacity modes.
- Streams integration.
- TTL support.
- Transactions support.

### DynamoDB data model

DynamoDB stores data as items inside tables.

Example:

```json
{
  "userId": "U101",
  "name": "Rahul",
  "email": "rahul@example.com",
  "status": "ACTIVE"
}
```

### Primary key types

**Partition key:** Determines the logical partitioning and access distribution.

**Composite primary key:** Uses a partition key and sort key.

Example:

```text
Table: DeviceMetrics

Partition Key: deviceId
Sort Key: timestamp
```

Example items:

| deviceId | timestamp | CPU |
|---|---|---:|
| D101 | 10:00 | 65 |
| D101 | 10:05 | 72 |
| D102 | 10:00 | 40 |

This design makes it efficient to query a device's metrics by its partition key and sort key.

### Secondary indexes

**Global Secondary Index (GSI):** Supports alternative key-based query patterns and has its own partition key and optional sort key.

**Local Secondary Index (LSI):** Uses the same partition key as the base table but a different sort key.

### DynamoDB capacity modes

| Mode | Explanation |
|---|---|
| On-demand | Automatically handles traffic without capacity planning |
| Provisioned | Capacity is configured and can use auto scaling |

### DynamoDB vs RDS

| DynamoDB | RDS |
|---|---|
| NoSQL | Relational |
| Key-value/document model | Tables and relationships |
| Designed for key-based access patterns | Supports relational queries and joins |
| Managed horizontal scaling characteristics | Scaling depends on engine and deployment |
| Flexible item attributes | Structured relational schema |
| No traditional SQL joins | SQL joins supported by relational engines |

### When to use DynamoDB?

Good use cases:
- User session data.
- Device state.
- High-volume key-value access.
- IoT metadata.
- Shopping cart data.
- Event deduplication records.

Do not choose DynamoDB simply because it is NoSQL. Model the expected access patterns first.

---

# 19. Amazon ElastiCache

## 19.1 What Is ElastiCache?

Amazon ElastiCache is a managed in-memory caching service.

It supports engines such as:
- Redis OSS.
- Memcached.

AWS also provides Valkey-compatible ElastiCache offerings.

### Why caching?

Suppose a dashboard frequently requests device metadata from PostgreSQL.

Without caching:

```text
Client
  |
  v
Spring Boot
  |
  v
PostgreSQL
```

Every request hits the database.

With caching:

```text
Client
  |
  v
Spring Boot
  |
  v
Redis Cache
  |
  +---- Cache Hit ----> Return Data
  |
  +---- Cache Miss ---> PostgreSQL
                              |
                              v
                         Store in Redis
```

### Common use cases

- Frequently accessed reference data.
- Session storage.
- Rate limiting.
- Distributed coordination.
- Temporary application state.
- Dashboard metrics.

### Spring Boot Redis example

```java
@Service
public class DeviceService {

    private final RedisTemplate<String, Device> redisTemplate;

    public DeviceService(
            RedisTemplate<String, Device> redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public Device getDevice(String deviceId) {

        String key = "device:" + deviceId;

        Device cached = redisTemplate.opsForValue().get(key);

        if (cached != null) {
            return cached;
        }

        Device device = loadDeviceFromDatabase(deviceId);

        redisTemplate.opsForValue()
                .set(key, device, Duration.ofMinutes(10));

        return device;
    }

    private Device loadDeviceFromDatabase(String deviceId) {
        // Repository call
        return new Device();
    }
}
```

This is illustrative; production code should also handle serialization, cache failures, invalidation, and stampede prevention.

### Cache invalidation

Suppose device metadata changes in PostgreSQL.

The corresponding cache entry must be updated or invalidated.

Common strategies:
- TTL-based expiration.
- Cache-aside.
- Write-through.
- Event-driven invalidation.
- Versioned cache keys.

### Important interview point

Redis is not automatically the source of truth for application data. For many application architectures, the relational database remains the system of record while Redis acts as a cache.

---

# 20. Amazon SQS

## 20.1 What Is SQS?

Amazon Simple Queue Service (SQS) is a fully managed message queuing service used for asynchronous communication between application components.

It decouples producers from consumers.

### Example

A telecom application receives 10,000 device events.

Instead of processing all events synchronously, the API places messages in SQS.

Background workers process them independently.

### Architecture

```text
         Spring Boot API
                |
                v
             SQS Queue
                |
        +-------+-------+
        |       |       |
        v       v       v
      Worker  Worker  Worker
        A       B       C
        |       |       |
        +-------+-------+
                |
                v
             Database
```

### SQS queue types

**Standard Queue:**
- Very high throughput.
- At-least-once delivery.
- Best-effort ordering.

**FIFO Queue:**
- Ordering within message groups.
- Deduplication capabilities.
- Exactly-once processing semantics within the supported SQS FIFO send/deduplication model.

Even with FIFO, application-level idempotency remains important because downstream side effects and retries can still produce duplicate effects.

### Important SQS concepts

| Concept | Explanation |
|---|---|
| Message | Unit of data |
| Queue | Stores messages |
| Producer | Sends messages |
| Consumer | Receives and processes messages |
| Visibility timeout | Time during which a received message is hidden from other consumers |
| Retention period | How long messages remain in queue |
| Dead-letter queue | Holds messages that exceed configured receive attempts |
| Long polling | Waits for messages rather than repeatedly making empty requests |
| Message attributes | Metadata associated with messages |

### Visibility timeout

Suppose a consumer receives a message.

SQS temporarily hides that message from other consumers.

If processing succeeds, the consumer deletes the message.

If processing fails and the message is not deleted, it becomes visible again after the visibility timeout expires.

### SQS processing flow

```text
Producer
   |
   v
Send Message
   |
   v
SQS Queue
   |
   v
Consumer Receives Message
   |
   v
Process Message
   |
   +------ Success ------> Delete Message
   |
   +------ Failure ------> Message Reappears
                                  |
                                  v
                            Retry Attempts
                                  |
                                  v
                              DLQ
```

### SQS best practices

- Make consumers idempotent.
- Configure visibility timeout appropriately.
- Use DLQs.
- Monitor queue depth and age of oldest message.
- Use long polling.
- Handle retries carefully.
- Scale consumers according to backlog.
- Avoid putting large payloads directly into messages; use S3 for large files and send references.

### Interview question: Why do we need SQS?

SQS decouples services and allows asynchronous processing. It absorbs traffic spikes, improves fault isolation, and enables consumers to process messages independently.

---

# 21. Amazon SNS

## 21.1 What Is SNS?

Amazon Simple Notification Service (SNS) is a managed publish-subscribe messaging service.

It allows a publisher to send a message to a topic, which can distribute that message to multiple subscribers.

### Architecture

```text
              Publisher
                  |
                  v
               SNS Topic
                  |
        +---------+---------+
        |         |         |
        v         v         v
       SQS      Lambda     Email
       Queue    Function   Subscriber
```

### Common use cases

- Notifications.
- Event fan-out.
- Application alerts.
- Email/SMS integrations.
- Decoupled event distribution.

### SNS vs SQS

| SNS | SQS |
|---|---|
| Publish-subscribe | Message queue |
| One-to-many distribution | Consumer-based queue processing |
| Push-based delivery to supported subscribers | Consumers poll for messages |
| Topic-based | Queue-based |
| Useful for event fan-out | Useful for asynchronous work processing |

### SNS + SQS fan-out

Suppose a new compliance report is generated.

Multiple services need to process it:
- Audit service.
- Notification service.
- Analytics service.

```text
             Report Generated
                    |
                    v
                 SNS Topic
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Audit      Email     Analytics
       Queue      Queue      Queue
          |         |         |
          v         v         v
       Consumer  Consumer  Consumer
```

Each consumer processes the event independently.

This pattern prevents one consumer from controlling the processing speed of all other consumers.

---

# 22. Amazon EventBridge

## 22.1 What Is EventBridge?

Amazon EventBridge is a serverless event bus service that routes events from AWS services, custom applications, and supported SaaS integrations to configured targets.

It is commonly used for event-driven architectures.

### Example

When an S3 object is created, EventBridge can route the event to:
- Lambda.
- SQS.
- Step Functions.
- Another supported target.

### Architecture

```text
           AWS Services
                |
                v
          EventBridge Bus
                |
          Event Rules
                |
       +--------+--------+
       |        |        |
       v        v        v
     Lambda    SQS    Step Functions
```

### EventBridge concepts

| Concept | Explanation |
|---|---|
| Event bus | Receives and routes events |
| Event | Describes something that happened |
| Rule | Matches events based on a pattern or schedule |
| Target | Destination for matched events |
| Schema registry | Helps discover and manage event schemas |
| Archive/replay | Supports storing and replaying eligible events |

### Example event

```json
{
  "source": "telecom.inventory",
  "detail-type": "DeviceRegistered",
  "detail": {
    "deviceId": "D101",
    "region": "south",
    "status": "ACTIVE"
  }
}
```

### EventBridge vs SNS vs SQS

| Feature | EventBridge | SNS | SQS |
|---|---|---|---|
| Main purpose | Event routing | Publish-subscribe | Message queue |
| Filtering | Advanced event pattern matching | Subscription filter policies | Consumer-side filtering |
| Delivery model | Routes events to targets | Push-based fan-out | Poll-based consumption |
| Scheduled events | Yes | Not its primary purpose | Not its primary purpose |
| Event archive/replay | Supported | Not equivalent to EventBridge archive/replay | Messages retained for configured period |
| Common use | Event-driven workflows | Notifications/fan-out | Reliable asynchronous work |

### Important interview point

Use SQS when you need durable queued work and consumer-controlled processing.

Use SNS when you need to broadcast messages to multiple subscribers.

Use EventBridge when you need flexible event routing, event pattern matching, AWS service integration, and scheduled events.

---

# 23. AWS Lambda

## 23.1 What Is AWS Lambda?

AWS Lambda is a serverless compute service that executes code in response to events.

You do not manage the underlying servers.

You provide:
- Function code.
- Runtime.
- Memory configuration.
- Timeout.
- IAM execution role.
- Event source or trigger.

### Lambda architecture

```text
        Event Source
             |
     +-------+-------+
     |       |       |
     v       v       v
    S3      SQS   API Gateway
     |       |       |
     +-------+-------+
             |
             v
          Lambda
             |
       +-----+-----+
       |     |     |
       v     v     v
      S3    RDS   DynamoDB
```

### Supported runtimes

Lambda supports multiple managed runtimes, including Java, Python, Node.js, and others, with runtime availability changing over time.

### Java Lambda example

```java
public class HelloHandler
        implements RequestHandler<String, String> {

    @Override
    public String handleRequest(
            String input,
            Context context) {

        context.getLogger().log("Received: " + input);

        return "Hello " + input;
    }
}
```

### Lambda execution lifecycle

1. Event triggers function execution.
2. Lambda prepares an execution environment.
3. Handler executes.
4. Function returns a result or error.
5. Execution environment may be reused for subsequent invocations.

### Cold start

A cold start occurs when Lambda must initialize a new execution environment before handling an invocation.

Factors include:
- Runtime.
- Package size.
- Initialization code.
- Dependencies.
- Memory configuration.
- VPC networking configuration.
- Runtime and platform behavior.

### Lambda best practices

- Keep functions focused.
- Reuse SDK clients where appropriate.
- Use IAM execution roles.
- Avoid storing secrets in code.
- Configure timeouts and memory.
- Make processing idempotent.
- Monitor failures and duration.
- Use concurrency controls.
- Avoid assuming the execution environment is permanent.
- Design for retries and duplicate event delivery.

### Lambda vs EC2

| Lambda | EC2 |
|---|---|
| Serverless execution | Virtual machine |
| Event-driven | Continuous or scheduled workloads |
| AWS manages execution infrastructure | User manages operating system and application runtime |
| Billing based on invocation and configured resources | Instance-based billing |
| Execution time limits apply | Long-running processes supported |
| Automatic scaling within service limits | Scaling requires configuration such as ASG |

---

# 24. Amazon API Gateway

## 24.1 What Is API Gateway?

Amazon API Gateway is a managed service for creating, publishing, securing, monitoring, and managing APIs.

It supports API types such as:
- REST APIs.
- HTTP APIs.
- WebSocket APIs.

### Architecture

```text
             React Frontend
                    |
                    v
               API Gateway
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Lambda    HTTP API   Other
                 Backend    Targets
                    |
                    v
              Spring Boot
              Microservices
```

### Responsibilities

- API routing.
- Authentication and authorization integration.
- Throttling.
- Request and response transformations.
- API versioning and stages.
- Monitoring.
- Usage plans and API keys for supported API types.

API keys should not be treated as user authentication credentials.

### Example

```text
GET /devices
       |
       v
API Gateway
       |
       v
Spring Boot Device Service
       |
       v
PostgreSQL
```

### API Gateway vs Application Load Balancer

| API Gateway | ALB |
|---|---|
| API management service | Application load balancer |
| API-focused features | Traffic distribution and HTTP routing |
| Supports API stages and API management features | Routes to configured targets |
| Supports Lambda integration | Supports Lambda targets for ALB |
| Supports API throttling and authorization integrations | Supports listener rules and selected authentication integrations |
| Suitable for managed public APIs | Suitable for application traffic distribution |

### When to use API Gateway?

- Exposing managed public APIs.
- Lambda-backed APIs.
- API throttling.
- API lifecycle management.
- WebSocket APIs.
- API authentication and authorization integrations.

---

# 25. Amazon ECR

## 25.1 What Is ECR?

Amazon Elastic Container Registry (ECR) is a managed container image registry.

It stores Docker and OCI-compatible container images.

### Architecture

```text
        Developer
            |
            v
       Docker Build
            |
            v
        Docker Image
            |
            v
          ECR
            |
      +-----+-----+
      |           |
      v           v
     ECS         EKS
      |           |
      v           v
   Containers   Pods
```

### Common operations

Authenticate:

```bash
aws ecr get-login-password --region ap-south-1 \
  | docker login \
    --username AWS \
    --password-stdin ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com
```

Build image:

```bash
docker build -t telecom-service:1.0 .
```

Tag image:

```bash
docker tag telecom-service:1.0 \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/telecom-service:1.0
```

Push image:

```bash
docker push \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/telecom-service:1.0
```

### ECR features

- Private container image repositories.
- Image scanning options.
- Lifecycle policies.
- IAM-based access control.
- Image tags.
- Image replication options.

### Production recommendation

Use immutable image tags or image digests for production deployments.

Avoid relying only on a mutable tag such as `latest`, because the same tag can point to different image content over time.

---

# 26. Amazon ECS

## 26.1 What Is ECS?

Amazon Elastic Container Service (ECS) is a managed container orchestration service.

It helps deploy, run, and scale containers.

### ECS components

| Component | Purpose |
|---|---|
| Cluster | Logical grouping of capacity and services |
| Task Definition | Blueprint for containers |
| Task | Running instance of a task definition |
| Service | Maintains desired number of tasks |
| Container Instance | EC2 capacity registered with ECS |
| Capacity Provider | Connects ECS workloads to compute capacity |

ECS supports launch options such as:
- AWS Fargate.
- EC2 launch type.

### ECS architecture

```text
                 ECS Cluster
                     |
          +----------+----------+
          |                     |
          v                     v
      ECS Service A         ECS Service B
          |                     |
          v                     v
       Tasks                 Tasks
          |                     |
          v                     v
      Container             Container
          |                     |
          +----------+----------+
                     |
                     v
                    ECR
```

### ECS on Fargate

With Fargate:
- AWS manages the underlying compute infrastructure.
- You define task resources.
- You deploy containers without managing EC2 worker instances.

### ECS on EC2

With ECS on EC2:
- You manage or configure the EC2 capacity.
- ECS schedules tasks onto available capacity.
- You have more control over the underlying compute instances.

### ECS task definition example

A simplified JSON task definition:

```json
{
  "family": "telecom-service",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "containerDefinitions": [
    {
      "name": "telecom-service",
      "image": "ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/telecom-service:1.0",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 8080,
          "protocol": "tcp"
        }
      ]
    }
  ]
}
```

### ECS vs EKS

| ECS | EKS |
|---|---|
| AWS-native container orchestration | Managed Kubernetes |
| AWS-specific service model | Kubernetes API and ecosystem |
| Task definitions and services | Pods, Deployments, Services |
| Simpler AWS-native integration | Kubernetes flexibility and portability |
| Fargate and EC2 capacity | Managed node groups, self-managed nodes, and Fargate options |

---

# 27. Amazon EKS

## 27.1 What Is EKS?

Amazon Elastic Kubernetes Service (EKS) is a managed Kubernetes service.

AWS manages the Kubernetes control plane, while you choose how to run and manage worker capacity.

### EKS architecture

```text
                 EKS Cluster
                      |
              Kubernetes Control Plane
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
    API Server     Scheduler      etcd
                      |
                      v
                Worker Capacity
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Pod A       Pod B       Pod C
          |           |           |
          v           v           v
       Service     Service     Service
```

### Important components

- Control plane.
- API Server.
- Scheduler.
- Controller Manager.
- etcd.
- Worker nodes or Fargate compute.
- Pods.
- Deployments.
- Services.
- Ingress or Gateway API integrations.

### EKS deployment flow

```text
Developer
    |
    v
Build Docker Image
    |
    v
Push to ECR
    |
    v
Update Kubernetes Deployment
    |
    v
EKS Schedules Pods
    |
    v
Pods Pull Image from ECR
    |
    v
Application Starts
    |
    v
Service / Load Balancer Exposes App
```

### ECS vs EKS: Which should you choose?

Choose ECS when:
- You want AWS-native container orchestration.
- You do not need the Kubernetes ecosystem.
- Simplicity is important.

Choose EKS when:
- Your organization already uses Kubernetes.
- You need Kubernetes APIs and ecosystem tools.
- You need Kubernetes-based deployment and operational patterns.
- Portability across Kubernetes environments is valuable.

EKS offers Kubernetes compatibility but still involves AWS-specific networking, identity, storage, and operational considerations.

---

# 28. Amazon CloudWatch

## 28.1 What Is CloudWatch?

Amazon CloudWatch is an AWS monitoring and observability service.

It collects and manages:
- Metrics.
- Logs.
- Alarms.
- Dashboards.
- Events and operational signals.

### CloudWatch architecture

```text
          AWS Resources
               |
      +--------+--------+
      |        |        |
      v        v        v
     EC2      RDS      Lambda
      |        |        |
      +--------+--------+
               |
               v
           CloudWatch
               |
      +--------+--------+
      |        |        |
      v        v        v
    Metrics   Logs    Alarms
      |        |        |
      +--------+--------+
               |
               v
         Dashboards/Alerts
```

### CloudWatch Metrics

Examples:
- EC2 CPU utilization.
- Network traffic.
- RDS database connections.
- Lambda invocation count.
- Lambda duration.
- SQS queue depth.

### CloudWatch Logs

Applications can send logs to CloudWatch Logs.

Example Spring Boot log:

```text
2026-12-13 10:15:30 ERROR
DeviceService - Database connection timeout
```

Logs can be organized into:
- Log groups.
- Log streams.
- Events.

### CloudWatch Alarms

An alarm monitors a metric against a configured condition.

Example:

```text
IF EC2 CPU Utilization > 80%
FOR 5 minutes
THEN trigger alarm
```

The alarm can trigger supported actions such as SNS notifications or Auto Scaling policies.

### CloudWatch vs Prometheus/Grafana

| CloudWatch | Prometheus/Grafana |
|---|---|
| AWS-native monitoring | Common open-source observability stack |
| Integrates with AWS services | Commonly uses exporters and instrumentation |
| Logs, metrics, alarms | Metrics collection, querying, dashboards |
| Managed service | Can be self-managed or managed |
| Strong AWS integration | Broad ecosystem across infrastructure and applications |

### Spring Boot monitoring

Spring Boot Actuator and Micrometer can expose application metrics.

A monitoring architecture may look like:

```text
Spring Boot
     |
     v
Actuator + Micrometer
     |
     v
CloudWatch Agent / Integration
     |
     v
CloudWatch Metrics
     |
     v
Alarms and Dashboards
```

The exact integration depends on the deployment environment and monitoring agent or exporter configuration.

---

# 29. AWS CloudTrail

## 29.1 What Is CloudTrail?

AWS CloudTrail records AWS account activity, particularly API activity.

It helps answer:
- Who performed an action?
- Which AWS API was called?
- When did it happen?
- From which identity or source?
- Which resource was affected?

### Example

Suppose someone deletes an S3 bucket policy.

CloudTrail can help identify:
- The API operation.
- The identity that performed it.
- The time of the event.
- Relevant request details.

### CloudTrail architecture

```text
          AWS Account Activity
                   |
                   v
               CloudTrail
                   |
                   v
             Event Records
                   |
          +--------+--------+
          |                 |
          v                 v
       S3 Storage       CloudWatch
                            |
                            v
                       Alerts/SIEM
```

### CloudTrail vs CloudWatch

| CloudTrail | CloudWatch |
|---|---|
| Records AWS account/API activity | Monitors operational metrics and logs |
| Focuses on auditing and governance | Focuses on monitoring and observability |
| Answers who performed an AWS action | Answers how the application/infrastructure is performing |
| Tracks management events and configured data events | Collects metrics, logs, and alarms |

### Interview example

CloudWatch can alert when EC2 CPU utilization is high.

CloudTrail can help investigate who modified the EC2 security group.

---

# 30. AWS Key Management Service (KMS)

## 30.1 What Is KMS?

AWS Key Management Service is a managed service for creating and managing cryptographic keys.

It is used to encrypt and decrypt data through supported AWS integrations and APIs.

### Common use cases

- S3 encryption.
- RDS encryption.
- EBS volume encryption.
- Secrets Manager encryption.
- Application-level encryption.
- Data key generation.

### KMS concepts

| Concept | Explanation |
|---|---|
| KMS Key | Logical cryptographic key resource |
| Key Policy | Defines key access permissions |
| Grant | Delegates specific key permissions |
| Encryption Context | Optional authenticated metadata for supported operations |
| Data Key | Key used to encrypt application data |
| Envelope Encryption | Encrypts data using a data key, then protects that data key with a KMS key |

### Envelope encryption

For large data, applications generally should not send the entire payload to KMS for direct encryption.

Instead:

1. Request a data key from KMS.
2. Receive plaintext and encrypted data-key material.
3. Encrypt the application data locally using the plaintext data key.
4. Store the encrypted data and encrypted data key.
5. Decrypt the data key when required.
6. Decrypt the application data.

```text
              Application
                   |
                   v
             Request Data Key
                   |
                   v
                  KMS
                   |
          +--------+--------+
          |                 |
          v                 v
    Plaintext Key      Encrypted Key
          |
          v
   Encrypt Application Data
          |
          v
   Store Encrypted Data
   + Encrypted Data Key
```

### AWS-managed vs customer-managed keys

AWS-managed keys are created and managed by AWS for supported services.

Customer-managed KMS keys give customers more control over:
- Key policies.
- Grants.
- Rotation configuration.
- Access auditing.
- Lifecycle management.

### Important interview point

KMS manages cryptographic keys; it does not automatically make every application secret secure. Access policies, key usage, application behavior, and data handling still matter.

---

# 31. AWS Secrets Manager

## 31.1 What Is Secrets Manager?

AWS Secrets Manager securely stores, retrieves, and manages secrets.

Examples:
- Database usernames and passwords.
- API keys.
- Service credentials.
- External integration credentials.

### Without Secrets Manager

```yaml
spring:
  datasource:
    username: admin
    password: hardcoded-password
```

This is unsafe because secrets may be exposed through Git, logs, or configuration distribution.

### With Secrets Manager

```text
       Spring Boot Application
                  |
                  v
             IAM Role
                  |
                  v
          Secrets Manager
                  |
                  v
          Database Credentials
                  |
                  v
              Amazon RDS
```

### Features

- Encrypted secret storage.
- IAM-based access.
- Secret versioning.
- Rotation support for supported integrations and configurations.
- Audit integration with CloudTrail.
- Integration with KMS.

### Spring Boot integration approach

A typical application:
1. Runs with an IAM role.
2. Uses the AWS SDK or a supported configuration integration.
3. Retrieves the secret.
4. Configures its database connection.
5. Avoids logging the secret.

Example using AWS SDK conceptually:

```java
GetSecretValueRequest request =
        GetSecretValueRequest.builder()
                .secretId("production/database")
                .build();

GetSecretValueResponse response =
        secretsManagerClient.getSecretValue(request);

String secret = response.secretString();
```

Production applications should consider caching retrieved secrets securely, handling rotation, and refreshing connection pools when credentials change.

### KMS vs Secrets Manager

| KMS | Secrets Manager |
|---|---|
| Cryptographic key management | Secret lifecycle management |
| Encrypt/decrypt operations | Store and retrieve secrets |
| Key policies and grants | Secret resource policies and IAM |
| Used by encryption integrations | Commonly used for passwords and API credentials |
| Can support envelope encryption | Uses encryption infrastructure such as KMS |

---

# 32. Amazon Route 53

## 32.1 What Is Route 53?

Amazon Route 53 is a managed DNS and domain registration service.

It translates domain names into resource endpoints or IP addresses.

Example:

```text
api.company.com
       |
       v
    Route 53
       |
       v
Application Load Balancer
       |
       v
Spring Boot Services
```

### DNS record types

| Record | Purpose |
|---|---|
| A | Maps hostname to IPv4 address |
| AAAA | Maps hostname to IPv6 address |
| CNAME | Maps one hostname to another |
| MX | Mail exchange |
| TXT | Text records, verification, and policies |
| Alias | AWS-specific DNS routing feature for supported AWS resources |

### Route 53 routing policies

**Simple routing:** Basic DNS routing.

**Weighted routing:** Distributes traffic based on configured weights.

**Latency-based routing:** Routes based on latency measurements.

**Failover routing:** Uses primary and secondary records with health checks.

**Geolocation routing:** Routes based on the user's geographic location.

**Geoproximity routing:** Routes based on geographic proximity and configured bias.

**Multivalue answer routing:** Returns multiple healthy record values.

### Example: Weighted routing

```text
               Route 53
                   |
          +--------+--------+
          |                 |
          v                 v
      ALB Region A       ALB Region B
        Weight 80          Weight 20
```

This can be useful for gradual traffic distribution, although DNS caching means actual traffic proportions may differ from the configured weights.

### Route 53 health checks

Route 53 health checks can monitor configured endpoints or resource health and influence routing policies.

They are useful for failover designs, but health checks should be configured carefully to reflect real application health.

---

# 33. Amazon CloudFront

## 33.1 What Is CloudFront?

Amazon CloudFront is a Content Delivery Network (CDN).

It distributes content through a global network of edge locations.

Common use cases:
- React static applications.
- Images.
- Videos.
- CSS and JavaScript.
- Downloadable documents.
- API acceleration and caching where appropriate.

### CloudFront architecture

```text
              User in Bengaluru
                      |
                      v
                 CloudFront
                      |
               Nearby Edge Location
                      |
             +--------+--------+
             |                 |
          Cache Hit         Cache Miss
             |                 |
             v                 v
        Return Content       Origin
                                 |
                       +---------+---------+
                       |                   |
                       v                   v
                      S3             Application ALB
                       |                   |
                       v                   v
                   Static Files       Backend API
```

### CloudFront concepts

| Concept | Explanation |
|---|---|
| Distribution | CloudFront delivery configuration |
| Origin | Source of content |
| Edge location | Location that serves cached content |
| Cache behavior | Rules for caching and forwarding |
| TTL | How long content remains cached |
| Origin Access Control | Restricts access to supported S3 origins |
| Invalidation | Removes cached content before its normal expiration |

### React application deployment

```text
Developer
   |
   v
React Build
   |
   v
Static Files
   |
   v
S3 Bucket
   |
   v
CloudFront
   |
   v
Users
```

### Why use CloudFront?

- Reduces latency.
- Improves content delivery.
- Reduces origin traffic.
- Supports HTTPS.
- Provides caching.
- Supports integration with AWS security services such as AWS WAF.

### Route 53 vs CloudFront

| Route 53 | CloudFront |
|---|---|
| DNS service | CDN |
| Resolves domain names | Delivers content |
| Routes DNS queries | Caches and serves content |
| Supports routing policies | Supports caching and edge delivery |
| Points domain to an endpoint | Uses configured origins |

---

# 34. AWS Networking: Complete Architecture

A typical production architecture uses public and private subnets across multiple Availability Zones.

```text
                         Internet
                            |
                            v
                       Route 53
                            |
                            v
                       CloudFront
                            |
                            v
                   Internet-facing ALB
                            |
             +--------------+--------------+
             |                             |
             v                             v
        Public Subnet AZ-A            Public Subnet AZ-B
             |                             |
             +--------------+--------------+
                            |
                            v
                  Private Application Subnets
                     +-------------+
                     |             |
                     v             v
                  EC2/ECS        EC2/ECS
                     |             |
                     +------+------+
                            |
                            v
                  Private Database Subnets
                            |
                    +-------+-------+
                    |               |
                    v               v
                   RDS         ElastiCache

Public Subnets:
- Internet-facing ALB.
- NAT Gateways.

Private Application Subnets:
- Spring Boot services.
- ECS/EKS workloads.
- Internal workers.

Private Database Subnets:
- RDS/Aurora.
- Redis.
```

### Security design

- Only the load balancer is internet-facing where possible.
- Application instances accept traffic from the load balancer security group.
- Database accepts traffic only from approved application security groups.
- Private workloads use NAT or VPC endpoints for required outbound access.
- IAM roles provide application AWS permissions.
- KMS encrypts supported data.
- Secrets Manager stores application credentials.

---

# 35. AWS Messaging Architecture for Microservices

Consider a GRC application where one service generates a compliance report and multiple services need to process it.

### Architecture using SQS, SNS, and EventBridge

```text
                Report Service
                      |
                      v
                Report Created
                      |
                      v
                 EventBridge
                      |
              Event Pattern Rules
                      |
            +---------+----------+
            |                    |
            v                    v
        SNS Topic             Lambda
            |
       +----+----+
       |         |
       v         v
    SQS Audit  SQS Notification
       |         |
       v         v
   Audit Worker Email Worker
       |         |
       v         v
   PostgreSQL  Email Provider
```

### Why this architecture?

- Report service does not need to know every consumer.
- Consumers process events independently.
- SQS absorbs traffic spikes.
- DLQs isolate repeatedly failing messages.
- EventBridge routes events based on content.
- Monitoring can track queue backlog and processing failures.

### Important design considerations

- Define event schemas.
- Include unique event IDs.
- Make consumers idempotent.
- Configure retry policies.
- Configure DLQs or other failure destinations.
- Monitor event delivery and queue age.
- Avoid publishing sensitive information unnecessarily.
- Use correlation IDs for tracing.

---

# 36. AWS Compute Services Comparison

| Service | Responsibility | Typical use case |
|---|---|---|
| EC2 | Virtual machines | Full control over application server |
| Auto Scaling | EC2 capacity management | Scale instances based on demand |
| Lambda | Serverless function execution | Event processing |
| ECS | Container orchestration | Run Docker containers |
| EKS | Kubernetes orchestration | Kubernetes-based microservices |
| Fargate | Serverless container compute | Run ECS/EKS workloads without managing EC2 worker instances |

### Choosing a compute service

**EC2:** Use when you need operating-system-level control or long-running workloads on virtual machines.

**Lambda:** Use for event-driven execution, short-lived processing, and supported serverless workloads.

**ECS:** Use when you need container orchestration with AWS-native operational models.

**EKS:** Use when you need Kubernetes APIs and ecosystem capabilities.

**Fargate:** Use when you want to run supported container workloads without managing the underlying EC2 instances.

---

# 37. AWS Storage and Database Comparison

| Service | Type | Best suited for |
|---|---|---|
| S3 | Object storage | Documents, images, backups, files |
| EBS | Block storage | EC2 persistent disks |
| EFS | Shared file storage | Shared filesystem workloads |
| RDS | Relational database | SQL-based application data |
| Aurora | Relational database | Managed MySQL/PostgreSQL-compatible workloads |
| DynamoDB | NoSQL database | High-scale key-value/document access |
| ElastiCache | In-memory cache | Fast reads, temporary state, caching |

### Important distinction

- S3 stores objects.
- EBS provides block storage.
- EFS provides shared file storage.
- RDS and Aurora provide relational databases.
- DynamoDB provides NoSQL data storage.
- ElastiCache provides in-memory caching.

---

# 38. AWS Security Architecture

A production application should use multiple security layers.

```text
                  User
                    |
                    v
             Route 53 / CloudFront
                    |
                    v
                ALB / API
                    |
                    v
            Application Workload
                    |
          +---------+---------+
          |         |         |
          v         v         v
         IAM       KMS     Secrets Manager
          |         |         |
          v         v         v
      Permissions Encryption  Credentials
                    |
                    v
             RDS / S3 / SQS

        CloudTrail: API Audit History
        CloudWatch: Operational Monitoring
```

### Security best practices

1. Follow least privilege.
2. Use IAM roles for workloads.
3. Enable encryption at rest where appropriate.
4. Use TLS for data in transit.
5. Store credentials in Secrets Manager.
6. Restrict public network exposure.
7. Use private subnets for internal workloads.
8. Restrict database access through security groups.
9. Enable CloudTrail.
10. Monitor security-relevant events.
11. Rotate secrets and credentials.
12. Review security group rules.
13. Use appropriate backup and recovery controls.
14. Use image scanning and dependency scanning.
15. Apply AWS Organizations and service control policies where appropriate for multi-account governance.

---

# 39. AWS Cost Optimization

AWS resources incur costs based on service-specific pricing dimensions.

Important cost areas:

| Service | Cost factors |
|---|---|
| EC2 | Instance type, runtime, storage, data transfer |
| NAT Gateway | Hourly usage and data processing |
| ALB/NLB | Usage and capacity dimensions |
| S3 | Storage class, requests, retrieval, transfer |
| RDS | Instance capacity, storage, I/O and backups |
| DynamoDB | Read/write capacity or on-demand requests, storage |
| Lambda | Requests, execution duration, allocated resources |
| CloudWatch | Metrics, logs ingestion, retention, alarms |
| CloudFront | Data transfer and requests |
| EKS | Cluster and compute-related costs |
| ECR | Image storage and transfer-related costs |

### Cost optimization techniques

- Select appropriate EC2 instance sizes.
- Use Auto Scaling.
- Use Savings Plans or Reserved Instances when appropriate.
- Use Spot Instances for fault-tolerant workloads.
- Configure S3 lifecycle policies.
- Remove unused EBS volumes and snapshots.
- Monitor NAT Gateway traffic.
- Optimize database instance sizes.
- Configure log retention.
- Use caching to reduce repeated database access.
- Review AWS Cost Explorer and budgets.

---

# 40. Production Scenario: Deploying a Spring Boot Microservices Platform on AWS

Consider a telecom enterprise platform with:
- React frontend.
- Spring Boot microservices.
- Kafka event processing.
- PostgreSQL.
- Redis.
- S3 document storage.
- Asynchronous workers.
- Monitoring and auditing.

### Complete architecture

```text
                         Users
                           |
                           v
                       Route 53
                           |
                           v
                       CloudFront
                           |
                 +---------+---------+
                 |                   |
                 v                   v
             React UI            API Gateway
                 |                   |
                 |                   v
                 |              Application APIs
                 |                   |
                 |                   v
                 |             ALB / Backend
                 |                   |
                 |          +--------+--------+
                 |          |        |        |
                 |          v        v        v
                 |        User    Report   Device
                 |       Service  Service  Service
                 |          |        |        |
                 |          +--------+--------+
                 |                   |
                 |          +--------+--------+
                 |          |        |        |
                 |          v        v        v
                 |         RDS     Redis      SQS
                 |          |        |         |
                 |          |        |         v
                 |          |        |      Workers
                 |          |        |
                 |          v        v
                 |         S3    ElastiCache
                 |
                 v
             Static Assets

      Infrastructure:
      VPC + Public/Private Subnets + NAT + IGW

      Compute:
      ECS/EKS + Auto Scaling

      Container Registry:
      ECR

      Security:
      IAM + KMS + Secrets Manager

      Monitoring:
      CloudWatch + CloudTrail
```

### Request flow

1. User accesses `app.company.com`.
2. Route 53 resolves the domain.
3. CloudFront delivers static frontend assets.
4. React calls backend APIs.
5. API traffic is routed through API Gateway or an ALB, depending on the architecture.
6. Spring Boot microservices process requests.
7. RDS stores relational data.
8. ElastiCache serves frequently accessed data.
9. S3 stores generated reports and documents.
10. SQS handles asynchronous background processing.
11. CloudWatch collects metrics and logs.
12. CloudTrail records relevant AWS API activity.

### How would you explain this in an interview?

"I would deploy the application inside a VPC spanning multiple Availability Zones. The public subnets contain internet-facing load balancers and NAT Gateways, while application and database workloads run in private subnets. Spring Boot services run on ECS or EKS and are distributed across Availability Zones. RDS stores transactional data, ElastiCache improves read performance, and S3 stores documents and reports. SQS handles asynchronous processing. IAM roles provide AWS permissions, Secrets Manager manages credentials, KMS supports encryption, and CloudWatch and CloudTrail provide monitoring and auditing."

---

# 41. Common AWS Interview Questions and Answers

## Q1. What is AWS?

AWS is a cloud computing platform that provides compute, networking, storage, databases, messaging, security, and managed application services.

## Q2. What is the difference between a Region and an Availability Zone?

A Region is a geographic AWS area. An Availability Zone is an isolated infrastructure location within that Region. Multiple AZs help improve availability within a region.

## Q3. What is IAM?

IAM manages authentication and authorization for AWS resources through users, roles, groups, and policies.

## Q4. What is an IAM role?

An IAM role is an identity that can be assumed by an authorized entity to obtain temporary credentials and perform permitted AWS actions.

## Q5. What is a VPC?

A VPC is a logically isolated virtual network in AWS where we define IP ranges, subnets, routing, and network security.

## Q6. What is the difference between public and private subnets?

A public subnet has a route to an Internet Gateway. A private subnet does not have a direct Internet Gateway route and generally uses NAT or VPC endpoints for required outbound access.

## Q7. What is the difference between IGW and NAT Gateway?

An Internet Gateway enables VPC internet connectivity for appropriately configured resources. A NAT Gateway allows private IPv4 resources to initiate outbound internet connections without allowing unsolicited inbound connections through that NAT path.

## Q8. What is the difference between Security Groups and NACLs?

Security groups are stateful firewalls associated with resources or network interfaces. NACLs are stateless firewalls applied at the subnet level.

## Q9. What is EC2?

EC2 provides virtual machines that can run applications and other workloads.

## Q10. What is an Auto Scaling Group?

An Auto Scaling Group maintains the desired number of EC2 instances and adjusts capacity according to scaling policies.

## Q11. What is Elastic Load Balancing?

It distributes incoming traffic across healthy registered targets to improve availability and scalability.

## Q12. What is the difference between ALB and NLB?

ALB works at Layer 7 and supports HTTP/HTTPS content-based routing. NLB works at Layer 4 and is designed for high-performance TCP, TLS, UDP, and supported network-level traffic.

## Q13. What is S3?

S3 is object storage used to store files such as images, reports, documents, backups, and logs.

## Q14. What is RDS?

RDS is a managed relational database service that simplifies database provisioning, backups, maintenance, and availability operations.

## Q15. What is the difference between Multi-AZ and Read Replica?

Multi-AZ primarily improves database availability and failover. Read replicas primarily distribute read workloads.

## Q16. What is Aurora?

Aurora is a managed relational database engine compatible with MySQL and PostgreSQL, with a distributed storage architecture and cluster-based compute.

## Q17. What is DynamoDB?

DynamoDB is a managed NoSQL key-value and document database designed for scalable, low-latency access.

## Q18. What is ElastiCache?

ElastiCache is a managed in-memory caching service that supports Redis OSS and Memcached, with additional Valkey-compatible offerings.

## Q19. What is the difference between SQS and SNS?

SQS is a message queue where consumers poll and process messages. SNS is a publish-subscribe service that distributes messages to multiple subscribers.

## Q20. What is EventBridge?

EventBridge is a serverless event bus that routes events from AWS services, custom applications, and supported SaaS integrations based on rules and event patterns.

## Q21. What is Lambda?

Lambda is a serverless compute service that executes code in response to events without requiring users to manage the underlying servers.

## Q22. What is API Gateway?

API Gateway is a managed API service that supports API routing, security integrations, throttling, and API management.

## Q23. What is ECR?

ECR is a managed container image registry used to store and distribute Docker and OCI images.

## Q24. What is the difference between ECS and EKS?

ECS is AWS-native container orchestration. EKS is managed Kubernetes and provides Kubernetes APIs and ecosystem compatibility.

## Q25. What is CloudWatch?

CloudWatch monitors AWS resources and applications using metrics, logs, alarms, and dashboards.

## Q26. What is CloudTrail?

CloudTrail records AWS account activity and API events, helping teams investigate who performed an action and when.

## Q27. What is KMS?

KMS is an AWS service for creating and managing cryptographic keys used in encryption and decryption workflows.

## Q28. What is Secrets Manager?

Secrets Manager securely stores and retrieves application secrets such as database passwords and API credentials, with support for secret rotation workflows.

## Q29. What is Route 53?

Route 53 is a managed DNS service that resolves domain names and supports routing policies and health-check-based routing.

## Q30. What is CloudFront?

CloudFront is a CDN that delivers content through a global network of edge locations to reduce latency and improve performance.

## Q31. How would you secure a Spring Boot application running on EC2?

I would:
- Place the application in a private subnet.
- Expose it through an Application Load Balancer.
- Restrict inbound traffic using security groups.
- Attach an IAM role to the EC2 instance.
- Store credentials in Secrets Manager.
- Use KMS-backed encryption where appropriate.
- Enable CloudWatch monitoring.
- Use CloudTrail for AWS API auditing.
- Enable TLS for application traffic.

## Q32. How would you handle a sudden increase in application traffic?

I would use a load balancer to distribute traffic, an Auto Scaling Group or container autoscaling to increase capacity, Redis for suitable caching, and SQS for asynchronous workloads. I would monitor latency, errors, CPU, memory, and queue backlog to ensure the system remains stable.

## Q33. How do you make an AWS application highly available?

I would deploy application workloads across multiple Availability Zones, use load balancing and automatic replacement of unhealthy instances, configure appropriate database availability, and ensure that storage and messaging components meet the application's availability requirements.

## Q34. How do you process a large file upload?

I would generate a presigned S3 URL through the backend, allow the frontend to upload directly to S3, and publish an event or queue message for asynchronous processing. This avoids transferring the entire file through the Spring Boot application server.

## Q35. How would you troubleshoot an application that cannot connect to RDS?

I would check:
1. Whether the RDS instance is available.
2. Whether the application and database are in reachable VPC networks.
3. Whether route tables and network ACLs permit the traffic.
4. Whether the RDS security group allows the application's security group on the database port.
5. Whether DNS resolution works.
6. Whether credentials and database permissions are correct.
7. Whether the application connection pool is exhausted.
8. CloudWatch metrics and application logs.

---

# 42. Quick AWS Revision Cheat Sheet

| AWS service | Remember |
|---|---|
| Region | Geographic infrastructure area |
| Availability Zone | Isolated location within a region |
| IAM | Identity and access management |
| VPC | Isolated virtual network |
| Subnet | IP range within VPC |
| Route Table | Determines traffic destinations |
| IGW | Internet connectivity for VPC |
| NAT Gateway | Outbound IPv4 connectivity for private resources |
| Security Group | Stateful resource-level firewall |
| NACL | Stateless subnet-level firewall |
| EC2 | Virtual machine |
| Auto Scaling | Adjusts EC2 capacity |
| ALB | Layer 7 load balancer |
| NLB | Layer 4 load balancer |
| S3 | Object storage |
| RDS | Managed relational database |
| Aurora | MySQL/PostgreSQL-compatible relational database |
| DynamoDB | NoSQL key-value/document database |
| ElastiCache | In-memory caching |
| SQS | Message queue |
| SNS | Publish-subscribe notifications |
| EventBridge | Event routing |
| Lambda | Serverless compute |
| API Gateway | Managed API service |
| ECR | Container image registry |
| ECS | AWS-native container orchestration |
| EKS | Managed Kubernetes |
| CloudWatch | Metrics, logs, alarms |
| CloudTrail | AWS API auditing |
| KMS | Cryptographic key management |
| Secrets Manager | Secret storage and rotation |
| Route 53 | DNS and routing |
| CloudFront | CDN |

---

# 43. SDE-2 AWS Preparation Checklist

You should be able to explain and design the following:

- [ ] Explain AWS Regions, Availability Zones, and edge locations.
- [ ] Design a multi-AZ application architecture.
- [ ] Explain IAM users, roles, policies, and least privilege.
- [ ] Explain how EC2 obtains temporary credentials through an IAM role.
- [ ] Design a VPC with public and private subnets.
- [ ] Explain route tables, Internet Gateways, and NAT Gateways.
- [ ] Compare security groups and network ACLs.
- [ ] Explain EC2, AMIs, EBS, and instance types.
- [ ] Explain Auto Scaling Groups and scaling policies.
- [ ] Compare ALB and NLB.
- [ ] Explain S3 buckets, object storage, versioning, and presigned URLs.
- [ ] Compare RDS Multi-AZ and read replicas.
- [ ] Explain Aurora architecture and endpoints.
- [ ] Compare DynamoDB and relational databases.
- [ ] Explain Redis caching and invalidation.
- [ ] Compare SQS, SNS, and EventBridge.
- [ ] Explain SQS visibility timeout, retries, and DLQs.
- [ ] Explain Lambda execution and cold starts.
- [ ] Explain API Gateway vs ALB.
- [ ] Explain ECR, ECS, EKS, and Fargate.
- [ ] Explain CloudWatch metrics, logs, and alarms.
- [ ] Explain CloudTrail auditing.
- [ ] Explain KMS and envelope encryption.
- [ ] Explain Secrets Manager and IAM-based secret retrieval.
- [ ] Explain Route 53 routing policies.
- [ ] Explain CloudFront caching and origins.
- [ ] Design a secure, highly available Spring Boot microservices deployment on AWS.
- [ ] Troubleshoot common networking, database, and application connectivity problems.

## What to prioritize for a 5-year Java full-stack / SDE-2 role

**Highest priority:**

1. IAM roles and policies.
2. VPC, subnets, route tables, IGW, NAT, security groups.
3. EC2, Auto Scaling, ALB and NLB.
4. S3 and presigned URL uploads.
5. RDS, Multi-AZ, read replicas, Aurora.
6. ElastiCache and Redis.
7. SQS, SNS, EventBridge and DLQs.
8. Lambda and API Gateway.
9. ECR, ECS, EKS and Fargate.
10. CloudWatch, CloudTrail, KMS and Secrets Manager.
11. Route 53 and CloudFront.
12. High availability, disaster recovery, security and cost optimization.

## Hands-on practical exercise

Build an AWS architecture for a Spring Boot application:

1. Create a VPC across two Availability Zones.
2. Create public and private subnets.
3. Configure Internet Gateways and NAT Gateways.
4. Deploy an Application Load Balancer.
5. Deploy a Spring Boot service using ECS or EKS.
6. Push its Docker image to ECR.
7. Connect the service to PostgreSQL on RDS.
8. Add Redis using ElastiCache.
9. Upload reports to S3 using presigned URLs.
10. Use SQS for asynchronous report processing.
11. Store database credentials in Secrets Manager.
12. Attach IAM roles instead of hardcoding AWS credentials.
13. Enable CloudWatch logs, metrics, and alarms.
14. Enable CloudTrail for AWS API auditing.
15. Put CloudFront in front of the React application.
16. Use Route 53 for domain resolution.

**Interview goal:** Be able to explain why each AWS service is selected, what problem it solves, how it communicates with other services, how it is secured, and what happens when it fails.

You do not need to memorize every AWS configuration parameter for an SDE-2 interview. Focus on architecture, service selection, security, networking, failure handling, scalability, and real production troubleshooting.

# 16.7 Observability and SRE — Complete Engineering Notes

## 1. Observability and Site Reliability Engineering

### 1.1 What is Observability?

Observability is the ability to understand the internal state of an application or distributed system by analyzing the data it produces.

In production, an application may contain multiple Spring Boot microservices, Kafka consumers, databases, caches, and external integrations. When something fails, we need to understand:

- What failed?
- When did it fail?
- Which service is responsible?
- Which users or business operations are affected?
- Why did it fail?
- How can we prevent it from happening again?

Observability helps answer these questions.

The three main pillars are:

| Pillar | What it tells us | Example |
|---|---|---|
| Logs | What happened? | Payment API returned HTTP 500 |
| Metrics | How much or how often? | Error rate increased to 15% |
| Traces | Where did the request spend time? | Database call took 4 seconds |

### 1.2 Monitoring vs Observability

| Monitoring | Observability |
|---|---|
| Checks known conditions | Helps investigate unknown problems |
| Uses predefined dashboards and alerts | Uses logs, metrics, traces, and context |
| Answers whether something is wrong | Helps explain why something is wrong |
| Example: CPU above 90% | Example: Why are API requests slow? |

Monitoring is part of observability.

### 1.3 What is SRE?

Site Reliability Engineering (SRE) is an engineering discipline that applies software engineering principles to infrastructure and operations to build reliable, scalable, and maintainable systems.

SRE focuses on:

- Availability.
- Reliability.
- Performance.
- Scalability.
- Automation.
- Incident response.
- Capacity planning.
- Reducing operational toil.

**Example:**

Suppose a telecom governance platform has five Spring Boot microservices and processes thousands of operational metrics.

An SRE team ensures:
- APIs remain available.
- Kafka consumers process messages reliably.
- Database connections remain healthy.
- Failures trigger alerts.
- Deployments do not cause extended downtime.
- Recovery procedures are tested.

### 1.4 DevOps vs SRE

| DevOps | SRE |
|---|---|
| Culture and practices | Engineering discipline |
| Improves collaboration between development and operations | Applies engineering to reliability |
| Focuses on automation and delivery | Focuses on reliability and service objectives |
| Encourages CI/CD | Uses SLOs, error budgets, and incident management |

**Interview answer:**

"DevOps focuses on collaboration, automation, and faster software delivery. SRE focuses on maintaining reliability using engineering practices, measurable service objectives, automation, and incident management."

---

# 2. Centralized Logging

### 2.1 What is Logging?

Logging is the process of recording application events while the application executes.

A log can contain:
- Timestamp.
- Log level.
- Service name.
- Thread name.
- Request ID.
- Trace ID.
- User or tenant identifier, where appropriate.
- Event description.
- Exception details.

Example:

```text
2026-12-13 10:15:30 ERROR
service=payment-service
traceId=abc123
requestId=req-456
message=Payment processing failed
exception=DatabaseTimeoutException
```

### 2.2 Log Levels

| Level | Purpose | Example |
|---|---|---|
| TRACE | Very detailed diagnostic information | Internal method execution |
| DEBUG | Development and troubleshooting | Request processing details |
| INFO | Important normal events | Application started |
| WARN | Unexpected but recoverable condition | Retry attempt |
| ERROR | Operation failed | Database unavailable |

Use appropriate log levels. Excessive DEBUG logging in production can increase storage costs and expose sensitive information.

### 2.3 Why Centralized Logging?

In a microservices architecture, logs are distributed across multiple application instances.

For example:

```text
API Gateway
    |
    v
User Service
    |
    v
Order Service
    |
    v
Payment Service
    |
    v
Kafka Consumer
```

If an order fails, investigating each server separately is inefficient.

Centralized logging collects logs from all services into one searchable platform.

```text
Spring Boot Services
        |
        v
Log Collectors / Agents
        |
        v
Log Processing Pipeline
        |
        v
Centralized Log Storage
        |
        v
Search / Dashboards / Alerts
```

### 2.4 Structured Logging

Structured logging stores logs in a machine-readable format, commonly JSON.

Example:

```json
{
  "timestamp": "2026-12-13T10:15:30Z",
  "level": "ERROR",
  "service": "order-service",
  "traceId": "abc123",
  "orderId": "ORD-1001",
  "message": "Order creation failed"
}
```

Advantages:
- Easier searching.
- Better filtering.
- Consistent fields.
- Easier correlation across services.
- Better integration with log analytics platforms.

### 2.5 Logging in Spring Boot

Spring Boot commonly uses SLF4J as the logging API with Logback as the default implementation.

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class OrderService {

    private static final Logger log =
        LoggerFactory.getLogger(OrderService.class);

    public void createOrder(String orderId) {

        log.info("Creating order: {}", orderId);

        try {
            // Business logic
        } catch (Exception ex) {
            log.error("Order creation failed: {}", orderId, ex);
            throw ex;
        }
    }
}
```

Prefer parameterized logging:

```java
log.info("Order ID: {}", orderId);
```

Avoid:

```java
log.info("Order ID: " + orderId);
```

Parameterized logging avoids unnecessary string construction when the log level is disabled.

### 2.6 Logging Best Practices

1. Use structured JSON logs.
2. Include trace IDs and correlation IDs.
3. Never log passwords, access tokens, API keys, or sensitive personal data.
4. Use appropriate log levels.
5. Avoid logging the same exception repeatedly at multiple layers.
6. Configure retention and archival.
7. Rotate log files when using local files.
8. Avoid excessive logging in high-throughput applications.
9. Include business identifiers where safe and necessary.
10. Make logs searchable across services.

**Interview question: Why is correlation ID important?**

A correlation ID helps identify all log entries belonging to the same business operation or request, even when that request passes through multiple microservices.

---

# 3. Metrics Collection

### 3.1 What are Metrics?

Metrics are numerical measurements collected over time to understand application and infrastructure behavior.

Examples:

- CPU utilization.
- Memory utilization.
- HTTP request count.
- HTTP error count.
- API response time.
- Kafka consumer lag.
- Database connection pool usage.
- Queue depth.

### 3.2 Types of Metrics

| Metric type | Meaning | Example |
|---|---|---|
| Counter | Only increases | Total HTTP requests |
| Gauge | Can increase or decrease | Active connections |
| Histogram | Measures distributions using buckets | Request latency |
| Summary | Measures observations and quantiles | Request duration |

A counter is commonly used for cumulative event counts.

A gauge represents a current value.

A histogram is especially useful for calculating latency percentiles across observations.

### 3.3 Golden Signals

The four golden signals are widely used to monitor services.

| Signal | Meaning | Example |
|---|---|---|
| Latency | Time taken to serve a request | API response time |
| Traffic | Request volume | Requests per second |
| Errors | Failed requests | HTTP 5xx rate |
| Saturation | How close a resource is to capacity | CPU or connection pool usage |

Example:

A Spring Boot API may have:
- Latency: p95 = 800 ms.
- Traffic: 1,000 requests/second.
- Errors: 5% HTTP 5xx.
- Saturation: CPU = 95%.

Together, these metrics indicate that the service may be overloaded or experiencing a dependency failure.

### 3.4 RED and USE Methods

**RED method — for request-driven services**

- Rate: Requests per second.
- Errors: Failed requests.
- Duration: Request latency.

**USE method — for infrastructure resources**

- Utilization: Percentage of resource being used.
- Saturation: Work waiting for the resource.
- Errors: Resource-related errors.

| RED | USE |
|---|---|
| Application/service focused | Infrastructure focused |
| API rate | CPU utilization |
| HTTP error rate | Disk errors |
| Request duration | CPU run queue |

### 3.5 Metrics in Spring Boot

Spring Boot Actuator exposes operational information, and Micrometer provides a metrics instrumentation facade.

Example dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Configuration:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus

  endpoint:
    health:
      show-details: when-authorized
```

A Prometheus-compatible metrics endpoint can be exposed at:

```text
/actuator/prometheus
```

Do not expose sensitive management endpoints publicly without authentication and appropriate network restrictions.

### 3.6 Custom Metrics

Example:

```java
@Service
public class PaymentService {

    private final Counter paymentCounter;

    public PaymentService(MeterRegistry registry) {
        this.paymentCounter = Counter.builder("payment.processed")
            .description("Total processed payments")
            .register(registry);
    }

    public void processPayment() {
        // Payment logic
        paymentCounter.increment();
    }
}
```

Use metric tags carefully.

Good tags:
- service.
- environment.
- operation.
- status.

Avoid high-cardinality tags such as:
- Unique user ID.
- Request ID.
- Order ID.
- Random transaction ID.

High-cardinality metrics can significantly increase monitoring-system memory and storage usage. Put unique identifiers in logs and traces instead.

---

# 4. Distributed Tracing

### 4.1 What is Distributed Tracing?

Distributed tracing tracks a request as it travels across multiple services.

Consider:

```text
Client
  |
  v
API Gateway
  |
  v
Order Service
  |
  v
Payment Service
  |
  v
Inventory Service
  |
  v
PostgreSQL
```

If the request takes 5 seconds, tracing helps identify which service or operation caused the delay.

### 4.2 Trace and Span

**Trace:** Represents the complete journey of one request.

**Span:** Represents one operation within that trace.

Example:

```text
Trace: Create Order

[API Gateway: 50 ms]
        |
        v
[Order Service: 100 ms]
        |
        +----> [Payment Service: 300 ms]
        |
        +----> [Inventory Service: 4,000 ms]
```

The trace identifies Inventory Service as the slow component.

A span commonly contains:
- Trace ID.
- Span ID.
- Parent Span ID.
- Start time.
- Duration.
- Service name.
- Operation name.
- Attributes.
- Status.

### 4.3 Trace ID vs Correlation ID

| Trace ID | Correlation ID |
|---|---|
| Identifies a distributed trace | Identifies a related business operation or interaction |
| Part of tracing context | Often used in logs and business workflows |
| Contains spans and parent-child relationships | May simply be a shared identifier |
| Commonly propagated using tracing standards | Often application-defined |

A trace ID can also serve as a correlation identifier in many architectures, but the concepts are not identical.

### 4.4 Context Propagation

When Service A calls Service B, tracing context must travel with the request.

For HTTP, W3C Trace Context commonly uses headers:

```text
traceparent
tracestate
```

For asynchronous Kafka communication, tracing context must be propagated through message headers.

```text
Service A
   |
   | HTTP request with trace context
   v
Service B
   |
   | Kafka message with trace context
   v
Kafka Consumer
```

Without context propagation, a distributed trace may break into separate traces.

### 4.5 Why Distributed Tracing Matters

- Identifies slow dependencies.
- Helps investigate failures across services.
- Shows service dependencies.
- Identifies unnecessary network calls.
- Helps analyze end-to-end latency.
- Helps debug asynchronous processing.

**Interview scenario:**

An API takes 6 seconds, but every service dashboard appears healthy.

Use distributed tracing to identify whether time is being spent in:
- External API calls.
- Database queries.
- Kafka-related waits.
- Synchronous downstream calls.
- Network communication.

---

# 5. OpenTelemetry

### 5.1 What is OpenTelemetry?

OpenTelemetry (OTel) is an open-source observability framework used to generate, collect, process, and export telemetry data.

It supports:
- Logs.
- Metrics.
- Traces.

OpenTelemetry is vendor-neutral. It is not itself a complete monitoring backend.

It can export telemetry to systems such as Prometheus, Jaeger, Grafana-compatible backends, and commercial observability platforms.

### 5.2 OpenTelemetry Architecture

```text
Application
    |
    v
OpenTelemetry API / SDK
    |
    v
Instrumentation
    |
    v
OpenTelemetry Collector
    |
    +------> Metrics Backend
    |
    +------> Trace Backend
    |
    +------> Log Backend
```

### 5.3 Main Components

| Component | Responsibility |
|---|---|
| API | Defines interfaces for telemetry |
| SDK | Implements telemetry generation and processing |
| Instrumentation | Automatically or manually captures telemetry |
| Collector | Receives, processes, and exports telemetry |
| Exporter | Sends telemetry to a backend |
| Receiver | Accepts telemetry from applications or agents |
| Processor | Filters, batches, transforms, or enriches telemetry |

### 5.4 OpenTelemetry Collector

The Collector is a separate service that receives telemetry from applications and forwards it to configured backends.

Its pipeline has three main parts:

1. Receivers.
2. Processors.
3. Exporters.

Example conceptual configuration:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:

processors:
  batch:

exporters:
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

This is a simplified example for learning. Production exporters and authentication should be configured according to the target backend.

### 5.5 Automatic vs Manual Instrumentation

| Automatic | Manual |
|---|---|
| Captures supported operations automatically | Developer creates custom spans or metrics |
| Less code | More control |
| Good for HTTP, database, and framework instrumentation | Good for business operations |
| May not capture business-specific context | Captures business-specific context |

Example business span:

```java
Span span = tracer.spanBuilder("process-compliance-check")
    .startSpan();

try (Scope scope = span.makeCurrent()) {
    // Compliance processing
} catch (Exception ex) {
    span.recordException(ex);
    span.setStatus(StatusCode.ERROR);
    throw ex;
} finally {
    span.end();
}
```

The exact instrumentation APIs depend on the OpenTelemetry Java SDK version and the tracing setup.

### 5.6 OpenTelemetry Best Practices

- Prefer standard instrumentation where available.
- Propagate context across HTTP and messaging boundaries.
- Use sampling to control tracing volume.
- Avoid sensitive information in span attributes.
- Use consistent service names and environment attributes.
- Monitor Collector health and export failures.
- Use resource attributes to identify deployment and service versions.

---

# 6. Prometheus

### 6.1 What is Prometheus?

Prometheus is an open-source monitoring and alerting toolkit designed primarily for time-series metrics collection.

It is widely used with Kubernetes and cloud-native applications.

### 6.2 How Prometheus Works

Prometheus generally uses a pull-based model.

It periodically scrapes metrics endpoints exposed by applications or exporters.

```text
Spring Boot Application
    |
    | /actuator/prometheus
    v
Prometheus Server
    |
    +------> Time-Series Database
    |
    +------> PromQL Queries
    |
    +------> Alert Rules
                 |
                 v
            Alertmanager
                 |
                 v
            Notifications
```

### 6.3 Important Components

| Component | Responsibility |
|---|---|
| Prometheus Server | Scrapes and stores metrics |
| Exporter | Exposes metrics from external systems |
| PromQL | Query language |
| Alertmanager | Groups, routes, and manages alerts |
| Service discovery | Finds targets to monitor |

Examples of exporters:
- Node Exporter for Linux machine metrics.
- Blackbox Exporter for endpoint probing.
- Database exporters for database metrics.

### 6.4 Prometheus Pull Model

Example scrape configuration:

```yaml
scrape_configs:
  - job_name: spring-boot
    metrics_path: /actuator/prometheus
    static_configs:
      - targets:
          - app:8080
```

Prometheus periodically requests the configured metrics endpoint.

### 6.5 PromQL Examples

Total HTTP request rate:

```promql
rate(http_server_requests_seconds_count[5m])
```

HTTP 5xx request rate:

```promql
sum(rate(http_server_requests_seconds_count{
  status=~"5.."
}[5m]))
```

CPU usage:

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

The exact metric names depend on instrumentation and exporter configuration.

### 6.6 Prometheus Advantages and Limitations

Advantages:
- Powerful PromQL.
- Strong Kubernetes integration.
- Efficient time-series metrics model.
- Alerting support.
- Large ecosystem.

Limitations:
- Not a complete log management platform.
- Not designed as a full distributed tracing backend.
- Long-term storage and global aggregation may require additional systems.

---

# 7. Grafana

### 7.1 What is Grafana?

Grafana is an observability and analytics platform used to visualize metrics, logs, and traces from supported data sources.

Common data sources:
- Prometheus.
- Loki.
- Elasticsearch.
- Jaeger.
- Tempo.
- Cloud monitoring services.

### 7.2 Grafana Architecture

```text
Prometheus --------\
Loki ---------------\
Jaeger --------------> Grafana
CloudWatch ----------/
Elasticsearch ------/
                         |
                         v
                    Dashboards
                         |
                         v
                  Alerts / Reports
```

Grafana visualizes data. It does not replace the underlying metrics or log storage systems.

### 7.3 Important Features

- Dashboards.
- Panels.
- Variables.
- Data sources.
- Alert rules.
- Annotations.
- Dashboard sharing.
- Explore mode.

### 7.4 Useful Production Dashboards

For a Spring Boot microservice:

| Dashboard panel | Metric |
|---|---|
| Request volume | Requests per second |
| Error rate | HTTP 5xx percentage |
| API latency | p50, p95, p99 |
| CPU | CPU utilization |
| Memory | JVM heap usage |
| GC | Garbage collection time |
| Threads | Active and blocked threads |
| Database | Active connections |
| Kafka | Consumer lag |
| Business metrics | Successful compliance checks |

### 7.5 What is p95 and p99?

Percentiles explain the distribution of response times.

Suppose 100 requests have been measured.

- p50 = 50% of requests completed within this time.
- p95 = 95% completed within this time.
- p99 = 99% completed within this time.

Example:

| Metric | Latency |
|---|---:|
| p50 | 100 ms |
| p95 | 800 ms |
| p99 | 2,000 ms |

Even if average latency is acceptable, p99 may reveal serious delays affecting a small percentage of users.

---

# 8. ELK Stack

### 8.1 What is ELK?

ELK stands for:

- Elasticsearch.
- Logstash.
- Kibana.

It is a commonly used stack for centralized log management and analysis.

### 8.2 Architecture

```text
Application Logs
      |
      v
Filebeat / Logstash
      |
      v
Logstash Processing
      |
      v
Elasticsearch
      |
      v
Kibana
```

### 8.3 Components

**Elasticsearch**
- Distributed search and analytics engine.
- Stores and indexes log data.
- Supports text search and filtering.

**Logstash**
- Collects and processes log events.
- Supports parsing, transformation, and enrichment.
- Sends processed events to storage.

**Kibana**
- Provides search and visualization.
- Builds dashboards.
- Helps investigate logs.

**Beats**
- Lightweight agents that collect and forward data.
- Filebeat is commonly used for log files.

### 8.4 Example Use Case

A payment service logs a database timeout.

1. Filebeat collects the application log.
2. Logstash parses and enriches the event.
3. Elasticsearch indexes it.
4. Kibana allows engineers to search by service, error type, or trace ID.

### 8.5 ELK vs Prometheus

| ELK | Prometheus |
|---|---|
| Primarily log search and analysis | Primarily metrics monitoring |
| Stores log events | Stores time-series samples |
| Searches text and structured fields | Uses PromQL |
| Helps investigate individual events | Helps identify numerical trends |

---

# 9. Loki

### 9.1 What is Loki?

Grafana Loki is a log aggregation system designed to store and query logs efficiently.

It is often used with Grafana and log collectors such as Grafana Alloy or Promtail in existing deployments.

### 9.2 How Loki Works

```text
Applications
    |
    v
Log Collector
    |
    v
Loki
    |
    v
Grafana
```

Loki indexes labels associated with log streams rather than indexing the full content of every log line in the same way as a traditional full-text search engine.

Example labels:

```text
service="order-service"
environment="production"
level="error"
```

### 9.3 LogQL Example

Find error logs:

```logql
{service="order-service"} |= "ERROR"
```

Find logs from a payment service:

```logql
{service="payment-service"}
```

### 9.4 Loki vs Elasticsearch

| Loki | Elasticsearch |
|---|---|
| Label-based indexing | Rich full-text and structured indexing |
| Often cost-effective for large log volumes | Can require more indexing resources |
| Integrates naturally with Grafana | Integrates naturally with Kibana |
| Uses LogQL | Uses Elasticsearch Query DSL and related query interfaces |

Choose based on search requirements, scale, cost, and operational expertise.

---

# 10. Jaeger

### 10.1 What is Jaeger?

Jaeger is an open-source distributed tracing platform used to monitor and troubleshoot transactions across distributed systems.

### 10.2 Architecture

```text
Spring Boot Service A
       |
       v
Spring Boot Service B
       |
       v
Spring Boot Service C
       |
       v
OpenTelemetry Instrumentation
       |
       v
Jaeger
       |
       v
Trace Search and Visualization
```

### 10.3 Important Features

- Trace collection.
- Trace search.
- Span visualization.
- Service dependency analysis.
- Latency analysis.
- Root cause investigation.

### 10.4 Example

An API request takes 4 seconds.

Jaeger shows:

```text
API Gateway       100 ms
Order Service     200 ms
Payment Service   300 ms
Inventory Service 3,400 ms
```

The investigation should focus on Inventory Service.

### 10.5 Jaeger vs Prometheus vs Grafana

| Tool | Main purpose |
|---|---|
| Prometheus | Metrics collection and querying |
| Jaeger | Distributed tracing |
| Grafana | Visualization and dashboards |

Grafana can visualize data from multiple systems, including supported tracing backends.

---

# 11. Alerting

### 11.1 What is Alerting?

Alerting notifies engineers when a monitored system violates an operational condition or approaches a dangerous state.

Examples:
- API error rate exceeds 5%.
- CPU remains above 90%.
- Kafka consumer lag increases continuously.
- Database connections are exhausted.
- Application health check fails.
- Disk space falls below a safe threshold.

### 11.2 Alerting Flow

```text
Application / Infrastructure
          |
          v
     Metrics / Logs
          |
          v
   Monitoring Platform
          |
          v
       Alert Rules
          |
          v
    Alert Management
          |
          v
 Slack / Email / Pager
          |
          v
     On-call Engineer
```

### 11.3 Alert Severity

| Severity | Meaning | Example |
|---|---|---|
| Critical / P1 | Major production impact | Entire payment system unavailable |
| High / P2 | Significant degradation | High payment failure rate |
| Medium / P3 | Limited impact | One non-critical integration failing |
| Low / P4 | Informational | Capacity approaching warning threshold |

Severity definitions should be standardized within the organization.

### 11.4 Good Alerting Practices

- Alert on user impact, not every internal metric.
- Use actionable alerts.
- Avoid duplicate notifications.
- Define ownership and escalation paths.
- Use warning and critical thresholds.
- Include dashboard and runbook links.
- Use appropriate evaluation windows.
- Avoid alert fatigue.

### 11.5 Example Prometheus Alert

```yaml
groups:
  - name: application-alerts
    rules:
      - alert: HighHttpErrorRate
        expr: |
          sum(rate(http_server_requests_seconds_count{
            status=~"5.."
          }[5m]))
          /
          sum(rate(http_server_requests_seconds_count[5m]))
          > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "HTTP error rate is above 5%"
```

This is a simplified rule. Production rules should handle low traffic, missing data, and service-specific metric semantics.

---

# 12. Dashboards

### 12.1 What is a Dashboard?

A dashboard provides a visual representation of important application and infrastructure metrics.

A good dashboard helps engineers quickly understand system health.

### 12.2 Types of Dashboards

**Infrastructure dashboard**
- CPU.
- Memory.
- Disk.
- Network.
- Node health.

**Application dashboard**
- Request rate.
- Error rate.
- Latency.
- JVM heap.
- Thread pool.
- Database connections.

**Business dashboard**
- Successful transactions.
- Failed transactions.
- Compliance checks completed.
- Data ingestion volume.
- SLA breaches.

### 12.3 Production Dashboard Example

For an enterprise GRC platform:

| Area | Dashboard metric |
|---|---|
| APIs | Request rate, p95 latency, 5xx errors |
| Kafka | Consumer lag, throughput, failed messages |
| Database | Connection pool, query latency |
| JVM | Heap, GC pauses, thread count |
| S3 integration | Upload failures, processing time |
| Business | Controls processed, compliance failures |

### 12.4 Dashboard Best Practices

- Show critical business and technical metrics.
- Use consistent units.
- Provide time-range selection.
- Use service and environment filters.
- Highlight threshold violations.
- Include links to relevant logs and traces.
- Avoid too many panels.
- Separate executive and engineering dashboards.

---

# 13. SLI, SLO, and SLA

These are fundamental SRE concepts.

### 13.1 SLI — Service Level Indicator

An SLI is a measurable indicator of service performance or reliability.

Examples:
- Availability.
- Request success rate.
- API latency.
- Message processing success.
- Data freshness.

Example:

```text
Successful requests / Total valid requests
```

If 99,000 out of 100,000 valid requests succeed:

\[
SLI = \frac{99,000}{100,000} \times 100 = 99\%
\]

### 13.2 SLO — Service Level Objective

An SLO is the target value for an SLI over a defined time window.

Example:

```text
99.9% of valid API requests must succeed over 30 days.
```

It is an internal reliability objective or an agreed engineering target.

### 13.3 SLA — Service Level Agreement

An SLA is a formal agreement between a service provider and a customer that defines expected service levels and may specify remedies or penalties when commitments are not met.

Example:

```text
The service provider guarantees 99.9% monthly availability.
If availability falls below the commitment, eligible customers
may receive service credits.
```

### 13.4 SLI vs SLO vs SLA

| Concept | Meaning | Example |
|---|---|---|
| SLI | Measurement | Actual availability = 99.95% |
| SLO | Target | Availability target = 99.9% |
| SLA | Customer commitment | Contractual availability = 99.9% |

Easy way to remember:

- SLI = What are we measuring?
- SLO = What target do we want?
- SLA = What have we promised the customer?

### 13.5 Availability Calculation

\[
Availability =
\frac{Total\ Time - Downtime}{Total\ Time}
\times 100
\]

Suppose a service has 30 days in a measurement window and experiences 43.2 minutes of downtime.

Total time:

\[
30 \times 24 \times 60 = 43,200 \text{ minutes}
\]

Availability:

\[
\frac{43,200 - 43.2}{43,200} \times 100 = 99.9\%
\]

### 13.6 Availability Targets

Approximate downtime allowed:

| Availability | Downtime per 30-day month |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes 12 seconds |
| 99.95% | 21 minutes 36 seconds |
| 99.99% | 4 minutes 19 seconds |
| 99.999% | 26 seconds |

Higher availability targets generally require more investment in architecture, redundancy, operations, and testing.

### 13.7 How to Define a Good SLI

A good SLI should:
- Represent actual user experience.
- Have a clear numerator and denominator.
- Exclude invalid or irrelevant requests consistently.
- Be measurable.
- Be difficult to manipulate.
- Have a defined measurement window.

For example, API availability should not simply mean that the application process is running. It should measure whether users can successfully perform the operation.

---

# 14. Error Budget

### 14.1 What is an Error Budget?

An error budget is the amount of unreliability allowed by an SLO.

It helps balance reliability and feature delivery.

Formula:

\[
Error\ Budget = 1 - SLO
\]

If the SLO is 99.9%:

\[
Error\ Budget = 0.1\%
\]

For one month of 30 days:

\[
Error\ Budget = 43.2\ minutes
\]

### 14.2 Why is Error Budget Important?

It provides a measurable way to decide whether the team should prioritize:
- New feature delivery.
- Reliability improvements.
- Performance optimization.
- Infrastructure changes.
- Risk reduction.

### 14.3 Example

Suppose a payment platform has:
- SLO: 99.9%.
- Monthly error budget: 43.2 minutes.
- Actual downtime: 50 minutes.

The error budget is exhausted.

The organization may:
- Pause risky releases.
- Prioritize reliability work.
- Investigate recurring incidents.
- Improve deployment safety.
- Review architecture weaknesses.

The exact release policy should be agreed upon by engineering and product leadership.

### 14.4 Error Budget Policy

| Error budget status | Possible action |
|---|---|
| Healthy | Continue normal releases |
| Low | Increase testing and release caution |
| Exhausted | Prioritize reliability and reduce risky changes |
| Recovered | Resume normal release policy after review |

**Interview answer:**

"An error budget is the acceptable amount of unreliability derived from an SLO. It helps teams balance innovation and reliability. If the budget is consumed too quickly, we prioritize stability rather than continuing to release risky changes."

---

# 15. Availability Monitoring

### 15.1 What is Availability Monitoring?

Availability monitoring checks whether a service is accessible and functioning as expected.

A service can be running but still unavailable from a user's perspective.

For example:
- Application process is running.
- Database connection is broken.
- API returns HTTP 500.
- Authentication is failing.

Therefore, monitoring should include both infrastructure and user-facing checks.

### 15.2 Types of Health Checks

**Liveness probe**

Checks whether the application process is alive.

If it fails repeatedly, an orchestrator may restart the container.

**Readiness probe**

Checks whether the application is ready to receive traffic.

A failed readiness check should remove the instance from normal traffic routing.

**Startup probe**

Gives slow-starting applications time to initialize before liveness and readiness checks take effect.

### 15.3 Spring Boot Actuator Health

```text
GET /actuator/health
```

Example response:

```json
{
  "status": "UP"
}
```

Health indicators can include:
- Database.
- Disk space.
- Message broker.
- Custom dependencies.

Avoid making liveness depend on every external service. A temporary database outage should not automatically cause every application instance to restart.

### 15.4 Synthetic Monitoring

Synthetic monitoring periodically executes simulated user journeys.

Example:

```text
Open application
    |
    v
Authenticate
    |
    v
Create test order
    |
    v
Verify response
```

It checks user-visible functionality from a controlled monitoring location.

### 15.5 Availability Monitoring Best Practices

- Monitor external endpoints.
- Monitor application health.
- Monitor dependency health.
- Use synthetic transactions for critical flows.
- Monitor multiple locations where appropriate.
- Alert on sustained failures.
- Measure user-facing success, not only process uptime.

---

# 16. Latency Monitoring

### 16.1 What is Latency?

Latency is the time taken to complete an operation.

For an API:

```text
Request received
      |
      v
Authentication
      |
      v
Business logic
      |
      v
Database query
      |
      v
Response returned
```

Latency includes the time spent across the request lifecycle.

### 16.2 Latency Percentiles

| Metric | Meaning |
|---|---|
| p50 | Median latency |
| p90 | 90% of requests complete within this time |
| p95 | 95% complete within this time |
| p99 | 99% complete within this time |

### 16.3 Why Average Latency Is Not Enough

Suppose:

- 990 requests complete in 100 ms.
- 10 requests complete in 5 seconds.

The average may look acceptable, but a subset of users experiences serious delays.

Percentiles expose this tail latency.

### 16.4 Common Causes of High Latency

- Slow database queries.
- Missing database indexes.
- N+1 queries.
- Thread pool exhaustion.
- Connection pool exhaustion.
- High JVM garbage collection pauses.
- Slow downstream APIs.
- Kafka synchronous waits.
- Network latency.
- Lock contention.
- CPU saturation.

### 16.5 Troubleshooting Approach

1. Check p50, p95, and p99.
2. Check whether latency affects one endpoint or all endpoints.
3. Inspect distributed traces.
4. Review database query performance.
5. Check JVM and thread pool metrics.
6. Check downstream service latency.
7. Compare traffic volume and resource utilization.
8. Identify the actual bottleneck before increasing infrastructure.

---

# 17. Incident Management

### 17.1 What is an Incident?

An incident is an unplanned event that causes or threatens service degradation, outage, data loss, or business impact.

Examples:
- Payment API unavailable.
- Kafka messages not being consumed.
- Database connection pool exhausted.
- Large-scale HTTP 500 errors.
- Compliance processing delayed.
- Authentication service failure.

### 17.2 Incident Management Lifecycle

```text
Incident Detection
       |
       v
Incident Declaration
       |
       v
Severity Classification
       |
       v
Assign Incident Commander
       |
       v
Investigation and Mitigation
       |
       v
Service Recovery
       |
       v
Validation and Monitoring
       |
       v
Root Cause Analysis
       |
       v
Postmortem and Action Items
```

### 17.3 Incident Roles

| Role | Responsibility |
|---|---|
| Incident Commander | Coordinates incident response |
| Technical Lead | Leads technical investigation |
| Communications Lead | Shares updates with stakeholders |
| Subject Matter Expert | Investigates a specific component |
| Scribe | Records timeline and important decisions |

In smaller teams, one person may perform multiple roles.

### 17.4 Severity Classification

**P1 — Critical**
- Major production outage.
- Large customer impact.
- Critical business functionality unavailable.

**P2 — High**
- Significant degradation.
- Important functionality affected.
- Workaround may exist.

**P3 — Medium**
- Limited impact.
- Non-critical functionality affected.

**P4 — Low**
- Minor issue.
- No significant business impact.

### 17.5 Incident Response Best Practices

- Acknowledge incidents quickly.
- Assign clear ownership.
- Focus on restoring service first.
- Communicate impact and progress.
- Maintain an incident timeline.
- Avoid unverified assumptions.
- Preserve evidence.
- Validate recovery.
- Create follow-up actions.

### 17.6 Mitigation vs Root Cause Fix

Mitigation restores service or reduces immediate impact.

Root cause remediation removes or reduces the underlying failure mechanism.

Example:

- Mitigation: Roll back the latest deployment.
- Root cause fix: Correct an inefficient database query introduced by the deployment and add a regression test.

---

# 18. Root Cause Analysis (RCA)

### 18.1 What is RCA?

Root Cause Analysis is a structured investigation to identify the underlying reason for an incident and determine how to prevent recurrence.

### 18.2 RCA Process

1. Define the incident.
2. Identify the business impact.
3. Build an accurate timeline.
4. Collect logs, metrics, traces, and deployment data.
5. Identify the failure mechanism.
6. Distinguish root cause from contributing factors.
7. Define corrective actions.
8. Verify that corrective actions are effective.

### 18.3 Example: Kafka Consumer Lag

**Problem:**

A Kafka consumer group is experiencing continuously increasing lag.

**Symptoms:**
- Kafka lag increases.
- Processing delay increases.
- Compliance dashboards show stale data.
- Consumer CPU remains high.

**Investigation:**

Check:
- Consumer throughput.
- Processing duration.
- Partition assignment.
- Rebalance frequency.
- Database query latency.
- Retry volume.
- Consumer errors.

**Possible root cause:**

A downstream database query became slow after a data-volume increase. Each message takes longer to process, so the consumer cannot keep up with incoming traffic.

**Corrective actions:**
- Optimize the query.
- Add an appropriate index.
- Batch database writes where safe.
- Review consumer concurrency and partition count.
- Add lag-based alerts.
- Load-test the processing pipeline.

### 18.4 Five Whys Technique

Example:

**Problem:** Orders are delayed.

1. Why? Kafka consumers are processing slowly.
2. Why? Database writes are taking longer.
3. Why? A frequently executed query performs a table scan.
4. Why? The required index is missing.
5. Why? Query performance was not validated with production-scale data.

Root cause: Inadequate query performance validation and indexing.

The Five Whys technique is useful, but not every incident has one simple root cause.

### 18.5 RCA vs Symptom

| Symptom | Potential underlying cause |
|---|---|
| High API latency | Slow database query |
| High CPU | Inefficient computation or traffic spike |
| Kafka lag | Slow processing or insufficient capacity |
| HTTP 500 | Dependency failure or application defect |
| Pod restarts | OOM, liveness failure, or process crash |

Do not confuse the first visible symptom with the root cause.

---

# 19. Postmortems

### 19.1 What is a Postmortem?

A postmortem is a documented review of an incident that explains what happened, why it happened, how it was resolved, and what improvements are required.

A good postmortem is blameless.

The goal is to improve systems and processes rather than blame individuals.

### 19.2 Postmortem Structure

```text
1. Incident Summary
2. Severity
3. Start and End Time
4. Business Impact
5. Affected Services
6. Incident Timeline
7. Detection Method
8. Root Cause
9. Contributing Factors
10. Resolution
11. What Went Well
12. What Went Poorly
13. Corrective Actions
14. Owners and Due Dates
```

### 19.3 Example

**Incident:** Compliance dashboard stopped updating.

**Impact:** Users saw outdated compliance metrics.

**Root cause:** Kafka consumer processing was blocked by repeated database timeouts.

**Resolution:** Database capacity was restored, consumer processing recovered, and delayed messages were processed.

**Preventive actions:**
- Add database query timeout.
- Optimize slow queries.
- Add consumer lag alerts.
- Improve retry and dead-letter handling.
- Add a recovery runbook.
- Load-test the pipeline.

### 19.4 Blameless Culture

A blameless postmortem asks:

- What conditions allowed the failure?
- Why did the system not detect it earlier?
- Why did existing controls not prevent it?
- How can we make the system safer?

It does not focus on finding an individual to blame.

---

# 20. Disaster Recovery

### 20.1 What is Disaster Recovery?

Disaster Recovery (DR) is the strategy and process for restoring systems, applications, and data after a major disruptive event.

Examples:
- Cloud region outage.
- Data center failure.
- Accidental data deletion.
- Database corruption.
- Ransomware or security incident.
- Major infrastructure failure.

### 20.2 Disaster Recovery Architecture

```text
             Primary Region
                  |
          +-------+-------+
          |               |
       App Tier         Database
          |               |
          +-------+-------+
                  |
          Replication / Backup
                  |
                  v
             DR Region
                  |
          +-------+-------+
          |               |
       App Tier         Database
```

The DR environment may be fully running, partially provisioned, or provisioned on demand depending on the recovery strategy.

### 20.3 Disaster Recovery Strategies

| Strategy | Description | Relative cost | Recovery speed |
|---|---|---|---|
| Backup and Restore | Restore from backups | Low | Usually slowest |
| Pilot Light | Keep critical components ready | Low–Medium | Faster |
| Warm Standby | Maintain a smaller running environment | Medium–High | Faster |
| Multi-site Active/Active | Run workloads in multiple locations | High | Potentially fastest |

Actual recovery time depends on architecture, data replication, automation, and testing.

### 20.4 High Availability vs Disaster Recovery

| High Availability | Disaster Recovery |
|---|---|
| Handles component failures | Handles major disruptive events |
| Usually within a region or availability zone | Often involves another region or site |
| Uses redundancy and failover | Uses backups, replication, and recovery procedures |
| Aims to minimize ongoing downtime | Aims to restore service after a disaster |

### 20.5 Disaster Recovery Best Practices

- Maintain documented recovery procedures.
- Automate infrastructure provisioning.
- Replicate critical data appropriately.
- Protect backups from accidental deletion and ransomware.
- Test restoration regularly.
- Define RTO and RPO.
- Verify application dependencies in the DR environment.
- Assign recovery ownership.

A backup that has never been restored is not a proven recovery strategy.

---

# 21. Backup Strategy

### 21.1 What is a Backup?

A backup is a recoverable copy of data stored separately from the primary production data.

Backups protect against:
- Accidental deletion.
- Data corruption.
- Application defects.
- Infrastructure failures.
- Security incidents.

### 21.2 Backup Types

| Backup type | Description |
|---|---|
| Full backup | Copies the complete dataset |
| Incremental backup | Copies changes since the previous backup |
| Differential backup | Copies changes since the last full backup |
| Snapshot | Point-in-time representation of a storage resource |
| Transaction log backup | Captures database transaction log changes |

The exact behavior of snapshots and database backup mechanisms depends on the platform.

### 21.3 Backup Architecture

```text
Production Database
       |
       v
Scheduled Backup
       |
       v
Encrypted Backup Storage
       |
       +------> Retention Policy
       |
       +------> Cross-Region Copy
       |
       +------> Restore Testing
```

### 21.4 AWS Backup Options

- Amazon RDS automated backups.
- RDS manual snapshots.
- Amazon S3 versioning.
- S3 lifecycle policies.
- S3 replication.
- AWS Backup service.
- EBS snapshots.
- DynamoDB point-in-time recovery.

Choose a backup method based on the data store, recovery requirements, retention, and compliance requirements.

### 21.5 Backup Best Practices

1. Define backup frequency.
2. Define retention policies.
3. Encrypt backups.
4. Restrict backup deletion permissions.
5. Use cross-account or cross-region protection where required.
6. Test restores regularly.
7. Monitor backup job failures.
8. Document recovery procedures.
9. Align backup frequency with RPO.
10. Ensure application consistency when backing up related resources.

---

# 22. RTO and RPO

These are important disaster recovery metrics.

### 22.1 RTO — Recovery Time Objective

RTO defines the maximum acceptable time to restore a service after a disruption.

Example:

```text
RTO = 2 hours
```

The business expects the service to be restored within two hours.

### 22.2 RPO — Recovery Point Objective

RPO defines the maximum acceptable amount of data loss measured in time.

Example:

```text
RPO = 15 minutes
```

The business can tolerate losing up to approximately 15 minutes of recent data.

### 22.3 RTO vs RPO

| RTO | RPO |
|---|---|
| Focuses on service recovery time | Focuses on acceptable data loss |
| How quickly must we recover? | How much data can we lose? |
| Measured in time | Measured in time |
| Influences failover and recovery design | Influences backup and replication frequency |

### 22.4 Example

A banking application has:

```text
RTO = 30 minutes
RPO = 5 minutes
```

This means:
- Service should be restored within 30 minutes.
- Data loss should not exceed approximately 5 minutes of transactions.

A suitable architecture may require:
- Frequent transaction-log backups or replication.
- A ready secondary environment.
- Automated recovery procedures.
- Tested failover.
- Data consistency validation.

### 22.5 RTO and RPO Relationship

A lower RTO generally requires faster recovery capabilities.

A lower RPO generally requires more frequent backups or more continuous replication.

Both can increase cost and operational complexity.

---

# 23. Chaos Engineering

### 23.1 What is Chaos Engineering?

Chaos Engineering is the practice of deliberately introducing controlled failures into a system to discover weaknesses and validate resilience.

It is not random production destruction.

The goal is to test whether the system behaves correctly when expected failures occur.

### 23.2 Why Chaos Engineering?

Distributed systems experience:
- Network delays.
- Service failures.
- Database outages.
- Container crashes.
- Resource exhaustion.
- Message broker failures.
- Availability-zone disruptions.

Chaos Engineering validates failure handling before a real incident occurs.

### 23.3 Chaos Experiment Lifecycle

```text
Define Steady State
        |
        v
Define Hypothesis
        |
        v
Choose Controlled Experiment
        |
        v
Introduce Failure
        |
        v
Observe System Behavior
        |
        v
Compare With Hypothesis
        |
        v
Fix Weaknesses
        |
        v
Repeat Experiment
```

### 23.4 Example: Database Failure

**Hypothesis:**

If the database becomes unavailable, the application should return a controlled error instead of exhausting all request threads.

**Experiment:**
- Simulate database connection failure in a controlled environment.
- Send application traffic.
- Observe thread pool and connection pool behavior.
- Check circuit breaker behavior.
- Verify recovery after the database returns.

**Expected behavior:**
- Requests fail within a bounded timeout.
- Threads are not blocked indefinitely.
- Circuit breaker opens when configured thresholds are reached.
- The application recovers after the dependency becomes healthy.

### 23.5 Chaos Engineering Tools

Examples include:
- LitmusChaos.
- Chaos Mesh.
- Gremlin.
- AWS Fault Injection Service.

### 23.6 Chaos Engineering Best Practices

- Start in non-production environments.
- Define clear hypotheses.
- Limit experiment scope.
- Use blast-radius controls.
- Have rollback and stop conditions.
- Inform relevant teams.
- Monitor during experiments.
- Record results.
- Fix identified weaknesses.

Never run uncontrolled failure experiments against critical production systems.

---

# 24. Capacity Planning

### 24.1 What is Capacity Planning?

Capacity planning estimates the infrastructure resources required to support current and future workloads.

It helps answer:
- How many application instances are required?
- How much CPU and memory are needed?
- How many database connections are required?
- How many Kafka partitions and consumers are needed?
- How much storage will be required?
- When should we scale?

### 24.2 Important Capacity Metrics

| Resource | Metrics |
|---|---|
| CPU | Utilization, throttling |
| Memory | Heap, RSS, memory pressure |
| Network | Throughput, latency, packet drops |
| Disk | IOPS, throughput, capacity |
| Database | Connections, query throughput, storage |
| Kafka | Throughput, partition count, consumer lag |
| Application | Requests per second, latency, errors |

### 24.3 Capacity Planning Process

1. Measure current workload.
2. Identify peak traffic.
3. Analyze resource utilization.
4. Estimate future growth.
5. Identify bottlenecks.
6. Load-test the application.
7. Estimate infrastructure capacity.
8. Define scaling thresholds.
9. Monitor real-world performance.
10. Recalculate periodically.

### 24.4 Example: API Capacity Estimation

Suppose:
- Current peak traffic = 1,000 requests/second.
- One application instance handles 250 requests/second under the required latency target.
- Target utilization = 70%.

Required instance count:

\[
Instances =
\left\lceil
\frac{1000}{250 \times 0.70}
\right\rceil
\]

\[
Instances = \lceil 5.71 \rceil = 6
\]

So, approximately six instances are required under these assumptions.

Add further capacity for failures, traffic spikes, deployments, and growth.

This is only an initial estimate. Actual capacity must be validated using representative load tests.

### 24.5 Horizontal vs Vertical Scaling

| Horizontal scaling | Vertical scaling |
|---|---|
| Add more instances | Increase resources of an instance |
| Better for distributed workloads | Useful for workloads that benefit from larger machines |
| Requires load balancing and distributed coordination | Limited by instance size |
| Can improve availability | May create larger single-instance dependency |

### 24.6 Autoscaling

Autoscaling automatically adjusts infrastructure capacity based on defined metrics or schedules.

Examples:
- EC2 Auto Scaling Groups.
- Kubernetes Horizontal Pod Autoscaler.
- Kubernetes Cluster Autoscaler.
- ECS Service Auto Scaling.

Do not rely only on CPU. Consider request rate, latency, queue depth, and workload-specific metrics.

---

# 25. Production Readiness Reviews

### 25.1 What is a Production Readiness Review?

A Production Readiness Review (PRR) is a structured assessment performed before releasing a service or major change to production.

It checks whether the application is operationally ready, secure, reliable, scalable, and recoverable.

### 25.2 PRR Checklist

**Application readiness**
- [ ] Application starts and shuts down gracefully.
- [ ] Health checks are configured.
- [ ] Configuration is externalized.
- [ ] Error handling is consistent.
- [ ] Timeouts are configured.
- [ ] Retries use appropriate backoff and limits.
- [ ] Idempotency is implemented where needed.

**Observability**
- [ ] Structured logs are available.
- [ ] Metrics are exposed.
- [ ] Distributed tracing is enabled.
- [ ] Dashboards are created.
- [ ] Alerts are actionable.
- [ ] Trace and correlation IDs are propagated.

**Performance and scalability**
- [ ] Load testing is completed.
- [ ] Database queries are optimized.
- [ ] Connection pools are sized appropriately.
- [ ] Thread pools are configured.
- [ ] Autoscaling is configured where needed.
- [ ] Capacity estimates are documented.

**Reliability**
- [ ] Dependency failures are handled.
- [ ] Circuit breakers and timeouts are configured where appropriate.
- [ ] Kafka retry and DLQ behavior is validated.
- [ ] Graceful degradation is considered.
- [ ] Deployment rollback is tested.

**Security**
- [ ] Authentication and authorization are configured.
- [ ] Secrets are stored securely.
- [ ] TLS is enabled where required.
- [ ] Sensitive data is not logged.
- [ ] Dependencies are scanned.
- [ ] IAM permissions follow least privilege.

**Recovery**
- [ ] Backup strategy is documented.
- [ ] Restore procedure is tested.
- [ ] RTO and RPO are defined.
- [ ] Disaster recovery ownership is assigned.

**Operations**
- [ ] Runbooks are available.
- [ ] On-call ownership is defined.
- [ ] Incident escalation is documented.
- [ ] Post-deployment verification is planned.
- [ ] Known risks are documented.

### 25.3 Why PRR Matters

A service can pass functional testing and still fail in production because of:
- Missing alerts.
- Incorrect resource limits.
- No recovery strategy.
- Unbounded retries.
- Poor database connection management.
- Missing dashboards.
- Inadequate access controls.

PRR helps identify these gaps before production deployment.

---

# 26. End-to-End Observability Architecture

A typical enterprise observability architecture may look like this:

```text
                   USERS
                     |
                     v
                API Gateway
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Service A  Service B  Service C
          |          |          |
          +----------+----------+
                     |
          +----------+----------+
          |          |          |
          v          v          v
        Logs      Metrics     Traces
          |          |          |
          v          v          v
    Log Collector  Micrometer  OpenTelemetry
          |          |          |
          v          v          v
      Loki / ELK  Prometheus   Jaeger / Tempo
          |          |          |
          +----------+----------+
                     |
                     v
                  Grafana
                     |
           +---------+---------+
           |                   |
           v                   v
        Dashboards           Alerts
                               |
                               v
                       On-call Engineers
                               |
                               v
                      Incident Management
                               |
                               v
                          RCA / SRE
```

### Example: Enterprise Telecom GRC Platform

Consider a platform containing:
- Spring Boot microservices.
- Kafka-based event processing.
- PostgreSQL or RDS.
- S3-based document storage.
- React dashboards.
- External compliance integrations.

Observability requirements:

| Component | What to monitor |
|---|---|
| Spring Boot | API latency, errors, heap, GC |
| Kafka | Consumer lag, throughput, retries, DLQ |
| PostgreSQL | Connections, slow queries, locks |
| S3 | Upload failures, access errors |
| External integrations | Timeout, response code, latency |
| React frontend | Page load, JavaScript errors, user-facing failures |
| Kubernetes | Pod restarts, CPU, memory, node health |

Business-level observability should include:
- Number of compliance checks completed.
- Number of failed controls.
- Data ingestion delay.
- Number of pending records.
- Integration success rate.
- Time taken to generate reports.

Technical health alone does not guarantee that the business workflow is functioning correctly.

---

# 27. Common Production Troubleshooting Scenarios

## Scenario 1: API Latency Suddenly Increases

**Symptoms:**
- p95 latency increases from 300 ms to 3 seconds.
- HTTP 5xx rate increases.
- CPU is moderately high.

**Investigation:**
1. Check whether all endpoints are affected.
2. Check recent deployments.
3. Inspect traces for slow spans.
4. Check database query latency.
5. Inspect connection pool utilization.
6. Check external API response times.
7. Review JVM GC and thread metrics.

**Possible resolution:**
- Optimize slow queries.
- Fix downstream timeouts.
- Tune connection pools.
- Roll back a problematic deployment if necessary.

## Scenario 2: Kafka Consumer Lag Keeps Increasing

**Symptoms:**
- Producer throughput is normal.
- Consumer lag grows continuously.
- Business dashboards show stale information.

**Investigation:**
1. Check consumer throughput.
2. Check processing duration.
3. Check consumer errors and retries.
4. Check partition distribution.
5. Check database write latency.
6. Check rebalance frequency.

**Possible resolution:**
- Optimize processing.
- Increase consumer parallelism within partition limits.
- Fix slow database operations.
- Avoid unnecessary synchronous external calls.
- Use bounded retries and DLQ handling.

## Scenario 3: Application Container Keeps Restarting

**Symptoms:**
- Pod restarts repeatedly.
- Application becomes unavailable.
- Kubernetes reports restart activity.

**Investigation:**
1. Inspect pod events.
2. Check container termination reason.
3. Check previous container logs.
4. Inspect memory usage.
5. Check OOMKilled status.
6. Review liveness and startup probes.
7. Check recent configuration changes.

**Possible resolution:**
- Fix memory leaks.
- Tune JVM and container memory settings.
- Correct probe configuration.
- Fix startup dependencies.
- Adjust resource requests and limits based on measurements.

## Scenario 4: Database Is Unavailable

**Symptoms:**
- API requests fail.
- Connection pool is exhausted.
- Database health check fails.

**Investigation:**
1. Check database availability.
2. Check network connectivity.
3. Check database connection limits.
4. Check credentials and secret rotation.
5. Check connection pool metrics.
6. Review recent database deployments.

**Possible resolution:**
- Restore database availability.
- Fix network or authentication issues.
- Apply bounded timeouts.
- Use circuit breakers where appropriate.
- Validate recovery and retry behavior.

## Scenario 5: A Release Causes Production Errors

**Symptoms:**
- HTTP 500 increases immediately after deployment.
- A new application version is active.
- Previous version was healthy.

**Investigation:**
1. Compare deployment and incident timelines.
2. Check new application logs.
3. Compare configuration.
4. Inspect traces and database errors.
5. Validate backward compatibility.

**Possible resolution:**
- Roll back the release.
- Restore service.
- Identify the defect.
- Add regression tests.
- Improve deployment verification.

---

# 28. Important Interview Questions and Answers

### Q1. What is observability?

Observability is the ability to understand the internal behavior of a system using logs, metrics, and distributed traces. It helps engineers investigate both known and unknown production issues.

### Q2. What are the three pillars of observability?

Logs, metrics, and traces.

- Logs explain individual events.
- Metrics show numerical trends.
- Traces show request execution across distributed services.

### Q3. What is the difference between monitoring and observability?

Monitoring checks predefined conditions and alerts engineers when something is wrong. Observability provides enough telemetry to investigate why something is wrong, including unexpected problems.

### Q4. What is centralized logging?

Centralized logging collects logs from multiple services and application instances into a common searchable platform. It makes troubleshooting distributed applications easier.

### Q5. What is distributed tracing?

Distributed tracing tracks a request across multiple services using traces and spans. It helps identify slow services, failing dependencies, and end-to-end latency.

### Q6. What is OpenTelemetry?

OpenTelemetry is a vendor-neutral framework for generating, collecting, processing, and exporting telemetry such as logs, metrics, and traces.

### Q7. Is OpenTelemetry a monitoring tool?

It is an observability instrumentation and collection framework. It needs compatible backends or platforms for storage, querying, and visualization.

### Q8. What is Prometheus?

Prometheus is a time-series monitoring system that collects metrics, commonly through periodic scraping, and provides PromQL for querying them.

### Q9. What is Grafana?

Grafana is a visualization platform used to create dashboards and alerts using data from supported observability backends.

### Q10. What is the ELK stack?

ELK consists of Elasticsearch, Logstash, and Kibana. It is used to collect, process, index, search, and visualize logs.

### Q11. What is Loki?

Loki is a log aggregation system designed around label-based indexing. It integrates with Grafana for log exploration and dashboards.

### Q12. What is Jaeger?

Jaeger is a distributed tracing platform used to collect, search, and visualize traces and spans across microservices.

### Q13. What is the difference between Prometheus and Jaeger?

Prometheus focuses on metrics such as CPU, request rate, and error rate. Jaeger focuses on distributed traces that show how requests travel through services.

### Q14. What are SLIs, SLOs, and SLAs?

- SLI is the actual measurement.
- SLO is the target for that measurement.
- SLA is a formal service commitment to a customer.

### Q15. What is an error budget?

An error budget is the acceptable amount of unreliability derived from an SLO. It helps teams balance feature delivery with reliability improvements.

### Q16. What is the difference between RTO and RPO?

RTO is the maximum acceptable recovery time after a disruption. RPO is the maximum acceptable data loss measured in time.

### Q17. What is the difference between HA and DR?

High Availability minimizes downtime from component failures through redundancy and failover. Disaster Recovery restores services after major disruptive events, often involving another region or site.

### Q18. What is a blameless postmortem?

It is an incident review focused on system conditions, contributing factors, and preventive actions rather than blaming individuals.

### Q19. What is Chaos Engineering?

Chaos Engineering deliberately introduces controlled failures to validate system resilience and discover weaknesses before real incidents occur.

### Q20. How do you monitor a Spring Boot microservice in production?

I would use:
- Spring Boot Actuator and Micrometer for health and metrics.
- Prometheus for metrics collection.
- Grafana for dashboards.
- OpenTelemetry for distributed tracing.
- Loki or ELK for centralized logs.
- Alerting for critical SLO and infrastructure violations.

I would monitor API latency, error rate, traffic, JVM heap, GC pauses, thread pools, database connections, and Kafka consumer lag.

### Q21. How do you troubleshoot an incident in production?

First, I assess business impact and service health. Then I check dashboards, alerts, logs, and traces. I identify the affected component, correlate the timeline with deployments or infrastructure changes, and mitigate the issue. Once service is restored, I perform RCA and document preventive actions in a postmortem.

### Q22. What is the difference between average latency and p99 latency?

Average latency is the arithmetic mean of request durations. p99 latency is the threshold within which 99% of requests complete. p99 reveals tail latency that averages can hide.

### Q23. Why should we not alert on every metric threshold?

Too many alerts create alert fatigue. Engineers may miss important incidents. Alerts should be actionable, tied to user or business impact, and have clear ownership.

### Q24. What is production readiness?

Production readiness means the service has the necessary reliability, security, performance, observability, deployment, and recovery capabilities to operate safely in production.

### Q25. What is capacity planning?

Capacity planning estimates the resources needed to support expected workload and growth. It uses traffic, resource utilization, performance testing, and scaling requirements.

---

# 29. Quick Revision Cheat Sheet

| Topic | Remember |
|---|---|
| Observability | Logs + Metrics + Traces |
| SRE | Engineering discipline for reliability |
| Centralized logging | Collect logs from all services |
| Structured logging | Machine-readable JSON logs |
| Metrics | Numerical measurements over time |
| Counter | Monotonically increasing value |
| Gauge | Current value |
| Histogram | Distribution of observations |
| Golden signals | Latency, Traffic, Errors, Saturation |
| RED | Rate, Errors, Duration |
| USE | Utilization, Saturation, Errors |
| Trace | Complete request journey |
| Span | Individual operation within a trace |
| Trace ID | Identifies a distributed trace |
| OpenTelemetry | Vendor-neutral telemetry framework |
| Prometheus | Metrics collection and PromQL |
| Grafana | Dashboards and visualization |
| ELK | Elasticsearch, Logstash, Kibana |
| Loki | Label-based log aggregation |
| Jaeger | Distributed tracing |
| Alerting | Notify engineers about actionable issues |
| SLI | Actual service measurement |
| SLO | Reliability target |
| SLA | Customer commitment |
| Error budget | Allowed unreliability |
| Availability | Percentage of time service is available |
| Incident management | Detect, respond, recover, learn |
| RCA | Find underlying failure causes |
| Postmortem | Blameless incident review |
| DR | Recover after major disruption |
| Backup | Recoverable copy of data |
| RTO | Maximum recovery time |
| RPO | Maximum acceptable data loss |
| Chaos Engineering | Controlled failure experiments |
| Capacity planning | Estimate resources for workload |
| PRR | Verify production readiness |

---

# 30. SDE-2 Interview Preparation Checklist

You should be able to explain and implement the following:

## Core observability
- [ ] Explain logs, metrics, and traces with an architecture diagram.
- [ ] Explain centralized logging and structured JSON logs.
- [ ] Explain correlation IDs and trace IDs.
- [ ] Explain trace and span relationships.
- [ ] Explain W3C trace context propagation.
- [ ] Explain OpenTelemetry architecture.

## Monitoring tools
- [ ] Explain Prometheus pull-based scraping.
- [ ] Write basic PromQL queries.
- [ ] Explain Grafana dashboards and data sources.
- [ ] Compare ELK and Loki.
- [ ] Explain Jaeger and distributed trace investigation.
- [ ] Design actionable alerts.

## SRE fundamentals
- [ ] Explain SLI, SLO, and SLA.
- [ ] Calculate availability and error budgets.
- [ ] Explain p50, p95, and p99 latency.
- [ ] Explain RTO and RPO.
- [ ] Explain incident severity and escalation.
- [ ] Describe a blameless postmortem.

## Production engineering
- [ ] Troubleshoot high API latency.
- [ ] Troubleshoot Kafka consumer lag.
- [ ] Troubleshoot database connection exhaustion.
- [ ] Troubleshoot container restarts and OOMKilled events.
- [ ] Design a disaster recovery strategy.
- [ ] Explain backup and restore testing.
- [ ] Explain controlled chaos experiments.
- [ ] Perform basic capacity estimation.
- [ ] Prepare a production readiness checklist.

## Practical project

Build an observability setup for a Spring Boot microservices application:

1. Create two Spring Boot services.
2. Add Actuator and Micrometer.
3. Expose Prometheus metrics.
4. Configure Prometheus scraping.
5. Create Grafana dashboards.
6. Add structured JSON logging.
7. Collect logs using Loki and a compatible collector.
8. Add OpenTelemetry instrumentation.
9. Export traces to Jaeger or another compatible tracing backend.
10. Create alerts for high error rate and latency.
11. Simulate a database timeout.
12. Trace the failure across services.
13. Document an incident timeline and postmortem.

**SDE-2 expectation:** You should not only know the tools. You should be able to design an observability strategy, identify production bottlenecks, explain reliability trade-offs, and demonstrate how telemetry leads to faster incident resolution.

# 16.8 Production Engineering Scenarios — SDE-2 Troubleshooting Handbook

Production engineering is about diagnosing real-world failures, restoring service safely, identifying root causes, and preventing recurrence.

For an SDE-2 Java Full Stack Engineer, knowing Spring Boot, Kafka, AWS, Kubernetes, databases, and monitoring tools is not enough. You should be able to investigate failures systematically and explain your decisions.

This chapter covers 12 common production incidents using a consistent troubleshooting approach.

---

# 1. Production Incident Troubleshooting Framework

Before investigating individual scenarios, follow a structured approach.

## 1.1 The 7-Step Incident Response Process

```text
Incident Detected
       |
       v
Assess Business Impact
       |
       v
Check Dashboards and Alerts
       |
       v
Collect Logs, Metrics and Traces
       |
       v
Identify the Failure Domain
       |
       v
Mitigate and Restore Service
       |
       v
RCA + Preventive Actions
```

### Step 1: Assess impact

Determine:
- Is the entire application down?
- Are only specific APIs affected?
- How many users are impacted?
- Are transactions failing?
- Is data being lost or delayed?
- Is there a workaround?

### Step 2: Check recent changes

Investigate:
- Recent deployments.
- Configuration changes.
- Infrastructure changes.
- Database migrations.
- Certificate rotations.
- Traffic spikes.
- Third-party dependency changes.

### Step 3: Check the four golden signals

| Signal | What to investigate |
|---|---|
| Latency | Are requests taking longer? |
| Traffic | Has request volume increased? |
| Errors | Are HTTP 5xx errors increasing? |
| Saturation | Are CPU, memory, threads, or connections exhausted? |

### Step 4: Collect evidence

Use:
- Application logs.
- Metrics dashboards.
- Distributed traces.
- JVM thread dumps.
- JVM heap dumps.
- Kubernetes events.
- Database performance views.
- Kafka consumer group information.

### Step 5: Mitigate first

The immediate priority is restoring service.

Examples:
- Roll back a deployment.
- Scale application instances.
- Stop a runaway workload.
- Restore database connectivity.
- Switch to a healthy dependency.
- Reduce non-critical traffic.

### Step 6: Find the root cause

Do not stop at the visible symptom.

For example:

```text
API latency increased
       |
       v
Database query became slow
       |
       v
Connection pool became exhausted
       |
       v
Requests started waiting
       |
       v
API response time increased
```

### Step 7: Prevent recurrence

- Add regression tests.
- Add alerts.
- Improve resource limits.
- Add timeouts.
- Optimize queries.
- Improve deployment safety.
- Document a runbook.

---

# 2. Scenario: Application CPU Reaches 95%

<badge color="danger">High resource utilization</badge>

## 2.1 Problem Statement

A Spring Boot application is running in production.

Suddenly, CPU utilization reaches 95–100%.

Symptoms:
- API response time increases.
- Requests may time out.
- Application becomes slow.
- Kubernetes may throttle the container.
- Other services may be affected.

## 2.2 Possible Root Causes

| Root cause | Explanation |
|---|---|
| Infinite loop | A thread continuously executes without terminating |
| Inefficient algorithm | High computational complexity |
| Traffic spike | Too many requests arrive simultaneously |
| Excessive thread creation | Too many active threads consume CPU |
| GC overhead | JVM spends excessive time in garbage collection |
| Busy waiting | Threads continuously check a condition |
| Serialization overhead | Expensive JSON processing |
| Database result processing | Large result sets processed in memory |
| Regex issue | Catastrophic backtracking in a regular expression |

## 2.3 Troubleshooting Steps

**Step 1: Confirm CPU utilization**

Linux:

```bash
top
```

Or:

```bash
htop
```

Check:
- Which process consumes CPU?
- Is it Java?
- Is CPU usage high across all cores?
- Is usage sustained or temporary?

**Step 2: Identify high-CPU threads**

```bash
top -H -p <JAVA_PID>
```

This displays individual threads belonging to the Java process.

**Step 3: Capture thread dump**

```bash
jcmd <JAVA_PID> Thread.print > thread-dump.txt
```

Or:

```bash
jstack <JAVA_PID> > thread-dump.txt
```

**Step 4: Convert thread ID to hexadecimal**

Linux thread IDs are displayed in decimal by `top`.

Convert the thread ID to hexadecimal:

```bash
printf "%x\n" <TID>
```

Search for the hexadecimal ID in the thread dump under `nid`.

Example:

```text
"pool-3-thread-12" #42
nid=0x1a2b
RUNNABLE
```

If the same thread repeatedly appears in CPU profiling or thread dumps, investigate its stack.

**Step 5: Use profiling tools**

Useful tools:
- Java Flight Recorder (JFR).
- Java Mission Control (JMC).
- async-profiler.
- Your monitoring platform's CPU profiler.

**Step 6: Check GC activity**

```bash
jstat -gcutil <JAVA_PID> 1000
```

This samples GC utilization approximately every second.

Check:
- Frequent garbage collection.
- High GC time.
- Repeated full GC.
- Allocation rate.

## 2.4 Possible Solutions

| Problem | Solution |
|---|---|
| Infinite loop | Fix application logic |
| High algorithmic complexity | Optimize algorithm |
| Traffic spike | Scale horizontally and apply rate limiting |
| Excessive threads | Tune executor pools |
| GC overhead | Investigate allocation rate and heap pressure |
| Expensive serialization | Optimize payload size and serialization |
| Regex backtracking | Replace unsafe patterns |

## 2.5 Real Interview Answer

"First, I would confirm whether CPU utilization is high at the container, JVM process, or host level. Then I would identify the high-CPU threads using `top -H` and capture thread dumps. I would correlate the thread IDs with the Java thread dump and use JFR or a profiler to identify the expensive code path.

I would also check traffic volume, garbage collection, and recent deployments. After identifying the bottleneck, I would fix the code or tune the relevant resource configuration. If users are affected, I would scale horizontally or roll back the problematic release as an immediate mitigation."

## 2.6 Interview Follow-up Questions

**Q: Does high CPU always mean a memory problem?**

No. CPU and memory are different resources. High CPU can result from computation, traffic, inefficient algorithms, or garbage collection.

**Q: What is the difference between CPU utilization and CPU throttling?**

CPU utilization indicates how much CPU is being consumed. CPU throttling occurs when a container is restricted by its configured CPU limit.

**Q: Can increasing CPU limits solve the problem?**

It may provide more capacity, but it does not fix inefficient code or unbounded workload growth.

---

# 3. Scenario: JVM Heap Memory Continuously Increases

<badge color="danger">Potential memory leak</badge>

## 3.1 Problem Statement

A Spring Boot application starts with normal memory usage, but heap consumption continuously increases.

Eventually:
- Garbage collection becomes frequent.
- API latency increases.
- Full GC occurs.
- The application may throw `OutOfMemoryError`.
- Kubernetes may terminate the container.

## 3.2 Understand JVM Memory

```text
JVM Process
    |
    +---- Heap
    |       |
    |       +---- Young Generation
    |       +---- Old Generation
    |
    +---- Metaspace
    |
    +---- Thread Stacks
    |
    +---- Direct Memory
    |
    +---- JIT / Native Memory
```

Java heap contains Java objects.

However, total process memory is not the same as heap memory.

A container can run out of memory because of:
- Heap.
- Direct buffers.
- Thread stacks.
- Metaspace.
- Native libraries.
- Other native allocations.

## 3.3 Possible Root Causes

| Root cause | Example |
|---|---|
| Memory leak | Objects remain reachable unnecessarily |
| Static collection | Objects stored forever in static maps |
| Unbounded cache | Cache has no maximum size |
| ThreadLocal leak | Thread-local values retained by pooled threads |
| Large result sets | Entire database results loaded into memory |
| Large object creation | Repeated creation of large collections |
| Event listener leak | Listeners are never removed |
| Incorrect buffering | Large files buffered entirely in heap |

## 3.4 Troubleshooting Steps

**Step 1: Check heap utilization**

```bash
jstat -gcutil <JAVA_PID> 1000
```

Check whether old-generation usage continuously increases after garbage collection.

**Step 2: Capture heap dump**

```bash
jcmd <JAVA_PID> GC.heap_dump /tmp/heap.hprof
```

Heap dumps can contain sensitive application data. Store and analyze them securely.

**Step 3: Analyze heap dump**

Tools:
- Eclipse Memory Analyzer (MAT).
- Java Mission Control.
- VisualVM.

Look for:
- Dominator tree.
- Retained heap.
- Large collections.
- Unexpected object counts.
- Paths to GC roots.

**Step 4: Identify retained objects**

Example:

```java
public class CacheService {

    private static final Map<String, Object> CACHE =
        new HashMap<>();

    public void put(String key, Object value) {
        CACHE.put(key, value);
    }
}
```

If entries are never removed, the map can grow indefinitely.

**Step 5: Check allocation behavior**

Use JFR to identify:
- High object allocation rate.
- Large allocations.
- Frequent temporary objects.
- Allocation hot spots.

## 3.5 Possible Solutions

| Problem | Solution |
|---|---|
| Unbounded cache | Add maximum size and TTL |
| Static collection | Remove unnecessary retained references |
| Large DB result | Use pagination or streaming |
| ThreadLocal leak | Call `remove()` when appropriate |
| Excessive allocations | Reduce temporary object creation |
| Large payloads | Stream or process in chunks |

Example bounded cache using Caffeine:

```java
Cache<String, Object> cache =
    Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofMinutes(30))
        .build();
```

## 3.6 Memory Leak vs High Memory Usage

| Memory leak | High memory usage |
|---|---|
| Unwanted objects remain reachable | Memory is used intentionally |
| Usage may grow over time | Usage may stabilize |
| GC cannot reclaim retained objects | GC can reclaim temporary objects |
| Often requires code correction | May require capacity or allocation optimization |

## 3.7 Real Interview Answer

"I would first check heap utilization and garbage collection trends. If heap usage continuously increases even after GC, I would capture a heap dump and analyze retained objects using Eclipse MAT. I would inspect the dominator tree and paths to GC roots to identify objects that are unexpectedly retained.

I would also check caches, static collections, ThreadLocal usage, and large database result sets. Once I identify the source, I would fix the retention issue, add memory-related monitoring, and validate the fix under load."

---

# 4. Scenario: Kubernetes Pods Repeatedly Restart

<badge color="danger">Container instability</badge>

## 4.1 Problem Statement

A Kubernetes deployment has three replicas.

One or more pods repeatedly restart.

Symptoms:
- Pod restart count increases.
- Application becomes intermittently unavailable.
- Deployment never reaches the desired ready state.
- Users receive intermittent errors.

## 4.2 Common Pod States and Reasons

| State / reason | Meaning |
|---|---|
| CrashLoopBackOff | Container repeatedly exits and Kubernetes backs off before restarting |
| OOMKilled | Container was killed due to memory pressure |
| ImagePullBackOff | Kubernetes cannot pull the image |
| Pending | Pod cannot be scheduled yet |
| Error | Container exited unsuccessfully |
| CreateContainerConfigError | Container configuration is invalid |
| Evicted | Pod was evicted, often due to node resource pressure |

## 4.3 Troubleshooting Commands

List pods:

```bash
kubectl get pods -n production
```

Check details:

```bash
kubectl describe pod <POD_NAME> -n production
```

Check current logs:

```bash
kubectl logs <POD_NAME> -n production
```

Check previous container logs:

```bash
kubectl logs <POD_NAME> --previous -n production
```

Check events:

```bash
kubectl get events -n production \
  --sort-by=.metadata.creationTimestamp
```

Check resource usage:

```bash
kubectl top pods -n production
```

Check deployment:

```bash
kubectl describe deployment <DEPLOYMENT_NAME> -n production
```

## 4.4 Root Cause Analysis

### Case A: OOMKilled

Possible causes:
- JVM heap is too large for container memory.
- Memory leak.
- Direct memory usage.
- Too many threads.
- Large requests or file processing.

Solution:
- Capture heap dump when feasible.
- Analyze JVM memory.
- Align heap and native memory usage with container limits.
- Optimize allocation.
- Review Kubernetes requests and limits.

### Case B: Liveness Probe Failure

Possible causes:
- Application is deadlocked.
- Application is overloaded.
- Probe endpoint is too slow.
- Probe starts before application initialization completes.

Solution:
- Configure startup probe for slow-starting applications.
- Configure reasonable liveness thresholds.
- Avoid making liveness depend on every downstream service.

### Case C: Application Startup Failure

Possible causes:
- Invalid configuration.
- Database credentials incorrect.
- Missing environment variable.
- Database migration failure.
- Port conflict.

Solution:
- Check previous container logs.
- Validate ConfigMaps and Secrets.
- Check startup dependencies.
- Verify application configuration.

### Case D: ImagePullBackOff

Possible causes:
- Incorrect image name or tag.
- Missing image pull credentials.
- Registry unavailable.
- Image does not exist.

Solution:
- Validate image URI.
- Check image pull secret.
- Verify ECR access permissions.
- Confirm that the image exists.

## 4.5 Important Kubernetes Concepts

**Readiness probe:** Determines whether the pod should receive traffic.

**Liveness probe:** Determines whether the container should be restarted.

**Startup probe:** Protects slow-starting applications from premature liveness failures.

## 4.6 Real Interview Answer

"I would first check pod status and restart count using `kubectl get pods`. Then I would inspect `kubectl describe pod`, events, and previous container logs. I would identify whether the issue is OOMKilled, a probe failure, an application crash, or an image/configuration problem.

If it is memory-related, I would inspect JVM memory and container limits. If it is a probe issue, I would validate probe endpoints and thresholds. After restoring the pod, I would add monitoring and address the underlying problem."

---

# 5. Scenario: API Latency Suddenly Increases

<badge color="danger">User-facing degradation</badge>

## 5.1 Problem Statement

An API normally responds in 200 ms.

Suddenly, response time increases to 3–5 seconds.

Symptoms:
- p95 and p99 latency increase.
- Users report slow pages.
- Gateway timeouts increase.
- Some requests return HTTP 504 or 500.

## 5.2 Possible Root Causes

| Root cause | Explanation |
|---|---|
| Slow database query | Query takes longer |
| Missing index | Database performs expensive scans |
| N+1 query | Many database calls per request |
| Thread pool exhaustion | Requests wait for worker threads |
| Connection pool exhaustion | Requests wait for DB connections |
| Slow external API | Downstream service delays response |
| GC pauses | JVM pauses during garbage collection |
| Network latency | Communication between services is slow |
| Lock contention | Threads wait for shared locks |
| Traffic spike | Request volume exceeds capacity |

## 5.3 Troubleshooting Steps

**Step 1: Check latency percentiles**

Look at:
- p50.
- p95.
- p99.

Determine whether the problem affects all requests or only a small percentage.

**Step 2: Check request traffic and errors**

Look for:
- Sudden traffic growth.
- HTTP 5xx increase.
- Timeout increase.
- Specific endpoint degradation.

**Step 3: Inspect distributed traces**

Example:

```text
API Gateway       50 ms
Order Service    100 ms
Payment Service  200 ms
Database        3,000 ms
```

The database operation is the main latency contributor.

**Step 4: Inspect database**

Use:
- Slow query logs.
- Query execution plans.
- Active connection count.
- Lock waits.
- Database CPU and I/O.

**Step 5: Inspect JVM**

Check:
- GC pauses.
- Active threads.
- Executor queue size.
- CPU utilization.
- Connection pool metrics.

## 5.4 Possible Solutions

| Cause | Solution |
|---|---|
| Slow query | Optimize SQL and indexes |
| N+1 query | Use fetch joins or batching |
| Thread pool exhaustion | Fix blocking calls and tune pool |
| Connection pool exhaustion | Fix connection leaks and query delays |
| Slow external API | Apply timeout, circuit breaker, and fallback |
| GC pauses | Reduce allocation pressure and investigate heap |
| Traffic spike | Autoscale and rate-limit |
| Lock contention | Reduce critical sections and improve concurrency design |

## 5.5 Example: Database Query Optimization

Problematic query:

```sql
SELECT *
FROM compliance_controls
WHERE status = 'PENDING'
ORDER BY created_at DESC;
```

If this query runs frequently against a large table, inspect its execution plan.

Potential index:

```sql
CREATE INDEX idx_controls_status_created
ON compliance_controls(status, created_at);
```

The correct index depends on database behavior, selectivity, query shape, and write overhead. Verify using `EXPLAIN` or the database's equivalent.

## 5.6 Real Interview Answer

"I would first check p95 and p99 latency and determine whether all endpoints are affected. Then I would compare traffic, error rate, CPU, memory, and database connection usage. Distributed tracing would help identify which service or dependency consumes the most time.

If the database is slow, I would inspect query plans and connection metrics. If the issue is thread pool exhaustion or an external dependency, I would investigate those separately. I would mitigate user impact through rollback, scaling, or controlled traffic reduction before implementing the permanent fix."

---

# 6. Scenario: Database Connections Are Exhausted

<badge color="danger">Connection pool exhaustion</badge>

## 6.1 Problem Statement

A Spring Boot service uses HikariCP to connect to PostgreSQL or MySQL.

Suddenly, the application cannot obtain database connections.

Symptoms:
- API requests wait.
- Connection acquisition timeouts occur.
- HTTP 500 errors increase.
- Application threads block while waiting for connections.

Example error:

```text
Connection is not available,
request timed out after 30000ms.
```

## 6.2 Understand Connection Pooling

Opening a database connection for every request is expensive.

A connection pool maintains reusable database connections.

```text
HTTP Requests
      |
      v
Spring Boot Service
      |
      v
HikariCP Connection Pool
      |
      +---- Connection 1 ----> Database
      |
      +---- Connection 2 ----> Database
      |
      +---- Connection 3 ----> Database
      |
      +---- Connection N ----> Database
```

Requests borrow connections and return them when the transaction or database operation completes.

## 6.3 Possible Root Causes

1. Connections are not released.
2. Long-running queries hold connections.
3. Long transactions.
4. Database is slow.
5. Application traffic increased.
6. Pool size is too small.
7. Database connection limit is reached.
8. Transactions include external HTTP calls.
9. Incorrect connection management in custom JDBC code.

## 6.4 Troubleshooting Steps

**Step 1: Check HikariCP metrics**

Useful metrics:
- Active connections.
- Idle connections.
- Pending threads.
- Maximum pool size.
- Connection acquisition time.

**Step 2: Check database sessions**

PostgreSQL:

```sql
SELECT
    state,
    COUNT(*)
FROM pg_stat_activity
GROUP BY state;
```

Find long-running queries:

```sql
SELECT
    pid,
    now() - query_start AS duration,
    state,
    query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY duration DESC;
```

**Step 3: Check transactions**

Look for:
- Long-running transactions.
- Idle-in-transaction sessions.
- Lock waits.
- Queries that are waiting indefinitely.

**Step 4: Review application code**

Problematic pattern:

```java
@Transactional
public void processOrder() {

    orderRepository.save(order);

    // Slow external HTTP request inside transaction
    externalService.call();

}
```

The database transaction may hold a connection while waiting for the external service.

Better approach:

- Keep database transactions short.
- Avoid external network calls inside long-running transactions.
- Separate workflow steps carefully.
- Use an outbox or asynchronous workflow when appropriate.

## 6.5 HikariCP Configuration

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
```

These are illustrative values, not universal production defaults.

The total maximum connections across all application instances must fit within the database connection budget.

For example:

```text
10 application instances
× 20 maximum connections
= 200 potential connections
```

The database must have capacity for these connections plus other consumers and operational headroom.

## 6.6 Possible Solutions

- Fix connection leaks.
- Optimize slow queries.
- Reduce transaction duration.
- Tune pool size based on database capacity.
- Add appropriate database capacity.
- Apply query timeouts.
- Monitor pending connection requests.
- Avoid excessive application replicas with oversized pools.

## 6.7 Real Interview Answer

"I would inspect HikariCP active, idle, and pending connection metrics. Then I would check database sessions and long-running transactions. I would review whether connections are held for too long because of slow queries or external calls inside transactions.

I would fix the underlying cause before simply increasing the pool size. Increasing pool size without checking database capacity can make the situation worse."

---

# 7. Scenario: Kafka Consumer Lag Grows

<badge color="danger">Asynchronous processing delay</badge>

## 7.1 Problem Statement

A Kafka producer publishes messages continuously, but consumers cannot process them quickly enough.

Symptoms:
- Consumer lag increases.
- Data processing becomes delayed.
- Dashboards show stale information.
- Messages may remain unprocessed for a long time.

## 7.2 What is Consumer Lag?

Consumer lag is the difference between the latest available offset and the consumer group's committed or processed position, depending on the monitoring definition.

Conceptually:

\[
Consumer\ Lag = Latest\ Offset - Consumer\ Position
\]

A growing lag indicates that consumers are falling behind.

## 7.3 Possible Root Causes

| Root cause | Explanation |
|---|---|
| Slow processing | Each message takes too long |
| Insufficient consumers | Not enough parallel processing |
| Too few partitions | Limits consumer parallelism |
| Database bottleneck | Consumers wait for DB writes |
| Frequent rebalancing | Consumers repeatedly redistribute partitions |
| Retry storm | Failed messages are repeatedly retried |
| External API delay | Consumers wait for downstream systems |
| Consumer errors | Messages repeatedly fail |
| Large messages | Deserialization and processing are expensive |

## 7.4 Troubleshooting Steps

Check consumer groups:

```bash
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --group compliance-group
```

Inspect:
- Current offset.
- Log end offset.
- Lag.
- Partition assignment.
- Consumer membership.

Check application metrics:
- Message processing rate.
- Processing duration.
- Retry count.
- Error count.
- Database write latency.
- Rebalance count.

## 7.5 Important Partition Rule

A consumer group can have at most one active consumer assigned to a given partition at a time.

Example:

```text
Topic: compliance-events
Partitions: 4

Consumer Group:
  Consumer 1 --> Partition 0
  Consumer 2 --> Partition 1
  Consumer 3 --> Partition 2
  Consumer 4 --> Partition 3
```

Adding more consumers than partitions does not increase active parallelism for that topic within the group.

## 7.6 Possible Solutions

| Cause | Solution |
|---|---|
| Slow processing | Optimize message processing |
| DB bottleneck | Batch writes or optimize queries |
| Too few partitions | Increase partitions if appropriate |
| Insufficient consumers | Add consumers up to useful partition parallelism |
| Rebalancing | Review membership stability and consumer settings |
| Retry storm | Use bounded retries and DLQ |
| Slow external API | Use asynchronous integration or bounded concurrency |

### Important: Do Not Increase Partitions Blindly

Changing partition count can affect key-based ordering and partition distribution. Evaluate ordering requirements and consumer behavior before increasing partitions.

## 7.7 Real Interview Answer

"I would first verify consumer lag by partition and check whether the lag is growing continuously or only temporarily. Then I would inspect message processing duration, consumer throughput, rebalance frequency, retry count, and downstream database latency.

If processing is slow, I would optimize the consumer logic or database operations. If parallelism is insufficient, I would evaluate partition count and consumer concurrency. I would also validate retry and DLQ handling so poison messages do not repeatedly block processing."

---

# 8. Scenario: Disk Storage Reaches 100%

<badge color="danger">Storage exhaustion</badge>

## 8.1 Problem Statement

A production server or Kubernetes node runs out of disk space.

Symptoms:
- Application cannot write files.
- Logs stop being written.
- Database writes may fail.
- Containers may crash.
- Applications become unstable.

## 8.2 Possible Root Causes

- Excessive application logs.
- Log rotation not configured.
- Large temporary files.
- Old deployment artifacts.
- Docker images and unused layers.
- Database logs or backups.
- Large heap dumps.
- Unbounded file uploads.
- Container ephemeral storage exhaustion.

## 8.3 Troubleshooting Commands

Check filesystem usage:

```bash
df -h
```

Check inode usage:

```bash
df -i
```

Find large directories:

```bash
du -sh /var/log/*
```

Find large files:

```bash
find /var/log -type f -size +500M -exec ls -lh {} \;
```

Check deleted files still held open:

```bash
lsof +L1
```

A deleted file can continue consuming disk space while a process keeps its file descriptor open.

## 8.4 Docker Investigation

Check disk usage:

```bash
docker system df
```

List containers:

```bash
docker ps -a
```

Inspect images:

```bash
docker images
```

Do not blindly run destructive cleanup commands in production.

For example, removing unused images or volumes can affect recovery or workloads if done without verification.

## 8.5 Possible Solutions

- Configure log rotation.
- Move logs to centralized storage.
- Remove verified obsolete temporary files.
- Clean unused artifacts safely.
- Configure retention policies.
- Increase storage capacity when justified.
- Monitor disk and inode utilization.
- Configure Kubernetes ephemeral-storage requests and limits.

### Example log rotation

A log rotation policy should define:
- Maximum log file size.
- Number of retained files.
- Compression.
- Rotation frequency.
- Ownership and permissions.

## 8.6 Real Interview Answer

"I would first check filesystem and inode usage using `df -h` and `df -i`. Then I would identify large directories with `du` and inspect logs, temporary files, Docker storage, and database files.

I would remove only verified disposable files, restore sufficient free space, and confirm application recovery. For permanent prevention, I would configure log rotation, retention, centralized logging, disk alerts, and storage capacity monitoring."

---

# 9. Scenario: TLS Certificate Expires

<badge color="danger">Security and connectivity incident</badge>

## 9.1 Problem Statement

An application uses HTTPS to communicate with an external service.

The TLS certificate expires.

Symptoms:
- HTTPS handshake fails.
- External API calls fail.
- Browser displays certificate warnings.
- Java applications throw SSL exceptions.

Example:

```text
javax.net.ssl.SSLHandshakeException:
PKIX path validation failed
```

Possible messages include certificate expiration or trust-chain validation failures.

## 9.2 Understand TLS Certificate Validation

During TLS validation, the client checks:
- Certificate validity period.
- Hostname or Subject Alternative Name.
- Certificate chain.
- Issuer trust.
- Certificate signature.
- Revocation status, where configured.

## 9.3 Possible Root Causes

- Leaf certificate expired.
- Intermediate certificate expired.
- Root certificate is not trusted.
- Incorrect hostname.
- Certificate chain is incomplete.
- Incorrect truststore.
- Certificate rotation was not completed.
- System clock is incorrect.

## 9.4 Troubleshooting Commands

Inspect certificate:

```bash
openssl s_client \
  -connect api.example.com:443 \
  -servername api.example.com
```

Inspect expiration:

```bash
openssl s_client \
  -connect api.example.com:443 \
  -servername api.example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -dates
```

Check certificate details:

```bash
openssl x509 -in certificate.pem -text -noout
```

Check Java truststore:

```bash
keytool -list -keystore truststore.jks
```

## 9.5 Possible Solutions

1. Obtain or renew the certificate.
2. Verify the full certificate chain.
3. Update the certificate in the relevant service or load balancer.
4. Update truststores if the trusted CA has changed.
5. Reload or restart components if required.
6. Validate hostname and expiry.
7. Confirm all instances use the updated certificate.

Do not disable certificate validation as a workaround.

## 9.6 Prevention

- Monitor certificate expiration.
- Automate certificate renewal.
- Alert well before expiry.
- Test certificate rotation.
- Monitor every public and internal certificate.
- Validate truststores.
- Maintain ownership of certificates.

## 9.7 Real Interview Answer

"I would first identify whether the failure is caused by an expired leaf certificate, an incomplete chain, hostname mismatch, or an untrusted CA. I would inspect the certificate using OpenSSL and verify its validity and chain.

If it has expired, I would coordinate renewal and deploy the updated certificate to the relevant endpoint or truststore. I would then validate the TLS handshake from the application environment. For prevention, I would automate renewal and add expiration alerts."

---

# 10. Scenario: Deployment Causes Production Failure

<badge color="danger">Release incident</badge>

## 10.1 Problem Statement

A new application version is deployed.

Immediately after deployment:
- API errors increase.
- Some endpoints fail.
- Application pods become unhealthy.
- Database operations fail.
- Users cannot complete critical workflows.

## 10.2 Possible Root Causes

| Root cause | Example |
|---|---|
| Application bug | NullPointerException |
| Configuration issue | Incorrect database URL |
| Database migration issue | Column missing |
| Backward incompatibility | Old service cannot read new message format |
| Dependency issue | New library causes startup failure |
| Resource regression | Increased memory consumption |
| Security configuration | Incorrect role mapping |
| Incorrect environment variable | Missing API key |
| Deployment mismatch | Inconsistent application versions |

## 10.3 Troubleshooting Steps

**Step 1: Check deployment timeline**

Determine whether errors started immediately after deployment.

**Step 2: Compare versions**

Check:
- Previous version.
- New version.
- Configuration changes.
- Database migration changes.
- Dependency changes.

**Step 3: Inspect logs and traces**

Identify:
- Startup failures.
- Exception stack traces.
- Failed downstream calls.
- Database errors.

**Step 4: Check deployment health**

Kubernetes:

```bash
kubectl rollout status deployment/order-service
```

Inspect rollout history:

```bash
kubectl rollout history deployment/order-service
```

**Step 5: Mitigate**

If the new release is responsible and rollback is safe:

```bash
kubectl rollout undo deployment/order-service
```

Verify the deployment and user-facing workflows afterward.

## 10.4 Deployment Strategies

| Strategy | Description |
|---|---|
| Rolling | Replace old instances gradually |
| Blue-Green | Run old and new environments, then switch traffic |
| Canary | Send a small percentage of traffic to the new version |
| Recreate | Stop old version and start new version |

Canary deployments help identify problems before full rollout.

## 10.5 Database Migration Warning

Rolling back application code does not automatically roll back database changes.

For example:

```text
Version 1:
customer.name

Version 2:
customer.first_name
customer.last_name
```

A safe migration may require an expand-and-contract approach:

1. Add new columns without removing old columns.
2. Deploy code compatible with both schemas.
3. Migrate data.
4. Switch application usage.
5. Remove old columns only after all old versions are retired.

## 10.6 Real Interview Answer

"I would correlate the incident start time with the deployment timeline and inspect the new version's logs, health checks, and error metrics. If the release is clearly responsible, I would roll back to the last known healthy version, assuming rollback is compatible with database and message changes.

After restoring service, I would compare code and configuration changes, reproduce the issue, add regression tests, and improve deployment validation through canary or blue-green releases."

---

# 11. Scenario: Traffic Suddenly Increases 10 Times

<badge color="warning">Traffic surge</badge>

## 11.1 Problem Statement

A service normally receives 1,000 requests per second.

Suddenly, traffic increases to 10,000 requests per second.

Symptoms:
- CPU reaches 100%.
- API latency increases.
- Database connections are exhausted.
- HTTP 429, 502, or 503 errors increase.
- Queues grow.
- Application instances become unhealthy.

## 11.2 Possible Root Causes

- Marketing campaign.
- Product launch.
- Unexpected customer activity.
- Retry storm.
- Bot traffic.
- DDoS or abusive traffic.
- Downstream service retry amplification.
- Missing caching.
- Insufficient autoscaling.

## 11.3 Immediate Response

1. Confirm whether the traffic is legitimate.
2. Check request rate and error rate.
3. Identify the most heavily used endpoints.
4. Inspect CPU, memory, database, and network.
5. Apply rate limiting if required.
6. Scale application instances where capacity allows.
7. Protect downstream dependencies.
8. Disable non-critical expensive operations if appropriate.

## 11.4 Architecture for Traffic Handling

```text
             Incoming Traffic
                    |
                    v
              CloudFront / CDN
                    |
                    v
             API Gateway / ALB
                    |
                    v
               Rate Limiter
                    |
                    v
              Load Balancer
                    |
          +---------+---------+
          |         |         |
          v         v         v
       App 1      App 2     App N
          |         |         |
          +---------+---------+
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Redis    Database    Kafka
```

## 11.5 Possible Solutions

### Horizontal scaling

Add more application instances.

### Caching

Use Redis or CDN caching for frequently accessed data.

### Rate limiting

Protect services from excessive traffic.

Example conceptual token bucket:

```text
Maximum 100 requests per user per minute.
```

### Asynchronous processing

Move non-critical heavy operations to Kafka or SQS.

### Database optimization

- Connection pooling.
- Read replicas.
- Query optimization.
- Caching.
- Appropriate indexes.

### Backpressure

Prevent producers or upstream services from overwhelming downstream consumers.

## 11.6 Important Warning: Scaling Is Not Always Enough

If all application instances share a database with a fixed connection limit, adding more application replicas may increase database connection pressure.

For example:

```text
5 instances × 20 connections = 100

20 instances × 20 connections = 400
```

Scaling the application without coordinating database capacity can worsen the incident.

## 11.7 Real Interview Answer

"I would first determine whether the traffic increase is legitimate or malicious. Then I would identify which endpoints are consuming the most resources and inspect CPU, latency, error rate, database connections, and queue depth.

For immediate protection, I would apply rate limiting, scale horizontally where possible, and use caching for frequently requested data. I would also protect downstream dependencies and move suitable workloads to asynchronous processing. After the incident, I would perform capacity planning and load testing for the new traffic level."

---

# 12. Scenario: Database Becomes Unavailable

<badge color="danger">Critical dependency failure</badge>

## 12.1 Problem Statement

A Spring Boot application cannot connect to its database.

Symptoms:
- API requests fail.
- Connection acquisition times out.
- Health checks report database failure.
- Background jobs stop processing.
- Transactions fail.

## 12.2 Possible Root Causes

| Cause | Example |
|---|---|
| Database process failure | Database instance crashed |
| Network issue | Application cannot reach database |
| Security group issue | Port blocked |
| Credential issue | Password changed |
| Connection limit | Too many sessions |
| Storage exhaustion | Database cannot write |
| Failover | Primary database changed |
| DNS issue | Endpoint resolves incorrectly |
| Resource exhaustion | Database CPU or memory saturated |

## 12.3 Troubleshooting Steps

**Step 1: Check database availability**

For PostgreSQL:

```bash
pg_isready -h <DB_HOST> -p 5432
```

**Step 2: Check connectivity**

```bash
nc -vz <DB_HOST> 5432
```

**Step 3: Check application logs**

Look for:
- Connection refused.
- Connection timeout.
- Authentication failure.
- DNS resolution errors.
- SSL errors.

**Step 4: Check cloud infrastructure**

For AWS RDS:
- Instance status.
- Events.
- CPU and memory.
- Free storage.
- Database connections.
- Network security groups.
- Subnet and route configuration.
- Failover events.

**Step 5: Check application behavior**

- Connection pool exhaustion.
- Retry storm.
- Long-running transactions.
- Incorrect endpoint configuration.

## 12.4 Immediate Mitigation

Depending on the architecture:
- Restore database availability.
- Perform controlled failover.
- Route traffic to a healthy replica where supported.
- Reduce non-critical workloads.
- Return controlled errors for operations that cannot proceed.
- Pause background processing if necessary.

Do not automatically retry every failed request indefinitely.

## 12.5 Resilience Design

```text
Spring Boot Service
        |
        v
Connection Pool
        |
        v
Database
        |
        +------> Timeout
        |
        +------> Circuit Breaker
        |
        +------> Controlled Retry
        |
        +------> Fallback / Error Response
```

A fallback is only safe when it preserves business correctness.

For example, returning cached product information may be acceptable. Pretending that a financial transaction succeeded when the database is unavailable is not.

## 12.6 Real Interview Answer

"I would first determine whether the database itself is unavailable or whether the issue is network, authentication, or connection-pool related. I would check application logs, database health, cloud events, network connectivity, and active connections.

For immediate mitigation, I would restore database connectivity or use a controlled failover if the architecture supports it. I would ensure the application uses bounded timeouts and controlled retries so the failure does not exhaust all application threads. After recovery, I would validate data consistency and investigate the root cause."

---

# 13. Scenario: One Microservice Becomes Unresponsive

<badge color="danger">Distributed system failure</badge>

## 13.1 Problem Statement

A system has multiple microservices.

One service becomes unresponsive, while other services continue running.

Example:

```text
API Gateway
     |
     v
Order Service
     |
     v
Payment Service  <--- Unresponsive
     |
     v
Inventory Service
```

Symptoms:
- Requests to Payment Service time out.
- Order Service threads become blocked.
- API latency increases.
- Other services may become overloaded.
- Cascading failures may occur.

## 13.2 Possible Root Causes

- CPU or memory exhaustion.
- Thread pool exhaustion.
- Database unavailable.
- Deadlock.
- Slow external dependency.
- Network partition.
- Connection pool exhaustion.
- Infinite loop.
- Garbage collection pauses.
- Application process is alive but not making progress.

## 13.3 Troubleshooting Steps

**Step 1: Check service health**

- Is the process running?
- Is the pod ready?
- Is the readiness endpoint responding?
- Is the service receiving traffic?

**Step 2: Check resource utilization**

- CPU.
- Memory.
- JVM heap.
- GC pauses.
- Active threads.
- Thread pool queue.

**Step 3: Capture thread dump**

```bash
jcmd <JAVA_PID> Thread.print
```

Look for:
- BLOCKED threads.
- WAITING threads.
- Deadlocks.
- Threads waiting for database connections.
- Threads waiting for downstream HTTP responses.

**Step 4: Check downstream dependencies**

- Database.
- Kafka.
- Redis.
- External APIs.
- DNS and network.

**Step 5: Check distributed traces**

Identify which operation is taking too long.

## 13.4 How to Prevent Cascading Failure

### Timeout

Do not wait indefinitely for downstream services.

### Circuit Breaker

Temporarily stop calling an unhealthy dependency after configured failure conditions are reached.

### Bulkhead

Isolate resources so one failing dependency does not consume all application threads or connections.

### Retry with Backoff

Retry transient failures with bounded attempts and increasing delays.

### Rate Limiting

Protect a service from excessive incoming requests.

### Graceful Degradation

Provide limited functionality when a non-critical dependency fails.

## 13.5 Example Resilience4j Configuration

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 20
        minimumNumberOfCalls: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10s

  timelimiter:
    instances:
      paymentService:
        timeoutDuration: 2s
```

This is an illustrative configuration. Production thresholds should be chosen based on traffic patterns, latency targets, and dependency behavior.

### Circuit Breaker States

| State | Behavior |
|---|---|
| CLOSED | Requests flow normally |
| OPEN | Calls are rejected quickly |
| HALF_OPEN | Limited calls test whether dependency recovered |

## 13.6 Real Interview Answer

"I would first determine whether the service is process-level unhealthy or merely unable to complete requests. I would inspect Kubernetes readiness, CPU, memory, JVM threads, GC, and application logs. Then I would use distributed traces to identify whether requests are blocked on the database, Kafka, or another service.

To protect the rest of the system, I would verify timeouts, circuit breakers, bulkheads, and bounded retries. Once the service recovers, I would investigate the root cause and validate that the failure did not cause duplicate transactions or lost messages."

---

# 14. Quick Troubleshooting Command Reference

## 14.1 Linux and JVM

| Purpose | Command |
|---|---|
| CPU and process usage | `top` |
| Thread-level CPU usage | `top -H -p PID` |
| Memory usage | `free -h` |
| Disk usage | `df -h` |
| Inode usage | `df -i` |
| Directory size | `du -sh /path` |
| Open files | `lsof -p PID` |
| Java process list | `jcmd -l` |
| JVM thread dump | `jcmd PID Thread.print` |
| Heap dump | `jcmd PID GC.heap_dump /tmp/heap.hprof` |
| GC statistics | `jstat -gcutil PID 1000` |
| JVM command-line flags | `jcmd PID VM.flags` |

## 14.2 Kubernetes

| Purpose | Command |
|---|---|
| List pods | `kubectl get pods` |
| Describe pod | `kubectl describe pod POD` |
| Current logs | `kubectl logs POD` |
| Previous logs | `kubectl logs POD --previous` |
| Follow logs | `kubectl logs -f POD` |
| Pod resource usage | `kubectl top pods` |
| Node resource usage | `kubectl top nodes` |
| List events | `kubectl get events` |
| Deployment status | `kubectl rollout status deployment/NAME` |
| Rollback deployment | `kubectl rollout undo deployment/NAME` |
| Service details | `kubectl describe service NAME` |

## 14.3 Networking and TLS

| Purpose | Command |
|---|---|
| DNS lookup | `nslookup example.com` |
| DNS lookup | `dig example.com` |
| Connectivity | `ping HOST` |
| Port connectivity | `nc -vz HOST PORT` |
| HTTP request | `curl -v URL` |
| Active TCP connections | `ss -antp` |
| TLS certificate | `openssl s_client -connect HOST:443 -servername HOST` |
| Certificate dates | `openssl x509 -in cert.pem -noout -dates` |

## 14.4 Database

| Purpose | Command / Query |
|---|---|
| PostgreSQL readiness | `pg_isready` |
| PostgreSQL active sessions | `SELECT * FROM pg_stat_activity;` |
| PostgreSQL connection count | `SELECT count(*) FROM pg_stat_activity;` |
| PostgreSQL slow queries | Inspect query duration and execution plans |
| MySQL sessions | `SHOW PROCESSLIST;` |
| MySQL connections | `SHOW STATUS LIKE 'Threads_connected';` |
| MySQL maximum connections | `SHOW VARIABLES LIKE 'max_connections';` |

## 14.5 Kafka

| Purpose | Command |
|---|---|
| Consumer group status | `kafka-consumer-groups.sh --bootstrap-server HOST:9092 --describe --group GROUP` |
| List consumer groups | `kafka-consumer-groups.sh --bootstrap-server HOST:9092 --list` |
| Describe topic | `kafka-topics.sh --bootstrap-server HOST:9092 --describe --topic TOPIC` |

---

# 15. Production Incident Decision Matrix

| Symptom | First thing to check | Useful diagnostic tool |
|---|---|---|
| CPU 95% | High-CPU process/thread | `top`, JFR |
| Heap continuously grows | GC and retained objects | `jstat`, heap dump, MAT |
| Pods restart | Container termination reason | `kubectl describe`, logs |
| API latency increases | p95/p99 and trace spans | Grafana, Jaeger |
| DB connections exhausted | Active/idle/pending pool metrics | HikariCP, DB views |
| Kafka lag grows | Lag per partition | Kafka consumer group tools |
| Disk 100% | Filesystem and inode usage | `df`, `du`, `lsof` |
| TLS expires | Certificate chain and validity | OpenSSL, keytool |
| Deployment failure | Recent release and rollout status | Kubernetes, CI/CD |
| Traffic ×10 | Request rate and resource saturation | Prometheus, Grafana |
| Database unavailable | Connectivity and database health | `pg_isready`, cloud events |
| Service unresponsive | Threads and downstream dependencies | Thread dump, traces |

---

# 16. How to Explain Production Incidents in Interviews

Use the following structure for a technical or managerial interview.

## 16.1 STAR + RCA Format

**1. Situation**

Explain the production issue.

**2. Impact**

Explain how users or business operations were affected.

**3. Investigation**

Explain what evidence you checked:
- Logs.
- Metrics.
- Traces.
- Thread dumps.
- Database.
- Infrastructure.

**4. Root Cause**

Explain the actual technical cause.

**5. Resolution**

Explain how you restored service.

**6. Prevention**

Explain what you changed to avoid recurrence.

## 16.2 Example Interview Response

**Question: Tell me about a production performance issue you handled.**

"One of our services started experiencing increased API latency. Users noticed that the dashboard was taking longer to load.

I first checked the application dashboard and observed that p95 latency had increased. I correlated the issue with distributed traces and found that database operations were consuming most of the request time.

I then investigated database connections and slow queries. The issue was related to inefficient database access under increased traffic.

We optimized the query, improved the indexing strategy, and validated the change under load. We also added alerts for database latency and connection pool utilization.

After the fix, response times returned to normal. We documented the incident and added performance checks to prevent recurrence."

**Important:** In an actual interview, use an incident you personally worked on. Do not claim that you handled a production incident if you only studied the scenario.

---

# 17. SDE-2 Scenario-Based Interview Questions

### Q1. CPU reaches 95%, but memory is normal. What do you check?

I would inspect high-CPU processes and threads, take thread dumps, and use JFR or a profiler to identify expensive code paths. I would also check traffic volume, GC activity, and CPU throttling.

### Q2. Heap usage increases, but there is no OutOfMemoryError. Is it a problem?

Not necessarily. The JVM may use available heap and release objects through GC. I would inspect post-GC heap trends, old-generation occupancy, allocation rate, and retained objects. Continuous growth after GC is a stronger indicator of a possible leak.

### Q3. A Kubernetes pod is running but receives no traffic. Why?

It may be failing its readiness probe, have no matching Service endpoints, or have a network or service-routing problem. I would inspect readiness status, Service selectors, endpoints, and pod events.

### Q4. API latency increases, but CPU is low. What could be wrong?

Possible causes include database waits, downstream API latency, connection pool exhaustion, lock contention, network issues, or thread blocking.

### Q5. Why shouldn't we immediately increase the database connection pool?

Because the database has a finite connection capacity. Increasing the pool may create more concurrent database load and worsen contention. First identify whether connections are held too long or queries are slow.

### Q6. Kafka lag increases, but consumers are healthy. Why?

The consumer process may be alive while processing too slowly. I would check processing throughput, partition assignment, downstream database latency, message size, retries, and consumer lag trends.

### Q7. Disk is full, but `du` does not show enough files to explain it. Why?

A deleted file may still be held open by a running process. I would check `lsof +L1`. Inode exhaustion is another possibility, so I would also inspect `df -i`.

### Q8. What happens if a TLS certificate expires?

Clients may reject the connection because certificate validity checks fail. HTTPS communication can stop working even when the application process remains healthy.

### Q9. A new deployment causes 500 errors. What do you do first?

I would check deployment timing and error metrics, confirm whether the new version is responsible, and roll back if safe. Then I would investigate the code, configuration, database migration, and dependency changes.

### Q10. Traffic increases 10 times. Should we always scale horizontally?

No. First identify the bottleneck. Scaling application instances can overload the database or another downstream dependency. I would consider caching, rate limiting, asynchronous processing, and downstream capacity.

### Q11. Database is down. Should the application retry?

Only with bounded retries, suitable backoff, and timeouts. Unlimited retries can exhaust threads and connections. Some operations also require idempotency to avoid duplicate effects.

### Q12. One microservice is unresponsive. How do you prevent cascading failures?

Use timeouts, circuit breakers, bulkheads, bounded retries, rate limiting, and graceful degradation. Isolate resource pools so one failing dependency does not affect the entire application.

### Q13. What is the difference between mitigation and permanent resolution?

Mitigation restores service or reduces impact. Permanent resolution addresses the root cause and prevents recurrence.

### Q14. How do you know whether an incident is resolved?

Validate that user-facing workflows work, error rates and latency return to acceptable levels, queues recover, data is consistent, and no new failures are occurring.

### Q15. What is the most important thing during a production incident?

Restore service safely while maintaining clear communication and preserving enough evidence to identify the root cause afterward.

---

# 18. Practical Production Engineering Lab

Build a small Spring Boot application with PostgreSQL and Kafka, then intentionally simulate failures.

## Lab Architecture

```text
                 React Client
                      |
                      v
                 API Gateway
                      |
                      v
              Spring Boot Service
                 /     |      \
                /      |       \
               v       v        v
          PostgreSQL  Kafka    Redis
               |       |
               v       v
           Database  Consumer
                      |
                      v
                Business Events

              Observability
                     |
          +----------+----------+
          |          |          |
          v          v          v
         Logs      Metrics    Traces
          |          |          |
          v          v          v
         Loki    Prometheus   Jaeger
                     |
                     v
                  Grafana
```

## Lab 1: CPU Spike

- Create a controlled CPU-intensive operation.
- Monitor CPU.
- Capture thread dumps.
- Identify the high-CPU thread.
- Fix the inefficient operation.

## Lab 2: Memory Leak Simulation

- Create a controlled collection that retains objects.
- Observe heap growth.
- Capture a heap dump.
- Analyze retained objects.
- Fix the retention issue.

## Lab 3: Pod Restart

- Configure a low memory limit in a test environment.
- Observe OOMKilled behavior.
- Inspect previous logs and pod events.
- Correct resource configuration.

## Lab 4: API Latency

- Add an artificial delay to a downstream call.
- Observe p95 and p99 latency.
- Inspect distributed traces.
- Add timeout and circuit breaker behavior.

## Lab 5: Database Connection Exhaustion

- Use a test connection pool with a deliberately low maximum size.
- Simulate concurrent requests.
- Observe pending connections.
- Identify long-running operations.
- Fix transaction boundaries.

## Lab 6: Kafka Lag

- Produce messages faster than consumers can process them.
- Observe lag.
- Measure processing throughput.
- Increase consumer parallelism within partition constraints.
- Optimize message processing.

## Lab 7: Disk Exhaustion

- Generate large test logs in an isolated environment.
- Monitor filesystem usage.
- Configure log rotation.
- Validate alerts.

## Lab 8: Deployment Failure

- Deploy a deliberately broken version to a test environment.
- Observe health checks and error rates.
- Roll back.
- Add deployment validation.

---

# 19. Final SDE-2 Production Readiness Checklist

You should be able to troubleshoot each scenario without blindly restarting services.

**JVM and application**
- [ ] Identify high-CPU threads.
- [ ] Capture and analyze thread dumps.
- [ ] Capture and analyze heap dumps.
- [ ] Understand GC behavior.
- [ ] Identify thread pool exhaustion.
- [ ] Understand JVM versus container memory.

**Kubernetes**
- [ ] Diagnose CrashLoopBackOff.
- [ ] Diagnose OOMKilled.
- [ ] Troubleshoot failed readiness and liveness probes.
- [ ] Inspect pod events and previous logs.
- [ ] Understand requests, limits, and CPU throttling.
- [ ] Perform safe rollout rollback.

**Database**
- [ ] Diagnose connection pool exhaustion.
- [ ] Identify long-running queries.
- [ ] Analyze execution plans.
- [ ] Understand transaction boundaries.
- [ ] Diagnose database connectivity and failover.

**Kafka**
- [ ] Understand consumer lag.
- [ ] Diagnose partition imbalance.
- [ ] Understand consumer rebalancing.
- [ ] Optimize message processing.
- [ ] Implement retry and DLQ strategies.
- [ ] Preserve idempotency and ordering requirements.

**Networking and security**
- [ ] Diagnose DNS and connectivity failures.
- [ ] Troubleshoot TLS certificates.
- [ ] Understand certificate chains and truststores.
- [ ] Diagnose network and security group issues.

**Reliability and architecture**
- [ ] Explain timeouts, retries, and circuit breakers.
- [ ] Understand bulkheads and graceful degradation.
- [ ] Explain rate limiting and backpressure.
- [ ] Design horizontal scaling.
- [ ] Understand backup, DR, RTO, and RPO.
- [ ] Conduct RCA and blameless postmortems.

**Observability**
- [ ] Read production dashboards.
- [ ] Analyze p95 and p99 latency.
- [ ] Correlate logs using trace IDs.
- [ ] Investigate distributed traces.
- [ ] Design actionable alerts.
- [ ] Define service-level objectives.

---

# 20. The SDE-2 Mindset

When an interviewer gives you a production scenario, do not immediately jump to a solution such as increasing memory, restarting pods, or scaling instances.

Think in this sequence:

1. **Impact:** What is broken and who is affected?
2. **Evidence:** Which metrics, logs, traces, and system commands will confirm the problem?
3. **Isolation:** Is the issue in the application, JVM, database, Kafka, network, or infrastructure?
4. **Mitigation:** What is the safest way to restore service?
5. **Root cause:** What actually caused the failure?
6. **Prevention:** What code, architecture, monitoring, or operational improvement prevents recurrence?

**The most important interview principle:**

A strong production engineer does not simply restart a failing service. They identify the failure domain, protect the rest of the system, restore service safely, validate recovery, and prevent the same incident from happening again.
