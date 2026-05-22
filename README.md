# Raspberry Pi 5 SDR Server Switchboard

This project sets up a Raspberry Pi 5 as a lightweight SDR server controller for an SDRplay RSP1B.

The Raspberry Pi can run multiple SDR backends, but only one backend should control the SDR hardware at a time.

The switchboard will eventually be a small web app that lets you start and stop different SDR backends remotely.

---

## System Overview

```text
Discone Antenna
   ↓
SDRplay RSP1B
   ↓ USB
Raspberry Pi 5
<<<<<<< HEAD
   ├── Example 1: SDRconnect Server
   ├── Example 2: OpenWebRX+
   ├── Example 3: Custom IQ Streamer
   ├── Example 4: SDR Recorder
=======
   ├── Example 1
   ├── Example 2
>>>>>>> 8a4d72b (Begining)
   └── Web Switchboard
          ↑
   Laptop / Phone / Desktop
```

---

## Example Backends

These are example SDR backends that the switchboard can control.

---

<<<<<<< HEAD
### Example 1: SDRconnect Server

SDRconnect Server lets the Raspberry Pi control the SDRplay RSP1B and stream/control it from another device running SDRconnect Client.

Use this when you want the easiest official SDRplay remote-control setup.

---

### Example 2: OpenWebRX+

OpenWebRX+ turns the Raspberry Pi into a browser-based SDR receiver.

Use this when you want to listen and view the spectrum/waterfall from a web browser.

---

### Example 3: Custom IQ Streamer

A custom IQ streamer is your own Python, C++, GNU Radio, or SoapySDR-based service that reads IQ data from the SDR and sends it over the network.

Use this when you want to build your own SDR data pipeline.

---

### Example 4: SDR Recorder

An SDR recorder service records IQ data or audio from the SDR to storage.

Use this when you want unattended recording, logging, or later signal analysis.

---

=======
>>>>>>> 8a4d72b (Begining)
## Important Rule

Only one SDR-owning backend should run at a time.

Good:

```text
Example 1 running
Example 2 stopped
Example 3 stopped
Example 4 stopped
```

Also good:

```text
Example 1 stopped
Example 2 running
Example 3 stopped
Example 4 stopped
```

Bad:

```text
Example 1 running
Example 2 running
Example 3 running
Example 4 running
```

Multiple backends trying to access the SDRplay RSP1B at the same time can cause device lock errors, crashes, or unstable behavior.

---

## Current Goal

The first goal is to define the SDR backends that the switchboard will eventually control.

The switchboard should eventually allow the user to select one active backend from a list of available examples.

Planned backend list:

```text
Example 1: SDRconnect Server
Example 2: OpenWebRX+
Example 3: Custom IQ Streamer
Example 4: SDR Recorder
```

---

## Final Project Goal

After the full setup is complete, the Raspberry Pi 5 should act like this:

```text
Raspberry Pi 5 SDR Server
├── Example 1: SDRconnect Server mode
├── Example 2: OpenWebRX+ mode
├── Example 3: Custom IQ Streamer mode
├── Example 4: SDR Recorder mode
└── Web Switchboard at port 8080
```

The web switchboard will let you choose which SDR mode is active without manually SSHing into the Raspberry Pi every time.