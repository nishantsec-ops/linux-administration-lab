
# Troubleshooting Case: DHCP Failure | RHEL 10

## Problem

The Linux system was unable to obtain an IP address through DHCP.

## Possible Causes

- DHCP server unavailable or unreachable.
- Network interface inactive.
- Incorrect network connection configuration.
- DHCP configuration issue.
- NetworkManager connection problem.

## Diagnostic Commands

### 1. Check IP Address Configuration

```bash
ip addr
```

Used to inspect network interfaces and check whether an IP address has been assigned.

### 2. Check Network Interface Status

```bash
ip link
```

Used to inspect network interface states.

### 3. Check Routing Information

```bash
ip route
```

Used to inspect routing entries and check whether a default route is configured.

### 4. Check NetworkManager Device Status

```bash
nmcli device status
```

Displays network devices and their connection states.

### 5. List Network Connections

```bash
nmcli connection show
```

Displays configured NetworkManager connection profiles.

### 6. Inspect a Specific Connection

```bash
nmcli connection show "CONNECTION_NAME"
```

Displays the configuration details of a selected connection profile.

Replace `CONNECTION_NAME` with the actual connection profile name.

## Troubleshooting Approach

1. Inspect the network interface status.
2. Check whether the system has received an IP address.
3. Review NetworkManager device status.
4. Inspect the routing table and default gateway.
5. Review the active network connection configuration.
6. Identify whether the issue is related to the interface, connection profile or DHCP service.

## Verification

Use the following commands to recheck network configuration:

```bash
ip addr
nmcli device status
ip route
```

Compare the outputs to determine whether the expected network configuration is present.

## Conclusion

This case documents a systematic approach to diagnosing and investigating DHCP-related network connectivity issues in RHEL 10.
