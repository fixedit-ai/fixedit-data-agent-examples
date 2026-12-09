# CPU Usage on Overlay

## How It Works

## Why Choose This Approach?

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

## Files

## Configuration Details

The CPU input (`config_input_cpu.conf`) collects total CPU usage once per interval and names the measurement `cpu_sample` instead of `cpu`. This keeps it separate from the bundled config, which also uses `cpu`. Both outputs use `namepass = ["cpu_sample"]`, so they only receive this measurement.

Each value goes to two places, rounded to a whole number:

- The logs output (`config_output_logs.conf`) writes it to `stdout`, which the FixedIT Data Agent shows in `Logs->Pipeline Data`.
- The overlay output (`config_output_overlay.conf`) passes it to `set_overlay_text.sh`, which sets overlay modifier `#D1` by default. The modifier can be changed through `OVERLAY_TEMPLATE_ID`.

The project uses these variables from `Configuration->Variables`:

- `SYNC_INTERVAL_SECONDS` and `FLUSH_INTERVAL_SECONDS`: how often CPU usage is collected and written.
- `VAPIX_USERNAME` and `VAPIX_PASSWORD`: the camera account the helper script uses to update the overlay.
- `TELEGRAF_DEBUG`: when `true`, the helper script also writes a debug log to `set_overlay_text.debug` in the helper files directory.
