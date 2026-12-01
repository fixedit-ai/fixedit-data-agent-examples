# CPU Usage on Overlay

## How It Works

## Why Choose This Approach?

## Table Of Contents

## Compatibility

## Quick Setup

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
