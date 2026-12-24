# Port Security for Tejas

A Windows desktop tool for **bulk Port-Security automation on Tejas switches over Telnet**.
Load a list of switch IPs, set an interface range and credentials, and the app logs in to each switch and applies Port Security with sticky MAC learning. It then saves the configuration and gives you a per-switch report you can export to Excel.

> Author: **Nitesh**

---

## Features

- **Bulk execution:** run the same Port-Security workflow on many switches, one after another.
- **Flexible IP input:** type, paste, or load IPs from a text file. Separate them with new lines, spaces, commas, or semicolons; lines starting with `#` are ignored. Each IP is checked as you type.
- **Built-in Telnet client:** handles option negotiation, `--More--` pagination, and `[y/n]` confirmation prompts on its own.
- **Dry Run mode:** simulates the whole workflow and logs the commands it *would* send, without connecting to any switch.
- **Simulate Switch:** starts a local mock Telnet switch on `127.0.0.1` so you can test the full live flow safely.
- **Test Reachability:** a quick TCP check of the Telnet port on every target switch.
- **Retry Failed:** re-runs only the switches that failed, were unreachable, or were stopped.
- **Error detection:** stops a switch's run right away if it finds:
  - authentication failures
  - invalid commands or interfaces
  - global Port Security disabled
  - sticky-mode or port-security enable errors
  - save errors
- **Live dashboard:** shows totals, OK and failed counts, elapsed time, a progress bar, a per-switch status table, and a step-by-step pipeline indicator.
- **Detailed transcripts:** double-click a switch row to see every command sent and the switch's full output.
- **Log console:** filter by level, search, auto-scroll, copy, or save logs to a file.
- **Excel report:** exports an `.xlsx` workbook with *Execution Summary* and *Detailed Logs* sheets. It falls back to CSV if needed.
- **Safety first:** asks you to confirm before every live run, and only bounces interfaces (`shutdown` / `no shutdown`) if you turn that on.

---

## Commands Executed on Each Switch

In **Live** mode, after logging in, the tool sends these commands one at a time, waiting for the right CLI prompt each time:

```text
enable
configure
port-security                          ! enable global port security
interface <Interface Range>            ! e.g. 0/1-0/8
port-security
port-security max-dynamic 1
port-security mac-address sticky
shutdown                               ! only if "Execute shutdown / no shutdown" is checked
no shutdown                            ! only if "Execute shutdown / no shutdown" is checked
exit
exit
<Verify Cmd>                           ! optional, e.g. a "show" command
write memory confirm                   ! falls back to "write memory" + "y" if not supported
```

---

## Getting Started

### Requirements

- Windows 10 / 11
- Telnet (TCP port 23 by default) access from your PC to the target switches
- Switch login credentials (and an enable password, if one is set)

No Python install is needed. The app is a single self-contained executable.

### Download & Run

1. Download [`Tejs_port_security_exe/PortSecurityTejas.exe`](Tejs_port_security_exe/PortSecurityTejas.exe).
2. Double-click it to launch.
   > Windows SmartScreen may warn about an unrecognized app because the exe is not code-signed. Click **More info → Run anyway** if you trust the source.

---

## How to Use

1. **Target Switch IPs:** enter one or more switch IPs, or use **Load File...** / **Paste**.
2. **Connection & Port Security Settings:**

   | Field | Default | Description |
   |---|---|---|
   | Interface Range | `0/1-0/8` | Interfaces to configure |
   | Username | `admin` | Telnet login username |
   | Password | *(blank)* | Leave blank to just press ENTER |
   | Enable Pass | *(blank)* | Leave blank to just press ENTER |
   | Port / Conn / Cmd (s) | `23` / `10` / `15` | Telnet port, connect timeout, command timeout |
   | Verify Cmd | *(optional)* | Command to run before saving (e.g. a `show` command) |

3. **Choose a mode:**
   - Tick **Dry Run Mode** to simulate only, or leave it unticked for **Live Execution**.
   - Tick **Execute shutdown / no shutdown on interfaces** only if you want the ports bounced. Links will briefly go down.
4. *(Recommended)* Click **Test Reachability** first, and/or **Simulate Switch** to check the flow.
5. Click **Start Live Execution** (or **Start Dry Run**), check the summary, and confirm.
6. Watch progress in the status table and log console. Use **Stop** at any time.
7. Click **Export Excel** to save the report, and **Retry Failed** to re-run any failed switches.

---

## Switch Status Values

| Status | Meaning |
|---|---|
| `PENDING` | Queued, not started yet |
| `RUNNING` | Currently being configured |
| `SUCCESS` | Port Security configured and saved |
| `DRY-RUN OK` | Simulation completed without errors |
| `REACHABLE` / `UNREACHABLE` | Result of a reachability test |
| `FAILED` | An error was detected; see the *Error / Report* column or the transcript |
| `STOPPED` | Stopped by the user |

---

## Troubleshooting

- **Unreachable / connection timed out:** check routing and firewalls, and make sure Telnet is enabled on the switch and on the configured port.
- **Authentication failure:** check the username, password, and enable password.
- **Global Port Security Disabled:** check the exact global enable command for that switch model and firmware.
- **Invalid Command or Interface:** check the interface range format for the switch (e.g. `0/1-0/8`).
- **App crashes:** the error details are saved to `PortSecurityTejas_crash.log` in your temp folder (`%TEMP%`).

---

## Security Notes

- Telnet sends credentials in **plain text**. Use this tool only on trusted management networks.
- Passwords are masked in the UI and logs but are **not** stored by the application.
- Always run a **Dry Run** or **Simulate Switch** first, and test on a small batch before a large live rollout.

---

## Repository Structure

```text
PortSecurity_for_Tejas/
├── README.md
└── Tejs_port_security_exe/
    └── PortSecurityTejas.exe   # Standalone Windows application (Python + Tkinter, built with PyInstaller)
```
