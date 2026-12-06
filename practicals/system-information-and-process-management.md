
# System Information and Process Management | RHEL 10

## Objective

To understand how to inspect Linux system information, monitor running processes, and check memory and disk utilization in RHEL 10.

## Concepts Covered

- Hostname and system information
- Linux kernel version
- System uptime and load average
- Logged-in users
- Process monitoring
- Memory utilization
- Disk space utilization

## Commands and Explanations

### 1. Display System Information

```bash
hostnamectl
```

Displays hostname, operating system, kernel and hardware-related information.

### 2. Check Kernel Version

```bash
uname -r
```

Displays the currently running Linux kernel version.

### 3. Check System Uptime

```bash
uptime
```

Displays how long the system has been running, logged-in users and system load averages.

### 4. Check Logged-in Users

```bash
who
```

Displays information about users currently logged into the system.

### 5. List Running Processes

```bash
ps aux
```

Displays running processes along with their users and resource-related information.

### 6. Monitor Processes in Real Time

```bash
top
```

Provides a continuously updated view of running processes and system resource utilization.

Press `q` to exit the `top` interface.

### 7. Check Memory Usage

```bash
free -h
```

Displays RAM and swap memory usage in a human-readable format.

### 8. Check Disk Space Usage

```bash
df -h
```

Displays filesystem disk space usage in a human-readable format.

## Verification

The command outputs can be reviewed to inspect:

- Operating system and kernel details
- System uptime and logged-in users
- Running processes
- RAM and swap utilization
- Filesystem disk usage

## Key Learning

System information and process monitoring commands help administrators inspect system health, identify resource usage and understand running processes.
