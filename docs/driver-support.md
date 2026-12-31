# RACE Linux Driver Support

## 1. Purpose

This document describes the hardware driver support goals for RACE Linux.

The objective is to provide reliable hardware functionality across supported laptops and desktop computers.

## 2. Driver Support Strategy

RACE Linux will primarily use drivers available through the selected Ubuntu base system and its supported repositories.

Additional drivers may be considered when required for hardware compatibility.

## 3. Graphics Drivers

The project should evaluate support for:

- Intel integrated graphics.
- AMD graphics.
- NVIDIA graphics.

Graphics driver testing should cover:

- Display resolution.
- Screen brightness.
- External monitor connections.
- Graphics performance.
- Suspend and resume functionality.

Proprietary drivers may require separate installation or configuration.

## 4. Network Drivers

The project should test:

- Wi-Fi adapters.
- Ethernet adapters.
- Bluetooth adapters.
- USB network adapters.

Driver availability and connectivity must be verified on supported hardware.

## 5. Audio Drivers

Test compatibility with:

- Built-in speakers.
- Headphones.
- Microphones.
- USB audio devices.
- HDMI audio output.

## 6. Peripheral Drivers

Evaluate support for:

- Printers.
- Webcams.
- USB storage devices.
- Keyboards and mice.
- External displays.
- Other commonly used peripherals.

## 7. Driver Installation

Drivers should be installed using trusted and compatible sources.

Preferred methods include:

- Ubuntu-supported APT repositories.
- Official hardware vendor repositories.
- Ubuntu's Additional Drivers utility, where available.
- Official vendor installation instructions.

Avoid untrusted driver packages and unknown installation scripts.

## 8. Driver Testing

For each tested driver, record:

- Hardware manufacturer.
- Device model.
- Driver name.
- Driver version.
- Installation method.
- Working functionality.
- Known limitations.

## 9. Security and Maintenance

- Keep drivers updated through trusted sources.
- Review driver compatibility before major system upgrades.
- Avoid unnecessary proprietary drivers.
- Check Secure Boot compatibility where applicable.

## 10. Support Status

Status: Planned.

Driver support must be verified through actual hardware testing before being advertised as officially supported.
