# RACE Linux Network Configuration

## 1. Purpose

This document describes network configuration and connectivity management in RACE Linux.

The objective is to help users connect to networks and troubleshoot common network problems.

## 2. Network Support

RACE Linux aims to support:

- Wi-Fi connections.
- Ethernet connections.
- Bluetooth networking where supported.
- USB network adapters.
- VPN connections using compatible software.

## 3. Wi-Fi Configuration

Users should be able to connect to wireless networks through the desktop network manager.

Basic steps:

1. Open network settings.
2. Enable Wi-Fi.
3. Select the required wireless network.
4. Enter the network password.
5. Confirm that the connection is active.

## 4. Ethernet Configuration

Basic steps:

1. Connect the Ethernet cable.
2. Open network settings.
3. Check the detected network connection.
4. Verify that an IP address is assigned.
5. Test internet connectivity.

## 5. Network Diagnostic Commands

The following commands can help inspect network connectivity:

```bash
ip addr
ip route
ping -c 4 8.8.8.8
ping -c 4 google.com
nmcli device status
```

These commands require the relevant networking utilities to be installed.

## 6. DNS Configuration

DNS converts domain names into IP addresses.

To inspect DNS configuration, use:

```bash
resolvectl status
```

DNS settings should be changed only when necessary and with appropriate network information.

## 7. Network Security

RACE Linux should follow these practices:

- Prefer secure wireless connections.
- Avoid sharing Wi-Fi passwords publicly.
- Use trusted VPN services when required.
- Keep networking software updated.
- Avoid exposing unnecessary network services.
- Use firewall rules appropriate to the system.

## 8. Network Troubleshooting

### Wi-Fi not detected
- Check whether the adapter is enabled.
- Verify driver availability.
- Inspect the network device status.

### Internet not working
- Check the physical connection.
- Verify IP configuration.
- Test connectivity to an IP address.
- Check DNS resolution.

### Ethernet not connecting
- Check the cable and network port.
- Inspect the network interface.
- Review network configuration.

## 9. Network Testing

Testing should cover:

- Wi-Fi connectivity.
- Ethernet connectivity.
- DNS resolution.
- Network stability.
- VPN compatibility.
- Network adapter compatibility.

## 10. Status

Status: Initial network configuration guide.

Actual network functionality must be verified during RACE Linux hardware and ISO testing.
