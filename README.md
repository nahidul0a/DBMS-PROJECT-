<div align="center">

# 🖥️ ResourceWatch
### Linux System Resource Monitoring Application

[![Platform](https://img.shields.io/badge/Platform-Linux%20%2F%20Ubuntu-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://ubuntu.com/)
[![Language](https://img.shields.io/badge/Language-C%2B%2B17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![Framework](https://img.shields.io/badge/GUI-Qt%206-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://www.qt.io/)
[![Build](https://img.shields.io/badge/Build-CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)](https://cmake.org/)

*Understanding and Monitoring Linux System Resources in Real Time.*

---

| Course | Course Code | Department | University | Platform |
| :---: | :---: | :---: | :---: | :---: |
| Operating System Lab | `CSE-322` | Computer Science and Engineering | Metropolitan University | Linux / Ubuntu |

</div>

<br />

## 📋 Table of Contents
- [1. Project Overview](#-1-project-overview)
- [2. Project Objectives](#-2-project-objectives)
- [3. Key Features](#-3-key-features)
- [4. Application Preview](#-4-application-preview)
- [5. Technologies Used](#-5-technologies-used)
- [6. System Architecture](#-6-system-architecture)
- [7. Project Structure](#-7-project-structure)
- [8. Installation & Build Guide](#-8-installation--build-guide)
- [9. Operating System Concepts](#-9-operating-system-concepts)
- [10. Testing & Verification](#-10-testing--verification)
- [11. Team Members](#-11-team-members)
- [12. Limitations & Future Scope](#-12-limitations--future-scope)
- [13. References](#-13-references)

---

## 📖 1. Project Overview

**ResourceWatch** is a Linux-based system resource monitoring application developed as an Operating System Lab project for the **CSE-322** course at **Metropolitan University**. It provides a clean, dark-themed graphical interface for monitoring CPU, RAM, disk usage, running processes, and system load averages. 

Beyond live tracking, ResourceWatch features configurable bottleneck detection, automated CSV resource history logging, text-based performance report generation, and live resource snapshot comparisons. Under the hood, it leverages **C++17**, **Qt 6**, and native Linux kernel interfaces—including the `/proc` pseudo-filesystem and POSIX process signals.

### ℹ️ Project Metadata

| Attribute | Details |
| :--- | :--- |
| **Project Name** | ResourceWatch |
| **Project Type** | Operating System Lab Project |
| **Course Title / Code** | Operating System Lab / `CSE-322` |
| **Programming Language** | C++17 |
| **GUI Framework** | Qt 6 Widgets & Qt 6 Charts |
| **Build System / Compiler** | CMake / GCC-G++ |
| **Target Platform** | Linux / Ubuntu |
| **University** | Metropolitan University |

---

## 🎯 2. Project Objectives

- [x] Monitor real-time CPU utilization and overall system performance.
- [x] Track RAM and disk space utilization accurately.
- [x] Display running system processes along with detailed metadata.
- [x] Provide fast process search (by PID or Name) and manual refresh controls.
- [x] Support interactive process-control operations (`Kill`, `Stop`, `Continue`).
- [x] Monitor 1-minute, 5-minute, and 15-minute system load averages.
- [x] Detect sustained resource bottlenecks using threshold and consecutive-sample rules.
- [x] Log historical resource usage samples in structured CSV format.
- [x] Generate readable performance summary reports with average and peak metrics.
- [x] Capture and compare system resource snapshots over time.

---

## ✨ 3. Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 Hardware & Load Monitoring</h3>
      <ul>
        <li><b>CPU Monitoring:</b> Real-time utilization tracking via digital indicators and live history line charts.</li>
        <li><b>Memory Monitoring:</b> Tracks used and available RAM alongside per-process memory consumption.</li>
        <li><b>Disk Monitoring:</b> Displays overall disk space utilization directly on the dashboard.</li>
        <li><b>System Load:</b> Parses <code>/proc/loadavg</code> to display 1m, 5m, and 15m load averages.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ Process Management & Control</h3>
      <ul>
        <li><b>Process Table:</b> Lists PID, Process Name, State (<code>S</code>, <code>R</code>, <code>I</code>, <code>Z</code>), and RAM usage (KB).</li>
        <li><b>Zombie Detection:</b> Automatically identifies and displays the active zombie process count.</li>
        <li><b>Search & Refresh:</b> Filter processes instantaneously by PID or name.</li>
        <li><b>Signal Controls:</b> Send <code>SIGKILL</code>/<code>SIGTERM</code> (Kill), <code>SIGSTOP</code> (Stop), and <code>SIGCONT</code> (Continue) based on OS permissions.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🚨 Bottleneck Detection</h3>
      <ul>
        <li>Monitors CPU, RAM, and Disk against configurable thresholds.</li>
        <li>Triggers a visual warning only after <b>3 consecutive high-usage samples</b> to prevent false alarms from brief spikes.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📑 Logging, Reports & Snapshots</h3>
      <ul>
        <li><b>CSV Logging:</b> Appends live metrics to <code>data/resource_history.csv</code>.</li>
        <li><b>Performance Reports:</b> Outputs summary stats (total samples, averages, peaks) to <code>reports/performance_report.txt</code>.</li>
        <li><b>Snapshot Comparison:</b> Captures baseline states and compares them against live usage to highlight percentage-point deltas.</li>
      </ul>
    </td>
  </tr>
</table>

### ⚠️ Default Bottleneck Thresholds

| Resource | Default Threshold | Trigger Condition |
| :--- | :---: | :--- |
| **CPU Utilization** | `80%` | Warning triggered after **3 consecutive** samples $\ge 80\%$ |
| **RAM Utilization** | `85%` | Warning triggered after **3 consecutive** samples $\ge 85\%$ |
| **Disk Utilization** | `90%` | Warning triggered after **3 consecutive** samples $\ge 90\%$ |

---

## 🖼️ 4. Application Preview

> **Note:** Ensure your screenshot images are stored inside the `screenshots/` directory so they render properly on GitHub.

| 1. System Dashboard | 2. Process Manager |
| :---: | :---: |
| ![System Dashboard](screenshots/dashboard.jpg)<br>*Real-time CPU, RAM, and disk utilization with live Qt Charts.* | ![Process Manager](screenshots/process-manager.jpg)<br>*Live process table, zombie counter, search bar, and signal controls.* |
| **3. System Resources & Load** | **4. Bottleneck Detection** |
| ![System Resources](screenshots/system-resources.jpg)<br>*Hardware usage breakdown alongside 1m, 5m, and 15m load averages.* | ![Bottleneck Detection](screenshots/bottleneck-detection.jpg)<br>*Threshold monitoring status and consecutive-sample alerts.* |
| **5. Performance Reports** | **6. Snapshot Comparison** |
| ![Performance Reports](screenshots/performance-reports.jpg)<br>*CSV logging toggle and automated summary report generator.* | ![Snapshot Comparison](screenshots/snapshot-comparison.jpg)<br>*Baseline capture and live delta comparison across system metrics.* |

---

## 🛠️ 5. Technologies Used

| Technology | Category | Purpose |
| :--- | :--- | :--- |
| **C++17** | Language | Core application logic, file parsing, and signal handling |
| **Qt 6 Widgets** | GUI Framework | Cross-platform desktop UI components, layouts, and styling |
| **Qt 6 Charts** | Data Visualization | Real-time time-series line graphs for CPU, RAM, and Disk |
| **CMake** | Build System | Automated cross-platform build configuration |
| **GCC / G++** | Compiler | Compiling C++17 source code on Linux |
| **Linux `/proc`** | Kernel Interface | Reading live hardware, load, and per-process statistics |
| **Linux Signals** | IPC / Control | Controlling process execution states (`KILL`, `STOP`, `CONT`) |
| **CSV & TXT** | Data Storage | Persistent logging (`resource_history.csv`) and reporting |

---

## 🏗️ 6. System Architecture

ResourceWatch follows a modular architecture separating low-level Linux kernel data collection from analysis, persistence, and the Qt 6 presentation layer.

### Data Flow Pipeline

```text
+-----------------------------------------------------------------------+
|                       LINUX KERNEL (/proc & Signals)                  |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|                          MONITORING MODULES                           |
|  [CPU Monitor]  [Memory Monitor]  [Disk Monitor]  [Process & Load]    |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|                     ANALYSIS & PERSISTENCE LAYER                      |
|  [Bottleneck Detector]   [Snapshot Comparator]   [CSV/Report Logger]  |
+-------------------+-------------------------------+-------------------+
                    |                               |
                    v                               v
+-----------------------------------+   +-------------------------------+
|            Qt 6 GUI               |   |         OUTPUT FILES          |
|  Dashboard, Charts, Process Table |   |  • data/resource_history.csv  |
|  Controls, Alerts & Snapshots     |   |  • reports/performance_...txt |
+-----------------------------------+   +-------------------------------+
```

### Module Responsibilities

| Module | Responsibility |
| :--- | :--- |
| **Qt 6 GUI** | Renders dashboard cards, charts, process table, control buttons, reports, and snapshot views |
| **CPU Monitor** | Calculates active CPU usage percentages from `/proc/stat` |
| **Memory Monitor** | Extracts total, used, and available memory metrics from `/proc/meminfo` |
| **Disk Monitor** | Queries filesystem statistics to compute disk space usage |
| **Process Monitor** | Enumerates `/proc/[pid]` directories to fetch PID, name, state, RAM, and zombie counts |
| **Load Monitor** | Reads 1-minute, 5-minute, and 15-minute load averages from `/proc/loadavg` |
| **Bottleneck Detector** | Evaluates resource samples against thresholds over consecutive intervals |
| **Logger & Report Generator** | Appends samples to CSV and computes average/peak summary reports |
| **Snapshot Comparison** | Stores point-in-time metrics and calculates percentage-point differences |
| **Process Control** | Dispatches POSIX signals (`SIGKILL`, `SIGSTOP`, `SIGCONT`) to target PIDs |

---

## 📂 7. Project Structure

```text
ResourceWatch/
├── src/                        # Core C++17 monitoring & backend logic
├── gui/                        # Qt 6 GUI windows, widgets, and stylesheets
├── data/
│   └── resource_history.csv    # Auto-generated CSV log of system metrics
├── reports/
│   └── performance_report.txt  # Auto-generated performance summary report
├── screenshots/                # Application UI screenshots for documentation
│   ├── dashboard.jpg
│   ├── process-manager.jpg
│   ├── system-resources.jpg
│   ├── bottleneck-detection.jpg
│   ├── performance-reports.jpg
│   └── snapshot-comparison.jpg
├── CMakeLists.txt              # CMake build configuration
└── README.md                   # Project documentation
```

---

## 🚀 8. Installation & Build Guide

### Prerequisites

Ensure you are running **Ubuntu** (or a compatible Debian-based Linux distribution) with `g++`, `cmake`, and the **Qt 6** development libraries installed.

```bash
sudo apt update
sudo apt install -y build-essential cmake qt6-base-dev qt6-charts-dev
```

### Clone the Repository

```bash
git clone https://github.com/shormi1mu/Operating-System-Lab-Project-.git
cd Operating-System-Lab-Project-
```

### Build & Run

```bash
# Create a build directory and configure CMake
cmake -B build

# Compile the project using all available CPU cores
cmake --build build -j$(nproc)

# Run the ResourceWatch GUI application
./build/ResourceWatchGUI
```

> **Tip:** If your CMake target generates a different binary name inside `build/`, verify it with `ls build/` and execute the corresponding binary.

---

## 🧠 9. Operating System Concepts

This project demonstrates practical implementations of core Operating System principles:

1. **Process Management:** Enumerating active processes via `/proc`, interpreting process states (`Running`, `Sleeping`, `Idle`, `Zombie`), and detecting zombie processes.
2. **Signals & Process Control:** Inter-process communication using POSIX signals (`kill()` system call) to terminate, suspend, and resume processes.
3. **Memory Management:** Tracking physical RAM allocation, available memory buffers, and resident set size (RSS) per process.
4. **CPU & System Utilization:** Sampling kernel jiffies/ticks to calculate real-time CPU load deltas.
5. **Virtual File Systems (`/proc`):** Interacting directly with the Linux kernel's pseudo-filesystem as a standard file-reading interface.
6. **System Load & Resource Contention:** Interpreting kernel run-queue load averages (`1m`, `5m`, `15m`) and identifying sustained contention via threshold detection.

---

## 🧪 10. Testing & Verification

The project includes **12 documented functional test cases** covering all core modules:

| Test ID | Test Area | Verification Scope |
| :---: | :--- | :--- |
| `TC-01` | **CPU Monitoring** | Real-time CPU percentage accuracy and chart updates |
| `TC-02` | **RAM Monitoring** | Accurate reporting of used and available system memory |
| `TC-03` | **Disk Monitoring** | Valid disk usage calculation and dashboard rendering |
| `TC-04` | **Process Monitoring** | Proper listing of PID, name, state, and memory usage |
| `TC-05` | **Process Search** | Instant filtering by numeric PID or process name substring |
| `TC-06` | **Process Refresh** | Manual table refresh reflecting newly spawned/terminated tasks |
| `TC-07` | **Stop & Continue Process** | Suspending (`SIGSTOP`) and resuming (`SIGCONT`) user processes |
| `TC-08` | **Zombie Process Detection** | Accurate detection and counting of processes in `Z` state |
| `TC-09` | **Bottleneck Detection** | Alert trigger after 3 consecutive samples above threshold |
| `TC-10` | **CSV Resource Logging** | Valid row creation and formatting in `data/resource_history.csv` |
| `TC-11` | **Performance Report** | Accurate average/peak calculations in `reports/performance_report.txt` |
| `TC-12` | **Snapshot Comparison** | Correct percentage-point delta calculation between two states |

---

## 👨‍💻 11. Team Members

Developed collaboratively by students of the **Department of Computer Science and Engineering, Metropolitan University**:

| Team Member | Student ID | Role & Contribution |
| :--- | :---: | :--- |
| **Nahida Islam Shormi** | `242-115-287` | Backend Implementation (System Resource Monitoring) |
| **Taiba Chowdhury** | `242-115-280` | Backend Implementation (Process Monitoring & Signal Control) |
| **MD. Nahidul Islam** | `242-115-279` | Frontend / Qt 6 GUI Development & Analysis Report Generation |

---

## ⚠️ 12. Limitations & Future Scope

### Current Limitations
- **Linux Exclusive:** Relies directly on `/proc` and POSIX signals, making it incompatible with Windows or macOS without platform abstraction.
- **Polling Interval:** Periodic sampling may miss sub-second micro-spikes in CPU or disk I/O.
- **Static Thresholds:** Bottleneck detection relies on fixed thresholds rather than predictive/adaptive modeling.
- **Permission Boundaries:** Process control (`Kill`/`Stop`) is restricted by Linux user privileges (`UID`/`EUID`).

### Future Improvements
- [ ] Add interactive zoom, pan, and time-range filtering to historical charts.
- [ ] Enhance error handling for transient `/proc/[pid]` entries that exit mid-read.
- [ ] Introduce automated unit and boundary testing (e.g., GoogleTest / Qt Test).
- [ ] Add desktop notifications and detailed root-cause explanations for bottlenecks.
- [ ] Abstract the OS monitoring layer to support cross-platform backends.

---

## 📚 13. References

1. **Linux Programmer's Manual:** [`proc(5)` — Process Information Pseudo-Filesystem](https://man7.org/linux/man-pages/man5/proc.5.html)
2. **Linux Programmer's Manual:** [`kill(2)` — Send a Signal to a Process](https://man7.org/linux/man-pages/man2/kill.2.html)
3. **Qt Documentation:** [Qt 6 Widgets & Qt Charts Reference](https://doc.qt.io/qt-6/)
4. **CMake Documentation:** [CMake Official Reference](https://cmake.org/documentation/)
5. **ISO C++ Standards:** [C++17 Language Specification](https://isocpp.org/)

---

<div align="center">

**Repository:** [github.com/shormi1mu/Operating-System-Lab-Project-](https://github.com/shormi1mu/Operating-System-Lab-Project-)

*Built with ❤️ for CSE-322 Operating System Lab — Metropolitan University*

</div>
