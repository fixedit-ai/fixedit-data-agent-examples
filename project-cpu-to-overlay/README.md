# CPU Usage on Overlay

This project demonstrates how to monitor CPU usage on an AXIS device using the [FixedIT Data Agent](https://fixedit.ai/products-data-agent).

Telegraf collects the device's total CPU usage, prints it in the FixedIT Data Agent logs, and shows it as a dynamic overlay on the camera's video stream.

## How It Works

## Why Choose This Approach?

With the FixedIT Data Agent, you can create your own edge-based workflows and automations that run directly in the Axis devices. You can do this without knowing anything about the Axis [ACAP SDK](https://www.axis.com/for-developers/acap), C and C++ programming. This makes the edge available to a much wider audience of developers, system integrators and IT professionals.

The project is also a template for getting any value into the video. The `exec` output passes each value to a small shell script, which updates the overlay through the camera's VAPIX API. The same pattern works for anything you can collect with Telegraf, such as memory usage.

## Table Of Contents

## Compatibility

## Quick Setup

1. Disable the bundled configuration files under Configuration->Files.
2. Upload and enable `config_agent.conf`, `config_input_cpu.conf`, `config_output_logs.conf` and `config_output_overlay.conf` under Configuration->Files by pressing the "Upload Config" button and then "Enable" next to the uploaded file.
3. Upload `set_overlay_text.sh` by pressing the "Upload helper file" button and mark it as "Make Executable".
4. Unselect the "Clear all values" slider under the "VAPIX credentials" section and input the username and password of a VAPIX account that has at least operator access.
5. Verify that you see blue lines in the "Logs" tab with the current CPU usage.
6. Go to the camera's Video->Overlays tab and add a new "Linegraph" overlay widget, configure it to use `#D1` as data source.

![Linegraph overlay widget](.images/cpu-overlay.png)

## Adding Memory Logging

The project can also show the camera's memory usage, next to the CPU usage. Do the Quick Setup first, then:

1. Upload and enable `config_input_mem.conf` under Configuration->Files, in the same way as the other `.conf` files.
2. Verify that you see `mem_sample` lines in the "Logs" tab, next to the `cpu_sample` lines.
3. Go to the camera's Video->Overlays tab and add another "Linegraph" overlay widget, configure it to use `#D2` as data source.

No other files need to change. The memory input tags its values with overlay text ID 2, and the existing outputs handle every measurement whose name ends in `_sample`.

## Files

## Configuration Details
