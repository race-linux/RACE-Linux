# RACE Linux Hardware Compatibility

## 1. Purpose

This document describes the hardware compatibility goals for RACE Linux.

The objective is to provide a reliable experience across supported laptops, desktops, and virtual machines.

## 2. Processor Support

Target architecture:

- 64-bit x86 (AMD64)
- Intel and AMD processors

Processor compatibility must be verified during testing.

## 3. Memory Requirements

Preliminary targets:

- Minimum RAM: 4 GB
- Recommended RAM: 8 GB or more

These requirements must be validated using actual system testing.

## 4. Storage Support

Expected storage support:

- SATA HDD
- SATA SSD
- NVMe SSD
- USB storage devices

Supported partitioning and filesystem options will be verified during installation testing.

## 5. Graphics and Display

Testing should cover:

- Intel integrated graphics
- AMD integrated and dedicated graphics
- NVIDIA graphics
- Different screen resolutions
- External monitor connections
- Display brightness controls

Proprietary graphics drivers may require separate installation or configuration.

## 6. Network Devices

Test compatibility with:

- Wi-Fi adapters
- Ethernet adapters
- Bluetooth devices
- USB network adapters

Verify connectivity, driver availability, and stability.

## 7. Audio and Input Devices

Test:

- Built-in speakers
- Headphones
- Microphones
- USB audio devices
- Keyboard
- Mouse
- Laptop touchpad

## 8. Peripheral Compatibility

Test common peripherals:

- USB flash drives
- External hard drives
- Printers
- Webcams
- Projectors
- External monitors

## 9. Virtual Machine Compatibility

Test RACE Linux in supported virtual machine environments.

Check:

- Boot functionality
- Display configuration
- Network connectivity
- Shared folders
- Clipboard integration
- Guest tools compatibility

## 10. Hardware Testing Records

For each tested device, record:

- Device manufacturer and model
- Processor
- RAM
- Graphics hardware
- Storage type
- Network adapter
- Test environment
- Working components
- Known issues

## 11. Compatibility Status

Current status: Not yet verified.

Hardware compatibility will be updated as physical-device and virtual-machine testing progresses.
