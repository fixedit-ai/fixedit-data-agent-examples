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
2. Upload and enable all `.conf` files under Configuration->Files by pressing the "Upload Config" button and then "Enable" next to the uploaded file.
3. Upload `set_overlay_text.sh` by pressing the "Upload helper file" button and mark it as "Make Executable".
4. Unselect the "Clear all values" slider under the "VAPIX credentials" section and input the username and password of a VAPIX account that has at least operator access. See [Creating an Operator Account](#creating-an-operator-account) if you need to create one.
5. Verify that you see blue lines in the "Logs" tab with the current CPU usage.
6. Go to the camera's Video->Overlays tab and add a new "Linegraph" overlay widget, configure it to use `#D1` as data source.
   To use another modifier, for example `#D2`, go to Configuration->Variables and click the "+" button under "Extra Telegraf variables". Enter `OVERLAY_TEMPLATE_ID` as the "Variable name" and `2` as the "Variable value", then click "Add". Use `#D2` as the data source. The value is the number only, `2`, not `#D2`.

   The overlay widgets also list `#D0`. It shows the same value as the `#D` modifier, which has no number. This project can't write to `#D0` or `#D`, since `OVERLAY_TEMPLATE_ID` only accepts the numbers 1 to 16. The camera rejects `0` with the error "Invalid index: 0".

![Linegraph overlay widget](.images/cpu-overlay.png)

## Creating an Operator Account

1. Go to the `System->Accounts` tab in the left-hand menu and click the `Add account` button.

   ![Accounts tab](.images/system-accounts.png)

2. Enter your account username and password, and make sure you select `Operator` from the `Privileges` drop-down menu.

   ![Creating account](.images/add-account.png)

3. Make sure that your new `Operator` account is now visible in the `Accounts` menu.

   ![Account added](.images/account-added.png)

## Files

- `config_agent.conf`: Sets the global Telegraf collection and flush intervals.
- `config_input_cpu.conf`: Collects total CPU usage as the `cpu_sample` metric.
- `config_output_logs.conf`: Writes `cpu_sample` metrics to the FixedIT Data Agent logs.
- `config_output_overlay.conf`: Sends `cpu_sample` metrics to the camera overlay by running `set_overlay_text.sh`.
- `set_overlay_text.sh`: Helper script run by `config_output_overlay.conf`. This updates the overlay text through the VAPIX API.

## Configuration Details
