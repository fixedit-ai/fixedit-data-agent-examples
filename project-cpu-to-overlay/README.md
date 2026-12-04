# CPU Usage on Overlay

This project demonstrates how to monitor CPU usage on an AXIS device using the [FixedIT Data Agent](https://fixedit.ai/products-data-agent).

Telegraf collects the device's total CPU usage and makes the value available in the FixedIT Data Agent logs. The CPU usage is also displayed as a dynamic overlay on the camera's video stream, using VAPIX to update the overlay text.

The solution provides a simple way to monitor CPU usage directly on the camera without requiring custom ACAP development.

## How It Works

## Why Choose This Approach?

## Table Of Contents

## Compatibility

### AXIS OS Compatibility

- **Minimum AXIS OS version**: AXIS OS 11.11. (No previous versions of AXIS OS 11 have been tested, but OS version 10 has been confirmed not to work.)
- **Required hardware**: A camera with an ARTPEC System on Chip (SoC) and at least ARTPEC-8. Cameras with Ambarella SoCs do not support overlay widgets.
- **Required tools**: Uses `curl` to send requests to the VAPIX Dynamic Overlay API with Digest Authentication. Uses standard Unix utilities and POSIX shell (`sh`) to execute the helper script.

### FixedIT Data Agent Compatibility

- **Minimum Data Agent version**: 1.5.0.
- **Required features**: Uses the `inputs.cpu`, `outputs.file` and `outputs.exec` plugins, the `serializers.template` serializer, the `HELPER_FILES_DIR`, `VAPIX_USERNAME` and `VAPIX_PASSWORD` environment variables, and support for uploading and executing helper shell scripts.

## Quick Setup

## Files

## Configuration Details
