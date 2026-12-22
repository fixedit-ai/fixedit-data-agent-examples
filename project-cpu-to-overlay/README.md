# CPU Usage on Overlay

This project demonstrates how to monitor CPU usage on an AXIS device using the [FixedIT Data Agent](https://fixedit.ai/products-data-agent).

Telegraf collects the device's total CPU usage, prints it in the FixedIT Data Agent logs, and shows it as a dynamic overlay on the camera's video stream.

## How It Works

At each sync interval, Telegraf samples total CPU usage and reports the active percentage as a `cpu_sample` metric. The first sample establishes a baseline, the next lets Telegraf calculate usage. The value is rounded to a whole number and sent to two outputs:

One prints it in the FixedIT Data Agent’s `Logs->Pipeline Data` tab, and the other passes it to `set_overlay_text.sh`.

The helper script uses the VAPIX Dynamic Overlay API with Digest Authentication to update a camera overlay modifier.

## Why Choose This Approach?

With the FixedIT Data Agent, you can create your own edge-based workflows and automations that run directly in the Axis devices. You can do this without knowing anything about the Axis [ACAP SDK](https://www.axis.com/for-developers/acap), C and C++ programming. This makes the edge available to a much wider audience of developers, system integrators and IT professionals.

This project shows how to get a value from the device into the video itself. Telegraf reads the CPU usage, and the `exec` output passes it to a small shell script that updates an overlay through the camera's VAPIX API. The same pattern works for any value you can collect with Telegraf, such as memory usage.

## Table Of Contents

<!-- toc -->

- [Compatibility](#compatibility)
  - [AXIS OS Compatibility](#axis-os-compatibility)
  - [FixedIT Data Agent Compatibility](#fixedit-data-agent-compatibility)
- [Quick Setup](#quick-setup)
- [Creating an Operator Account](#creating-an-operator-account)
- [Troubleshooting](#troubleshooting)
  - [No CPU values in the Logs tab](#no-cpu-values-in-the-logs-tab)
  - [The overlay is not updating](#the-overlay-is-not-updating)
  - [No "Linegraph" widget on the camera](#no-linegraph-widget-on-the-camera)
- [Files](#files)
- [Configuration Details](#configuration-details)

<!-- tocstop -->

## Compatibility

### AXIS OS Compatibility

- **Minimum AXIS OS version**: AXIS OS 11.11 or newer.
- **Required hardware**: A device with an ARTPEC System on Chip (SoC) and at least ARTPEC-8. Devices with Ambarella SoCs do not support overlay widgets.
- **Required tools**: Uses `curl` to send requests to the VAPIX Dynamic Overlay API with Digest Authentication. Uses standard Unix utilities and POSIX shell (`sh`) to execute the helper script. The guide depends on Overlay Widgets which was added in AXIS OS 11 (tested OK on AXIS OS 11.11, missing on AXIS OS 10, not tested in older AXIS OS 11.x), but older AXIS OS versions can use text overlays instead.

### FixedIT Data Agent Compatibility

- **Minimum Data Agent version**: 1.5.0
- **Required features**: Uses the `serializers.template` plugin added in v1.5.0.

## Quick Setup

1. Disable the bundled configuration files under `Configuration->Files`.

   ![Disable bundled config files](../.images/configuration-page-disable-bundled.png)

2. Upload and enable all `.conf` files under `Configuration->Files` by pressing the "Upload Config" button and then "Enable" next to the uploaded file.

   ![Enable project config files](.images/config-page.png)

3. Upload `set_overlay_text.sh` by pressing the "Upload helper file" button and mark it as "Make Executable". Leave "Convert to Unix line endings" checked.

   ![Upload Helper File](.images/helper-file.png)

4. Under `Configuration->Variables`, turn off the "Clear all values" slider in the "VAPIX credentials" section, enter the username and password of a VAPIX account with at least operator access, and press "Save".

   ![Fill in VAPIX credentials](../.images/fill-in-vapix-credentials.png)

5. Open `Logs->Pipeline Data` and check that a line with the current CPU usage appears once per interval. The interval is `SYNC_INTERVAL_SECONDS` under `Configuration->Variables` (60 seconds by default). The first overlay update can take about two intervals: the first CPU sample establishes a baseline, and the second lets the plugin calculate usage from the change between samples ([see `config_agent.conf`](config_agent.conf#L4-L6)).

   ![Displayed CPU usage logs](.images/cpu-usage.png)

6. In the camera's `Video->Overlays` tab, add a "Linegraph" overlay widget and set its data source to `#D1`. For details about the `#D1` modifier and how it is selected, see [How It Works](#how-it-works). If "Linegraph" is not available, see [Compatibility](#compatibility). It may require a newer AXIS OS version or a camera SoC that supports overlay widgets.
   To use another modifier, for example `#D2`, go to Configuration->Variables and click the "+" button under "Extra Telegraf variables". Enter `OVERLAY_TEMPLATE_ID` as the "Variable name" and `2` as the "Variable value", then click "Add". Use `#D2` as the data source. The value is the number only, `2`, not `#D2`.

   The overlay widgets also list `#D0`. It shows the same value as the `#D` modifier, which has no number. This project can't write to `#D0` or `#D`, since `OVERLAY_TEMPLATE_ID` only accepts the numbers 1 to 16. The camera rejects `0` with the error "Invalid index: 0".

   ![Linegraph overlay widget](.images/cpu-overlay.png)

7. After one to two sync intervals, open the live view and confirm that the CPU usage is displayed in the Linegraph overlay. With the default `SYNC_INTERVAL_SECONDS` value, this normally takes up to two minutes.

   ![Linegraph live view](.images/cpu-overlay-live-view.png)

## Creating an Operator Account

1. Go to the `System->Accounts` tab in the left-hand menu and click the `Add account` button.

   ![Accounts tab](.images/system-accounts.png)

2. Enter your account username and password, and make sure you select `Operator` from the `Privileges` drop-down menu.

   ![Creating account](.images/add-account.png)

3. Make sure that your new `Operator` account is now visible in the `Accounts` menu.

   ![Account added](.images/account-added.png)

## Troubleshooting

The first place to look is the "Logs" tab in the FixedIT Data Agent. "Pipeline Data" shows the CPU values that Telegraf collects, and "Diagnostics" shows errors from Telegraf and from `set_overlay_text.sh`.

Enable the `Debug` option in the FixedIT Data Agent for detailed logs. The helper script then also writes to `set_overlay_text.debug` in the `Helper files` section (refresh the page to see it). The file is only created if the script can start.

With `Debug` enabled, errors from the helper script are shown in "Diagnostics" as a list of numbers instead of text. Read them in `set_overlay_text.debug` instead, or turn `Debug` off.

**Note**: Don't leave debug enabled long-term as it creates large log files.

### No CPU values in the Logs tab

The CPU plugin needs two samples to calculate the usage, so the first value appears after two collection intervals. If nothing appears after that, check that all `.conf` files are enabled and that the bundled configuration files are disabled.

### The overlay is not updating

If the CPU values show up in "Pipeline Data" but not in the video, the problem is between Telegraf and the camera. Look in "Diagnostics" for one of these errors. They repeat every time Telegraf tries to send a value.

- `set_overlay_text.sh: VAPIX_USERNAME and VAPIX_PASSWORD must be set`: no VAPIX username or password is set. Enter them in the "VAPIX credentials" section, and check that "Clear all values" is turned off. When it is on, the username and password fields are hidden and the values are empty.
- `set_overlay_text.sh: request failed for template_id=1 (exit 22): curl: (22) The requested URL returned error: 401`: the camera rejected the VAPIX username or password. Check them in the "VAPIX credentials" section.
- `fork/exec .../set_overlay_text.sh: permission denied`: the helper script was uploaded without "Make executable". Delete it and upload it again with the box ticked. An executable script is shown in green with a `>_` icon in the "Helper files" list.
- `fork/exec .../set_overlay_text.sh: no such file or directory`: the helper script is not uploaded. Upload it with "Upload Helper File".

The first two errors come from the helper script. In "Diagnostics" they are on a line with `Command error:`, followed by a line that ends with `exited 1 with exit status 1`.

From the third failed attempt, "Diagnostics" also shows `Metric buffer overflow; 1 metrics have been dropped`, since the values can't be sent and pile up.

If there are no errors, check the data source of the overlay. The script writes to `#D1` by default, or to `#D2` if `OVERLAY_TEMPLATE_ID` is set to `2`. An overlay that uses another modifier shows nothing.

### No "Linegraph" widget on the camera

Some cameras only offer "Text" and "Image" overlays. See [Compatibility](#compatibility) for which cameras support overlay widgets. On those cameras, add a text overlay with `CPU: #D1 %` instead. The camera replaces `#D1` with the latest CPU value.

## Files

- `config_agent.conf`: Sets the global Telegraf collection and flush intervals.
- `config_input_cpu.conf`: Collects total CPU usage as the `cpu_sample` metric.
- `config_output_logs.conf`: Writes `cpu_sample` metrics to the FixedIT Data Agent logs.
- `config_output_overlay.conf`: Sends `cpu_sample` metrics to the camera overlay by running `set_overlay_text.sh`.
- `set_overlay_text.sh`: Helper script run by `config_output_overlay.conf`. This updates the overlay text through the VAPIX API.

## Configuration Details

The CPU input (`config_input_cpu.conf`) collects total CPU usage once per interval and names the measurement `cpu_sample` instead of `cpu`. This keeps it separate from the bundled config, which also uses `cpu`. Both outputs use `namepass = ["cpu_sample"]`, so they only receive this measurement.

Each value goes to two places, rounded to a whole number:

- The logs output (`config_output_logs.conf`) writes it to `stdout`, which the FixedIT Data Agent shows in `Logs->Pipeline Data`.
- The overlay output (`config_output_overlay.conf`) passes it to `set_overlay_text.sh`, which sets overlay modifier `#D1` by default. The modifier can be changed through `OVERLAY_TEMPLATE_ID`.

The project uses these variables from `Configuration->Variables`:

- `SYNC_INTERVAL_SECONDS` and `FLUSH_INTERVAL_SECONDS`: how often CPU usage is collected and written.
- `VAPIX_USERNAME` and `VAPIX_PASSWORD`: the camera account the helper script uses to update the overlay.
- `TELEGRAF_DEBUG`: when `true`, the helper script also writes a debug log to `set_overlay_text.debug` in the helper files directory.
