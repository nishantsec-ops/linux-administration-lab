
# Troubleshooting Case: DHCP Failure | RHEL 10

## Problem
The Linux system was unable to obtain an IP address through DHCP.

## Possible Causes
- DHCP server unavailable.
- Network interface inactive.
- Incorrect network configuration.
- DHCP client configuration issue.

## Diagnostic Commands

```bash
ip addr
ip link
ip route
nmcli device status
nmcli connection show
```

## Troubleshooting Approach

1. Check whether the network interface is active.
2. Verify whether an IP address has been assigned.
3. Inspect the network connection status.
4. Check the routing information.
5. Review the NetworkManager connection configuration.

## Verification

Use the following commands to check the network status:

```bash
ip addr
nmcli device status
ip route
```

## Conclusion

This case documents a systematic approach to identifying and investigating DHCP-related network connectivity issues.
