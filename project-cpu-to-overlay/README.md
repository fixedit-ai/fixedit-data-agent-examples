# CPU Usage on Overlay

This project demonstrates how to monitor CPU usage on an AXIS device using the [FixedIT Data Agent](https://fixedit.ai/products-data-agent).

Telegraf collects the device's total CPU usage, prints it in the FixedIT Data Agent logs, and shows it as a dynamic overlay on the camera's video stream.

## How It Works

## Why Choose This Approach?

With the FixedIT Data Agent, you can create your own edge-based workflows and automations that run directly in the Axis devices. You can do this without knowing anything about the Axis [ACAP SDK](https://www.axis.com/for-developers/acap), C and C++ programming. This makes the edge available to a much wider audience of developers, system integrators and IT professionals.

The project is also a template for getting any value into the video. The `exec` output passes each value to a small shell script, which updates the overlay through the camera's VAPIX API. The same pattern works for anything you can collect with Telegraf, such as memory usage.

## Table Of Contents

- [CPU Usage on Overlay](#cpu-usage-on-overlay)
- [How It Works](#how-it-works)
- [Why Choose This Approach?](#why-choose-this-approach)
- [Compatibility](#compatibility)
  - [AXIS OS Compatibility](#axis-os-compatibility)
  - [FixedIT Data Agent Compatibility](#fixedit-data-agent-compatibility)
- [Quick Setup](#quick-setup)
- [Creating an Operator Account using VAPIX](#creating-an-operator-account-using-vapix)
- [Files](#files)
- [Configuration Details](#configuration-details)

## Compatibility

## Quick Setup

## Files

## Configuration Details
