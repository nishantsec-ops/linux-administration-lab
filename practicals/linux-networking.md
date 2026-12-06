
# Linux Networking | RHEL 10

## Objective

To understand basic Linux networking concepts and inspect network configuration and connectivity in RHEL 10.

## Concepts Covered

- IP Address
- MAC Address
- Network Interfaces
- Default Gateway
- DNS Resolution
- Network Connectivity
- Routing Table

## Commands and Explanations

### 1. Display IP Configuration

```bash
ip addr
```

Displays network interfaces and their assigned IP addresses.

### 2. Display Network Interfaces

```bash
ip link
```

Displays network interfaces, their MAC addresses and interface status.

### 3. Display Routing Table

```bash
ip route
```

Displays routing information, including the default gateway when configured.

### 4. Check Network Connectivity

```bash
ping -c 4 8.8.8.8
```

Sends four ICMP echo requests to check IP connectivity with a public IP address.

### 5. Check DNS Resolution

```bash
nslookup google.com
```

Queries DNS to resolve the domain name into its corresponding IP address.

### 6. Display Hostname and System Information

```bash
hostnamectl
```

Displays the system hostname and other operating system information.

## Verification

The command outputs can be reviewed to inspect:

- Assigned IP addresses
- Network interface status and MAC addresses
- Routing information and default gateway
- IP connectivity
- DNS resolution

## Key Learning

Linux networking commands help administrators inspect network configuration, understand routing information and troubleshoot basic connectivity and DNS-related issues.
