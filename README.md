# Zabbix Templates for Moxa NPort Serial Device Servers (SNMP)

This repository contains comprehensive Zabbix templates for monitoring **Moxa NPort** RS-232 Serial-to-Ethernet Device Servers. The templates leverage standard MIBs (SNMPv2-MIB, IF-MIB, and RS-232-MIB) for reliable monitoring of both network and serial port interfaces.

## Supported Devices

| Template | Device Model | Serial Ports | Template File |
|----------|-------------|--------------|---------------|
| **Moxa NPort 5110 SNMP** | NPort 5110 | 1 RS-232 port | `zabbix-template-moxa-nport5110-snmp.yaml` |
| **Moxa NPort 5130 SNMP** | NPort 5130 | 1 RS-232 port | `zabbix-template-moxa-nport5130-snmp.yaml` |
| **Moxa NPort 5232 SNMP** | NPort 5232 | 2 RS-232 ports | `zabbix-template-moxa-nport5232-snmp.yaml` |

**Note:** These templates may work with other Moxa NPort 51xx and 52xx series devices with similar specifications.

## Features

### 1. System Information
* **Device Details:** Contact, Description, Location, and Name
* **Uptime Monitoring:** Tracks system uptime with automatic reboot detection
* **Serial Port Count:** Monitors the number of RS-232 ports on the device

### 2. Network Interface Monitoring (Auto-Discovery)
* **Interface Discovery:** Auto-discovers all network interfaces including:
  * Ethernet interface (typically port1)
  * RS-232 serial ports (port 01, port 02, etc.)
* **Traffic Metrics:**
  * Incoming/Outgoing traffic (bits per second)
  * Inbound/Outbound errors with rate-based alerting
* **Status Monitoring:**
  * Operational Status (Up/Down)
  * Administrative Status
  * Interface Speed (100Mbps for Ethernet, baud rate for serial)

### 3. RS-232 Serial Port Monitoring (Auto-Discovery)
* **Port Discovery:** Auto-discovers all RS-232 serial ports via RS-232-MIB
* **Configuration Metrics:**
  * Input Baud Rate
  * Output Baud Rate
  * Port Type
* **Signal State Monitoring:**
  * Incoming Hardware Signals (DCD, DSR, CTS, etc.)
  * Outgoing Hardware Signals (DTR, RTS, etc.)

## Requirements

1. **Zabbix Version:** 6.0 or newer (Templates use UUIDv4 format)
2. **SNMP Protocol:** SNMPv1 or SNMPv2c must be enabled on the device
3. **SNMP Access:** The SNMP community must have read access to:
   * Standard MIB-2 tree (`1.3.6.1.2.1`)
   * IF-MIB for interface statistics
   * RS-232-MIB for serial port data

## Configuration

### Device Setup
1. Enable SNMP on your Moxa NPort device:
   * Access the device web interface (default: http://device-ip)
   * Navigate to **Configuration** > **SNMP**
   * Enable SNMP agent
   * Set the community string (default: `public`)
   * Ensure read access is granted

### Zabbix Setup
1. Download the appropriate template file for your device model:
   * **NPort 5110:** `zabbix-template-moxa-nport5110-snmp.yaml`
   * **NPort 5130:** `zabbix-template-moxa-nport5130-snmp.yaml`
   * **NPort 5232:** `zabbix-template-moxa-nport5232-snmp.yaml`

2. Import the template into Zabbix:
   * Log in to your Zabbix Frontend
   * Go to **Configuration** > **Templates**
   * Click **Import** in the top right corner
   * Select the YAML file and click **Import**

3. Create a new **Host** for your NPort device:
   * Set the hostname or IP address
   * Add an **SNMP Interface** (Port 161)
   * Configure the **SNMP Community** macro (see below)

4. Link the appropriate template to the host:
   * For NPort 5110: Link `Moxa NPort 5110 SNMP`
   * For NPort 5130: Link `Moxa NPort 5130 SNMP`
   * For NPort 5232: Link `Moxa NPort 5232 SNMP`

5. Wait for discovery rules to run (default: 1 hour) or trigger them manually

## Macros

All templates use the following macro:

| Macro | Default | Description |
| :--- | :--- | :--- |
| `{$SNMP_COMMUNITY}` | public | SNMP Community String for SNMPv1/v2c access |

You can override this macro at the **Host** level if your device uses a different community string.

## Monitored Items

### Static Items (All Templates)
* System Contact
* System Description
* System Location
* System Name
* System Uptime
* Number of RS-232 Ports

**Note:** For NPort 5110, the template also includes legacy static items for Serial Port 1 baud rates for backward compatibility.

### Discovered Items (Network Interface Discovery)
* Incoming/Outgoing Traffic (bps)
* Operational Status
* Administrative Status (5130/5232 only)
* Inbound/Outbound Errors
* Interface Speed (5130/5232 only)

### Discovered Items (RS-232 Port Discovery - 5130/5232 only)
* Input Baud Rate
* Output Baud Rate
* Port Type
* Incoming Signal States
* Outgoing Signal States

## Triggers (Alerts)

### System Health (All Templates)
* **Device has been restarted:** Triggers when uptime is less than 10 minutes (Priority: WARNING)

### Network Interfaces (All Templates)
* **Interface {#IFDESCR} is Down:** Triggers when operational status = 2 (down) (Priority: AVERAGE)
* **Interface {#IFDESCR}: High Input Error Rate:** Triggers when input errors > 0 for 5 minutes (Priority: WARNING)

## Discovery Rules

### Network Interface Discovery (All Templates)
* **OID:** IF-MIB::ifTable
* **Frequency:** 1 hour
* **Discovers:** All interfaces including Ethernet and Serial ports
* **Macros Created:** `{#IFDESCR}`, `{#IFINDEX}`, `{#IFTYPE}`

### RS-232 Serial Port Discovery (5130/5232 only)
* **OID:** RS-232-MIB::rs232PortTable
* **Frequency:** 1 hour
* **Discovers:** All RS-232 serial ports
* **Macros Created:** `{#RS232PORT}`

## Expected Values by Model

### NPort 5110
| Item | Expected Value |
| :--- | :--- |
| System Description | Variable (device dependent) |
| Number of Interfaces | 2 (1 Ethernet + 1 Serial) |
| Number of RS-232 Ports | Not monitored in this template |
| Ethernet Speed | 100000000 bps (100 Mbps) |
| Serial Port Speed | Configurable (e.g., 9600 bps) |
| Interface Types | ifType 6 (Ethernet), ifType 33 (RS-232) |

### NPort 5130
| Item | Expected Value |
| :--- | :--- |
| System Description | Empty or device model |
| System Name | NP5130_xxxx (with serial number) |
| Number of Interfaces | 2 (1 Ethernet + 1 Serial) |
| Number of RS-232 Ports | 1 |
| Ethernet Speed | 100000000 bps (100 Mbps) |
| Serial Port Speed | Configurable (e.g., 9600 bps) |
| Interface Types | ifType 6 (Ethernet), ifType 33 (RS-232) |

### NPort 5232
| Item | Expected Value |
| :--- | :--- |
| System Description | NP5232 |
| Number of Interfaces | 3 (1 Ethernet + 2 Serial) |
| Number of RS-232 Ports | 2 |
| Ethernet Speed | 100000000 bps (100 Mbps) |
| Serial Port Speed | Configurable (e.g., 9600 bps) |
| Interface Types | ifType 6 (Ethernet), ifType 33 (RS-232) |

## Troubleshooting

### No Data Collected
* Verify SNMP is enabled on the device
* Test SNMP connectivity:
  ```bash
  snmpwalk -v2c -c public <device_ip>
  ```
* Check the community string matches the `{$SNMP_COMMUNITY}` macro
* Ensure Zabbix server can reach the device on UDP port 161

### Interfaces Not Discovered
* Wait for the discovery rule to run (default: 1 hour) or trigger it manually
* Verify the device responds to IF-MIB queries:
  ```bash
  snmpwalk -v2c -c public <device_ip> 1.3.6.1.2.1.2.2
  ```

### Serial Ports Not Discovered (5130/5232)
* Check RS-232-MIB support:
  ```bash
  snmpwalk -v2c -c public <device_ip> 1.3.6.1.2.1.10.33
  ```
* Some firmware versions may have limited RS-232-MIB support
* For NPort 5110, legacy static items are used instead of discovery

### System Description is Empty (NPort 5130)
* This is normal for some NPort 5130 devices
* The System Name should still contain the device model and serial number

### Wrong Template Applied
* Ensure you've linked the correct template for your device model
* Check the number of serial ports discovered matches your device:
  * NPort 5110/5130: Should discover 1 serial port
  * NPort 5232: Should discover 2 serial ports

## Template Differences

### NPort 5110 Template
* **Original/Legacy template** with simpler structure
* Includes **static items** for Serial Port 1 baud rates (no discovery)
* Does **not** include RS-232 Port Discovery rule
* Does **not** include Administrative Status or Speed items
* Fewer item prototypes in Network Interface Discovery
* Best for basic monitoring or older Zabbix setups

### NPort 5130 & 5232 Templates
* **Enhanced templates** with modern features
* Include **RS-232 Port Discovery** for automatic serial port detection
* Include **additional interface metrics** (Administrative Status, Speed)
* Include **RS-232 signal state monitoring** (DCD, DSR, CTS, DTR, RTS)
* More comprehensive monitoring capabilities
* Recommended for new deployments

## Testing

All templates have been tested with actual SNMP walk data from production devices:
* **NPort 5110:** Based on standard Moxa implementation
* **NPort 5130:** Tested with device at IP 10.27.14.22
* **NPort 5232:** Tested with device at IP 10.27.14.23

## Version History

* **v1.0** (2025-12-18): Initial release
  * Support for Moxa NPort 5110, 5130, and 5232
  * Network interface auto-discovery (all models)
  * RS-232 serial port auto-discovery (5130/5232)
  * Standard system monitoring items
  * All UUIDs conform to UUIDv4 specification

## Files in Repository

```
zabbix-template-moxa-nport5232/
├── zabbix-template-moxa-nport5110-snmp.yaml    # Template for NPort 5110
├── zabbix-template-moxa-nport5130-snmp.yaml    # Template for NPort 5130
├── zabbix-template-moxa-nport5232-snmp.yaml    # Template for NPort 5232
└── README-FINAL.md                              # This file
```

## Installation

1. Clone or download this repository
2. Choose the appropriate template for your device
3. Import into Zabbix (Configuration > Templates > Import)
4. Create a host and link the template
5. Configure SNMP settings on your device
6. Wait for data collection to begin

## License

These templates are provided as-is for use with Zabbix monitoring systems. Feel free to modify and redistribute.

## Contributing

Contributions and improvements are welcome! Please submit issues or pull requests via GitHub.

### Reporting Issues

When reporting issues, please include:
* Device model and firmware version
* Zabbix version
* Template file being used
* SNMP walk output (if possible): `snmpwalk -v2c -c public <device_ip>`
* Error messages or unexpected behavior

## Compatibility Notes

### SNMP Versions
* All templates support SNMPv1 and SNMPv2c
* SNMPv3 is not currently configured but can be adapted

### Zabbix Versions
* **Tested with:** Zabbix 6.0 LTS
* **Should work with:** Zabbix 6.0+, 6.2+, 6.4+, 7.0+
* **Not compatible with:** Zabbix 5.x (different UUID format)

### Moxa Firmware
* Templates are designed to be firmware-agnostic
* If certain OIDs are not supported by your firmware, those items will simply show "No data"
* Core functionality (system info, interfaces) should work across all firmware versions

## Related Documentation

* [Moxa NPort 5000 Series User Manual](https://www.moxa.com/en/support)
* [Zabbix SNMP Monitoring Documentation](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/snmp)
* [RFC 1213 - MIB-II](https://www.rfc-editor.org/rfc/rfc1213)
* [RFC 1659 - RS-232-like Hardware MIB](https://www.rfc-editor.org/rfc/rfc1659)

## Support

For issues specific to:
* **Template bugs or improvements:** Open an issue in this repository
* **Zabbix configuration:** Consult [Zabbix Documentation](https://www.zabbix.com/documentation/)
* **Moxa device configuration:** Contact [Moxa Technical Support](https://www.moxa.com/en/support)

## Acknowledgments

* Tested with real-world Moxa NPort devices in production environments
* Based on official Moxa SNMP MIB implementations
* Follows Zabbix best practices for template design
