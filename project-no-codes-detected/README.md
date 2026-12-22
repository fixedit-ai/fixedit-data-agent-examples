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
- [Local Testing on Host](#local-testing-on-host)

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

## Local Testing on Host

You can test the counting and alert logic locally with Telegraf in [Docker Desktop](https://www.docker.com/products/docker-desktop/) before deploying to your Axis device.

The `event_handler` program only exists on the camera, so the host test in `test_files/test_no_codes_detected.conf` reads codes from `/tmp/codes.txt` inside the container and only prints the alert to stdout. The heartbeat and the Starlark processor are the same as in `no_codes_detected.conf`.

The commands below are for PowerShell. Run them from the `project-no-codes-detected` folder.

Start Telegraf in the background with a 5 second gap:

```powershell
docker run -d --rm --name no-codes-test -e NO_CODE_GAP_MS=5000 -v ${PWD}:/project telegraf:1.39 sh -c "touch /tmp/codes.txt && telegraf --config /project/test_files/test_no_codes_detected.conf"
```

Wait about 10 seconds and check the log. No codes have arrived, so the alert is active:

```powershell
docker logs no-codes-test 2>&1 | Select-String "no_code_alert|code counted"
```

```txt
D! [processors.starlark] no_code_alert active=True
```

Simulate a decoded QR code:

```powershell
docker exec no-codes-test sh -c "echo CodeDecodedEvent count=1i >> /tmp/codes.txt"
```

Wait about 10 seconds and check the log again. The alert turns off at once, and turns on again after the next full period without codes:

```txt
D! [processors.starlark] code counted code_type=None value=None count=1
D! [processors.starlark] no_code_alert active=False
D! [processors.starlark] no_code_alert active=True
```

Stop the test:

```powershell
docker stop no-codes-test
```
