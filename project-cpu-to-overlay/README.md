# CPU Usage on Overlay

## How It Works

## Why Choose This Approach?

With the FixedIT Data Agent, you can create your own edge-based workflows and automations that run directly in the Axis devices. You can do this without knowing anything about the Axis [ACAP SDK](https://www.axis.com/for-developers/acap), C and C++ programming. This makes the edge available to a much wider audience of developers, system integrators and IT professionals.

This project shows how to get a value from the device into the video itself. Telegraf reads the CPU usage, and the `exec` output passes it to a small shell script that updates an overlay through the camera's VAPIX API. The same pattern works for any value you can collect with Telegraf, such as memory usage.

## Table Of Contents

## Compatibility

### AXIS OS Compatibility

- **Minimum AXIS OS version**: AXIS OS 12.0
- **Required hardware**: A camera with an ARTPEC System on Chip (SoC) and at least ARTPEC-8. Cameras with Ambarella SoCs do not support overlay widgets.
- **Required tools**: Uses `curl` to send requests to the VAPIX Dynamic Overlay API with Digest Authentication. Uses standard Unix utilities and POSIX shell (`sh`) to execute the helper script.

### FixedIT Data Agent Compatibility

- **Minimum Data Agent version**: 1.5.0.
- **Required features**: Uses the `inputs.cpu`, `outputs.file` and `outputs.exec` plugins, the `serializers.template` serializer, the `HELPER_FILES_DIR`, `VAPIX_USERNAME` and `VAPIX_PASSWORD` environment variables, and support for uploading and executing helper shell scripts.

## Quick Setup

## Files

## Configuration Details
