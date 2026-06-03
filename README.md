# Educational Keylogger

**Windows keylogging and client-server monitoring project built in C++**

![Language](https://img.shields.io/badge/Language-C++-00599C)
![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Networking](https://img.shields.io/badge/Networking-TCP-green)
![API](https://img.shields.io/badge/API-Win32-orange)
![Status](https://img.shields.io/badge/Project-Educational-yellow)

---

## Overview

Educational Keylogger is a beginner-level cybersecurity and systems-programming project designed to explore how keyboard monitoring software operates internally.

The project combines:

* Windows API programming
* Keyboard event capture
* TCP client-server communication
* Windows Registry persistence
* Activity analytics
* Log collection and transmission

The repository was created strictly for educational purposes to better understand both offensive techniques and the defensive mechanisms used by antivirus and endpoint protection solutions.

---

## Architecture

```text
┌─────────────────┐
│   Victim Host   │
│                 │
│  keylogger.exe  │
└────────┬────────┘
         │
         │ TCP
         ▼
┌─────────────────┐
│  Attacker Host  │
│                 │
│   server.cpp    │
└─────────────────┘
```

The client captures keyboard and mouse activity and transmits collected data to a listening TCP server.

---

## Features

| Feature                 | Description                                 |
| ----------------------- | ------------------------------------------- |
| Keyboard Monitoring     | Captures keyboard events using WinAPI       |
| Mouse Monitoring        | Records left and right mouse clicks         |
| Real-Time Transmission  | Sends captured events over TCP              |
| Local Logging           | Stores collected data locally               |
| Startup Persistence     | Registers itself in Windows startup         |
| Activity Analytics      | Generates usage statistics every 500 events |
| Buffered Reconstruction | Attempts to reconstruct recent user input   |
| Remote Collection       | Uploads collected logs to the server        |

---

## Analytics Collected

Every 500 captured events, the client generates a report containing:

| Metric          | Description                                |
| --------------- | ------------------------------------------ |
| Total Events    | Keyboard + mouse activity                  |
| Keyboard Events | Total keyboard presses                     |
| Mouse Events    | Left and right clicks                      |
| Enter Usage     | Number of Enter presses                    |
| Backspace Usage | Number of Backspace presses                |
| Shift Usage     | Number of Shift presses                    |
| Buffered Text   | Potentially meaningful reconstructed input |

---

## Input Reconstruction

The client maintains a rolling buffer of the most recent inputs.

Whenever an Enter key is detected:

```text
hello
mypassword123
example@email.com
```

The buffer is processed and stored as a potentially useful text snippet.

This feature was implemented as a learning exercise in input processing and event correlation.

---

## Project Structure

```text
Educational-Keylogger/
│
├── keylogger.cpp      # Client application
├── server.cpp         # TCP listener / collector
└── README.md
```

---

## How It Works

### Step 1 — Start the Server

```bash
./server
```

The server begins listening for incoming TCP connections.

---

### Step 2 — Launch the Client

```bash
keylogger.exe
```

The client:

1. Adds itself to startup
2. Begins monitoring input
3. Connects to the configured server
4. Streams captured events

---

### Step 3 — Receive Data

The server displays received events in real time and appends them to:

```text
received_log.txt
```

---

## Technical Concepts Demonstrated

### Windows API

* `GetAsyncKeyState()`
* `SetConsoleCtrlHandler()`
* `GetModuleFileName()`
* Registry manipulation APIs

### Networking

* Winsock2
* TCP sockets
* Client-server communication
* Remote log transmission

### Persistence

The project demonstrates a basic persistence mechanism using:

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
```

---

## Known Limitations

| Limitation            | Details                                  |
| --------------------- | ---------------------------------------- |
| No Encryption         | Data is transmitted in plaintext         |
| Hardcoded IP          | Server address is fixed in source code   |
| No Authentication     | Any compatible listener can receive data |
| Basic Key Mapping     | Limited handling of special keys         |
| No Evasion Techniques | Easily detected by antivirus products    |

---

## Security Notice

Modern antivirus and endpoint protection solutions can detect this project easily.

Detection is expected because the software performs several behaviors commonly associated with malware, including:

* Keystroke monitoring
* Registry persistence
* Remote communication
* Activity logging

---
