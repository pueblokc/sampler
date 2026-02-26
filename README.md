# sampler — Enhanced by KCCS

> Web companion dashboard for sampler terminal monitoring — canvas sparklines, gauges, bar charts with phosphor-green CRT aesthetic and WebSocket real-time updates.

![Dashboard](docs/screenshots/dashboard.png)

## What's New in This Fork

- **Web companion dashboard** — browser-based visualization of your sampler YAML config
- **Canvas sparklines, gauges & bar charts** — hardware-accelerated rendering with gradient fills
- **Phosphor-green CRT aesthetic** — dark theme with scan-line overlay and terminal vibes
- **WebSocket 2Hz broadcast** — sub-second latency real-time updates to any number of browsers
- **Demo mode with psutil** — starts instantly with CPU, memory, disk, network, and process widgets
- **Parses sampler YAML config** — reads your existing `sampler.yml`, no config changes needed
- **REST API** — `/api/widgets` and `/api/status` endpoints for programmatic access

## Quick Start

```bash
pip install fastapi uvicorn psutil pyyaml websockets
git clone https://github.com/pueblokc/sampler.git
cd sampler
python -m sampler_web.app
# Open http://localhost:8506
```

## Screenshots

| Screenshot | Description |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | Web companion dashboard — live system metrics with canvas widgets |

## Features

### Demo Mode (Zero Config)
Run without any config file and get a full system monitoring dashboard out of the box: CPU usage, memory, disk, per-core CPU, network KB/s, and top processes — all powered by psutil.

### Canvas Widgets
All charts are rendered with HTML5 Canvas for smooth, hardware-accelerated graphics:

| Widget Type | Description |
|---|---|
| **Sparkline** | Line chart with gradient fill and history buffer |
| **Run Chart** | Multi-series line chart with legend |
| **Gauge** | Arc gauge with needle and color thresholds |
| **Bar Chart** | Horizontal bars, auto-scaled |
| **Textbox** | Pre-formatted scrollable text output |
| **ASCII Box** | Large monospace ASCII art display |

### WebSocket Real-Time Updates
All connected browsers receive widget data at 2Hz via WebSocket broadcast. Multiple clients can watch the same dashboard simultaneously.

### Sampler YAML Compatibility
Point the app at your existing sampler config and it executes the same shell commands, rendering results in the browser instead of the terminal:

```bash
SAMPLER_CONFIG=myconfig.yml python -m sampler_web.app
```

### CRT Terminal Aesthetic
Phosphor-green color scheme with scan-line overlay, monospace fonts, and a retro terminal feel that matches sampler's terminal roots.

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Web dashboard UI |
| `GET` | `/api/widgets` | Current widget state (JSON) |
| `GET` | `/api/status` | Server status, demo mode flag, widget count |
| `WS` | `/ws` | Real-time widget data stream (2Hz) |

### Widget JSON Shape

```json
{
  "id": "w0",
  "type": "sparkline",
  "title": "CPU Usage %",
  "position": [[0, 0], [30, 8]],
  "items": [
    {
      "label": "cpu",
      "history": [12.4, 13.1, 14.0],
      "current": 14.0,
      "color": "#00ff88"
    }
  ],
  "min": 0,
  "max": 100
}
```

## Widget Support Matrix

| sampler type | Web type | Notes |
|---|---|---|
| `sparklines` | `sparkline` | Canvas line chart with gradient fill |
| `runcharts` | `runchart` | Multi-series canvas line chart + legend |
| `gauges` | `gauge` | Arc gauge with needle and color thresholds |
| `barcharts` | `barchart` | Horizontal bar chart, auto-scaled |
| `textboxes` | `textbox` | Pre-formatted scrollable text output |
| `asciiboxes` | `asciibox` | Large monospace ASCII art display |

## Demo Mode Widgets

| Widget | Type | Data Source |
|---|---|---|
| CPU Usage % | Sparkline | `psutil.cpu_percent()` |
| Memory Usage % | Sparkline | `psutil.virtual_memory().percent` |
| CPU Gauge | Gauge | `psutil.cpu_percent()` |
| Disk Usage % | Gauge | `psutil.disk_usage("/").percent` |
| Per-Core CPU % | Bar Chart | `psutil.cpu_percent(percpu=True)` |
| Network KB/s | Bar Chart | `psutil.net_io_counters()` |
| Top Processes | Textbox | `psutil.process_iter()` |
| System Info | Textbox | Platform + psutil metadata |

## Docker

```bash
docker build --tag sampler .
docker run --interactive --tty --volume $(pwd)/config.yml:/root/config.yml sampler --config /root/config.yml
```

---

<details>
<summary>Original Project README</summary>

# Sampler. Visualization for any shell command.

Sampler is a tool for shell commands execution, visualization and alerting. Configured with a simple YAML file.

![sampler](https://user-images.githubusercontent.com/6069066/56404396-70b14d00-6234-11e9-93cd-54461bf40c96.gif)

### Why do I need it?
One can sample any dynamic process right from the terminal — observe changes in the database, monitor MQ in-flight messages, trigger a deployment script and get notification when it's done.

If there is a way to get a metric using a shell command, then it can be visualized with Sampler momentarily.

### Installation

**macOS:** `brew install sampler`

**Linux:** Download from [releases](https://github.com/sqshq/sampler/releases/download/v1.1.0/sampler-1.1.0-linux-amd64)

**Windows:** `choco install sampler`

### Usage

1. Define your shell commands in a YAML configuration file
2. Run `sampler -c config.yml`
3. Adjust components size and location on UI

### Components

- **Runchart** — time-series line chart
- **Sparkline** — compact line chart
- **Barchart** — horizontal bar chart
- **Gauge** — arc gauge with min/max/current
- **Textbox** — formatted text output
- **Asciibox** — large ASCII art display

### Bells and Whistles

- **Triggers** — conditional alerts (terminal bell, sound, visual, custom script)
- **Interactive shell** — persistent sessions (databases, SSH, etc.)
- **Variables** — reusable config patterns
- **Color themes** — light and dark modes

### Real-world Recipes

Includes examples for MySQL, PostgreSQL, MongoDB, Neo4j, Kafka, Docker, SSH, and JMX.

For the full original documentation, visit [github.com/sqshq/sampler](https://github.com/sqshq/sampler).

</details>

---

Developed by **[KCCS](https://kccsonline.com)** — [kccsonline.com](https://kccsonline.com)
