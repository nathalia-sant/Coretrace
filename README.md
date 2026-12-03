<h1 align="center">CoreTrace</h1>

<p align="center">
  <strong>System diagnostics you can trust.</strong><br>
  <sub>A diagnostics tool for people who want to know what their computer is actually doing.</sub>
</p>

<br>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-blue" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/platform-Linux-lightgrey" alt="Platform: Linux">
</p>

---

CoreTrace keeps an eye on your system's resources, notices when something looks wrong and tells you what it found. When it reaches a conclusion, it shows you the measurements behind it. When the data isn't enough to say anything, it says so.

It runs entirely on your machine. There's no account, no server and no telemetry.

> [!NOTE]
> CoreTrace is in early development. Linux (Ubuntu) is supported first, and Windows support is planned.

## Highlights

- Live view of CPU, memory, disks, processes and network activity
- Diagnostic rules that look at trends over time instead of reacting to a single spike
- Investigations that start from a symptom, such as a slow computer, and work back to likely causes
- Reports with findings, evidence and suggested next steps
- Configurable thresholds for every rule

## Installation

CoreTrace requires Python 3.11 or later.

```bash
git clone https://github.com/nathalia-sant/Coretrace.git
cd Coretrace
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
```

## Usage

Start the desktop app:

```bash
coretrace
```

The dashboard opens with a live overview of your system. Findings appear as soon as there is enough data to support them.

## How it works

CoreTrace is split into three independent parts. **Collectors** read data from the operating system, the **diagnostic engine** runs a set of rules over that data, and the **interface** presents the results. Because rules never touch the system directly, each one can be tested with fixed sample data.

Every finding is labeled with one of four severities:

| Severity | Meaning |
| --- | --- |
| `NORMAL` | Nothing unusual was detected. |
| `ATTENTION` | Something is outside the expected range and worth watching. |
| `CRITICAL` | Something is likely affecting the system right now. |
| `INCONCLUSIVE` | There isn't enough reliable data to decide. |

## Roadmap

- [ ] Core models and Linux data collection
- [ ] Diagnostic engine and first rule set
- [ ] Desktop interface
- [ ] Investigations and reports
- [ ] Windows support

## Contributing

Bug reports and suggestions are welcome. Please [open an issue](https://github.com/nathalia-sant/Coretrace/issues) before starting work on a larger change, so we can talk it through first.

## License

CoreTrace is released under the [MIT License](LICENSE).
