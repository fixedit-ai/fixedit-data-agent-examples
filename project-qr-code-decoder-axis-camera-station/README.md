# AXIS Camera Station Integration for the FixedIT QR Code Decoder

This example uses the [FixedIT Data Agent](https://fixedit.ai/products-data-agent/) to consume QR or barcode detections from the FixedIT QR Code Decoder ACAP application and push them to the external data sources in the AXIS Camera Station VMS.

## How It Works

The FixedIT QR Code Decoder ACAP application has the capability to write each detected code as a JSON message to a Unix domain socket. We make use of this in the FixedIT Data Agent and uses the `inputs.socket_listener` plugin to read the messages from the socket.

TODO

### AXIS OS Compatibility

- **Minimum AXIS OS version**: Any version of AXIS OS that supports the FixedIT QR Code Decoder ACAP application and the FixedIT Data Agent.
- **Commands used**: TODO

### FixedIT Data Agent Compatibility

- **Minimum Data Agent version**: Any version.

## Quick Setup

TODO

## Configuration

The configuration is set with environment variables. Set them as Extra Telegraf variables in the FixedIT Data Agent.

| Variable                 | Required | Default                                 | Description                                                               |
| ------------------------ | -------- | --------------------------------------- | ------------------------------------------------------------------------- |
| `ACS_SERVER_IP`          | Yes      |                                         | IP address or hostname of the AXIS Camera Station server                  |
| `ACS_SOURCE`             | Yes      |                                         | Source identifier for the data in AXIS Camera Station                     |
| `ACS_USERNAME`           | Yes      |                                         | Username for basic authentication to the AXIS Camera Station API          |
| `ACS_PASSWORD`           | Yes      |                                         | Password for basic authentication to the AXIS Camera Station API          |
| `ACS_PORT`               | No       | `55756`                                 | Port of the AXIS Camera Station API                                       |
| `ACS_EXTERNAL_DATA_TYPE` | No       | `QRCodeDetection`                       | Type identifier for the external data                                     |
| `CURL_INSECURE`          | No       | `false`                                 | Set to `true` to skip SSL certificate verification                        |
| `READER_SOCKET_PATH`     | No       | `/dev/shm/fixedit.qr_code_decoder.sock` | Path of the Unix domain socket that the FixedIT QR Code Decoder writes to |

`HELPER_FILES_DIR` and `TELEGRAF_DEBUG` are set automatically by the FixedIT Data Agent.