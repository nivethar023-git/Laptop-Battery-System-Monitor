# 🔋 Laptop Battery & System Monitor

A simple Python script that uses the `psutil` library to read your laptop's hardware status and display it in a single line: battery percentage, power source, CPU usage, and RAM usage.

![Battery Status](images/battery-status.png)

## Features

- Shows the current battery percentage
- Detects whether the laptop is plugged in or running on battery
- Displays CPU usage
- Displays RAM usage
- Handles systems with no battery (desktops)

## Tech Stack

- Python 3
- [psutil](https://pypi.org/project/psutil/)

## Installation

```bash
git clone <your-repo-url>
cd laptop-battery-monitor
pip install psutil
```

## Usage

```bash
python battery_monitor.py
```

## Sample Output

```
Battery: 30% (On battery) | CPU: 4.9% | RAM: 81.7%
```

## How It Works

| Metric | psutil Function |
|---|---|
| Battery percentage | `psutil.sensors_battery().percent` |
| Plug status | `psutil.sensors_battery().power_plugged` |
| CPU usage | `psutil.cpu_percent(interval=1)` |
| RAM usage | `psutil.virtual_memory().percent` |

## Project Structure

```
laptop-battery-monitor/
├── battery_monitor.py
├── images/
│   └── battery-status.png
└── README.md
```

## Future Improvements

- Low-battery alert notification
- Continuous live monitoring mode
- Disk and temperature stats

## Author

**Nivetha**
BE AI & ML, VSB College of Engineering and Technical Campus
