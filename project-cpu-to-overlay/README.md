# CPU Usage on Overlay

This project demonstrates how to monitor CPU usage on an AXIS device using the [FixedIT Data Agent](https://fixedit.ai/products-data-agent).

Telegraf collects the device's total CPU usage and makes the value available in the FixedIT Data Agent logs. The CPU usage is also displayed as a dynamic overlay on the camera's video stream, using VAPIX to update the overlay text.

The solution provides a simple way to monitor CPU usage directly on the camera without requiring custom ACAP development.

## How It Works

## Why Choose This Approach?

With the FixedIT Data Agent, you can create your own edge-based workflows and automations that run directly in the Axis devices. You can do this without knowing anything about the Axis [ACAP SDK](https://www.axis.com/for-developers/acap), C and C++ programming. This makes the edge available to a much wider audience of developers, system integrators and IT professionals.

This project shows how to get a value from the device into the video itself. Telegraf reads the CPU usage, and the `exec` output passes it to a small shell script that updates an overlay through the camera's VAPIX API. The same pattern works for any value you can collect with Telegraf, such as memory usage.

## Table Of Contents

## Compatibility

## Quick Setup

1. Disable the bundled configuration files under Configuration->Files.
2. Upload and enable all `.conf` files under Configuration->Files by pressing the "Upload Config" button and then "Enable" next to the uploaded file.
3. Upload `set_overlay_text.sh` by pressing the "Upload helper file" button and mark it as "Make Executable".
4. Unselect the "Clear all values" slider under the "VAPIX credentials" section and input the username and password of a VAPIX account that has at least operator access.
5. Verify that you see blue lines in the "Logs" tab with the current CPU usage.
6. Go to the camera's Video->Overlays tab and add a new "Linegraph" overlay widget, configure it to use `#D1` as data source.

![Linegraph overlay widget](.images/cpu-overlay.png)

### Troubleshooting

The first place to look is the "Logs" tab in the FixedIT Data Agent. "Pipeline Data" shows the CPU values that Telegraf collects, and "Diagnostics" shows errors from Telegraf and from `set_overlay_text.sh`.

Enable the `Debug` option in the FixedIT Data Agent for detailed logs. The helper script then also writes to `set_overlay_text.debug` in the `Helper files` section (refresh the page to see it).

**Note**: Don't leave debug enabled long-term as it creates large log files.

#### No CPU values in the Logs tab

The CPU plugin needs two samples to calculate the usage, so the first value appears after two collection intervals. If nothing appears after that, check that all `.conf` files are enabled and that the bundled configuration files are disabled.

#### The overlay is not updating

If the CPU values show up in "Pipeline Data" but not in the video, the problem is between Telegraf and the camera. Look in "Diagnostics" for one of these errors:

- `curl: (22) The requested URL returned error: 401`: the VAPIX credentials are wrong or missing, or the "Clear all values" slider was left on. The account needs at least operator access.
- `fork/exec .../set_overlay_text.sh: permission denied`: the helper script was uploaded without "Make executable". Delete it and upload it again with the box ticked.
- `fork/exec .../set_overlay_text.sh: no such file or directory`: the helper script is not uploaded, or it has Windows line endings. Upload it again with "Convert to Unix line endings" ticked.

`Metric buffer overflow` warnings usually come together with these errors, since the values can't be sent and pile up.

If there are no errors, check that the overlay uses `#D1` as data source. The script writes to `#D1`, so an overlay that uses another modifier shows nothing.

#### No "Linegraph" widget on the camera

Some cameras only offer "Text" and "Image" overlays, for example the AXIS M1055-L on AXIS OS 12.10. Add a text overlay with `CPU: #D1 %` instead. The camera replaces `#D1` with the latest CPU value.

## Files

## Configuration Details
