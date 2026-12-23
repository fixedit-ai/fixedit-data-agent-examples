# No QR Codes on a Conveyor

This project watches a conveyor with the [FixedIT Data Agent](https://fixedit.ai/products-data-agent/) and the [FixedIT QR Code Decoder](https://fixedit.ai/products-acaps/). Every decoded QR code counts. The heartbeat interval is `NO_CODE_GAP_MS` (1000 milliseconds when unset). One full interval with no QR code sets a stateful Axis event to active.

The event stays active until another code is decoded, which sets it back to inactive. Only those changes are sent.

## How It Works

```mermaid
flowchart TD
    QR["FixedIT QR Code Decoder"] --> EVT["CodeDecodedEvent"]
    EVT --> IN["inputs.execd event_handler<br/>no_codes_detected.conf"]
    XGap["NO_CODE_GAP_MS"] --> HB["Heartbeat<br/>one empty period"]
    HB --> STAR
    IN --> STAR["Starlark<br/>count QR codes in the period"]
    STAR -->|no_code_alert active| EV["outputs.execd<br/>stateful NoCodeDetected"]
    STAR --> LOGS["stdout<br/>Logs tab"]

    style XGap fill:#f5f5f5,stroke:#9e9e9e
    style QR fill:#ffffff,stroke:#9e9e9e
    style EVT fill:#ffffff,stroke:#9e9e9e
    style IN fill:#e8f5e9,stroke:#43a047
    style HB fill:#e8f5e9,stroke:#43a047
    style STAR fill:#f3e5f5,stroke:#8e24aa
    style EV fill:#ffebee,stroke:#e53935
    style LOGS fill:#ffebee,stroke:#e53935
```

Color scheme:

- Light green: Input nodes / data ingestion
- Purple: Processor nodes
- Red: Output nodes
- Light gray: Environment variables
- White: External systems

## Table of Contents

<!-- toc -->

- [Compatibility](#compatibility)
  - [AXIS OS Compatibility](#axis-os-compatibility)
  - [FixedIT Data Agent Compatibility](#fixedit-data-agent-compatibility)
- [Quick Setup](#quick-setup)
- [Configuration Details](#configuration-details)
  - [Agent Settings](#agent-settings)
  - [QR Code Input](#qr-code-input)
  - [Heartbeat Input](#heartbeat-input)
  - [Counting and Alert Logic](#counting-and-alert-logic)
  - [Event Output](#event-output)
  - [Log Output](#log-output)
  - [Choosing the Gap](#choosing-the-gap)

<!-- tocstop -->

## Compatibility

### AXIS OS Compatibility

- **Minimum AXIS OS version**: No specific version required.
- **Required tools**: None beyond the FixedIT QR Code Decoder ACAP.

### FixedIT Data Agent Compatibility

- **Minimum Data Agent version**: 1.7.0
- **Required features**: `event_handler` subscribe which was added in version 1.7.0.

## Quick Setup

1. Install the FixedIT QR Code Decoder and the FixedIT Data Agent on the camera. Point the camera at the conveyor so QR codes pass through the decoder's view.
2. Optional: under Configuration->Variables, add an Extra Telegraf variable `NO_CODE_GAP_MS`. That number is the heartbeat interval in milliseconds. One interval with no QR code raises the alert. When unset, the interval is 1000 milliseconds.
3. In the FixedIT Data Agent, under Configuration->Files, disable the bundled configuration files.
4. Upload `no_codes_detected.conf` and enable it.
5. Open Logs->Pipeline Data. After the configured gap with no QR code, a `no_code_alert` metric appears with `"active": true`. The next QR code produces `"active": false`.

Then create an overlay to show the alert on the video stream:

1. Go to the camera's System->Events tab and create a new rule with the "FixedIT No QR Code" event as a condition. Select the "Use overlay text while the rule is active" action. Set a text like "NO CODES DETECTED!".
2. Go to the camera's Video->Overlays tab and add a new "Text" overlay widget, configure it to use `#D` as data source.

## Configuration Details

Everything is in one file, `no_codes_detected.conf`. The sections below follow the same order as the file.

### Agent Settings

The `[agent]` block has two settings:

- `debug`: Turns on debug logging when the FixedIT Data Agent sets `TELEGRAF_DEBUG`. It is off by default.
- `metric_buffer_limit`: Keeps at most 100 unsent metrics per output in memory if the output cannot keep up.

### QR Code Input

The `inputs.execd` block starts the `event_handler` program and subscribes to the `CodeDecodedEvent` event from the FixedIT QR Code Decoder. Each event becomes one metric with two fields:

- `value`: The text stored in the code.
- `code_type`: The type of code.

Every event counts, no matter what the code contains.

### Heartbeat Input

The `inputs.exec` block runs `echo` once per interval and creates a metric named `no_code_heartbeat`. The value in the metric is not used. The heartbeat only tells the next step that one period has ended.

### Counting and Alert Logic

The `processors.starlark` block remembers how many codes have arrived since the last heartbeat and whether the alert is active:

| What happens                             | Result                                      |
| ---------------------------------------- | ------------------------------------------- |
| A code arrives                           | The count goes up and the alert is inactive |
| A heartbeat arrives, count is above zero | The count is reset to zero                  |
| A heartbeat arrives, count is zero       | The alert is active                         |

A `no_code_alert` metric is only created when the alert changes. The first result after a start is always sent, because there is no earlier state to compare with.

### Event Output

The `outputs.execd` block sends each `no_code_alert` metric to `event_handler`, which produces the Axis event. The most important settings are:

- `nice_name`: The name shown in the camera's event list, "FixedIT No QR Code".
- `stateful = true`: The event stays active or inactive until the next change, so a rule can run for as long as the alert is active.
- `metric_batch_size = 1`: Each change is sent at once instead of waiting for more metrics.

### Log Output

The `outputs.file` block prints the same `no_code_alert` metrics as JSON to stdout, so you can see them under Logs->Pipeline Data.

### Choosing the Gap

`NO_CODE_GAP_MS` is the only variable you need to consider. It sets the time between heartbeats.

| Variable         | Default | Unit         | Example |
| ---------------- | ------- | ------------ | ------- |
| `NO_CODE_GAP_MS` | `1000`  | Milliseconds | `5000`  |

Enter only the number. The configuration file adds `ms` after it, so `5000ms` does not work.

The heartbeat does not restart when a code arrives. The alert therefore turns on between one and two gaps after the last code. With `5000`, that is between 5 and 10 seconds.

Choose a gap that is longer than the longest normal time between two codes on your conveyor. A shorter gap can trigger the alert while the conveyor is working normally. A longer gap means that it takes more time before you are alerted.
