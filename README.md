# PortBridge

A lightweight cross-platform tool for TCP port forwarding, USB/VISA-to-TCP bridging, and reverse TCP tunneling.

## Current baseline

This repository was extracted from `yunfei00/instrument-automation-platform`.

Implemented now:
- TCP -> TCP raw byte forwarding
- USB/VISA -> TCP SCPI bridge
- Single-client exclusive sessions
- Connection test (`*IDN?`)
- VISA resource discovery
- RX/TX statistics and connection duration
- Modern PySide6 GUI
- Legacy Tkinter GUI for older Windows instrument PCs

Planned:
- Reverse TCP tunnel
- Headless CLI for Windows/Linux
- Serial/TCP adapters

## Development with uv

Use [uv](https://docs.astral.sh/uv/) on a supported development machine.
Python 3.12 is the default for modern development; the core and legacy
Tkinter frontend retain Python 3.8 compatibility.

```powershell
uv python install 3.12
uv sync --locked --extra gui --extra visa-py
uv run --locked --extra gui --extra visa-py port-bridge
```

For NI-VISA or Keysight VISA, use `--extra gui --extra visa` instead.
The native VISA driver must be installed separately. The optional `visa-py`
extra adds PyVISA-py and PyUSB; select `@py` in the VISA Backend field.
USB communication still requires a compatible system USB driver/libusb.
TCP forwarding alone requires no third-party runtime library.

Legacy Tkinter UI on a modern development machine:

```powershell
uv sync --locked --extra visa
uv run --locked --extra visa python -m port_bridge.legacy
```

Tkinter is part of the Python distribution (some Linux distributions require
a separate OS package). For Windows 7/older instrument PCs use the legacy
executable built on a supported Windows host; modern uv/PySide6 are not
supported on Windows 7.

### Tests and dependency maintenance

```powershell
uv sync --locked
uv run --locked pytest -q
uv run --locked pytest --cov=port_bridge
uv run --locked ruff check src tests
uv tree
```

Ruff is provided for incremental cleanup; existing lint findings are not
a CI gate. Update dependencies intentionally with `uv lock --upgrade` and
commit the resulting `uv.lock`. Do not commit virtual environments.

### Windows packaging

On modern Windows, with uv installed:

```powershell
# Modern PySide6 build (Python 3.12)
powershell -ExecutionPolicy Bypass -File packaging/build_windows.ps1

# Legacy Tkinter build (Python 3.8.10, 64-bit)
# requires a local Python 3.8.10 x64 installation including Tkinter
powershell -ExecutionPolicy Bypass -File packaging/build_fsw_legacy.ps1
```

The scripts create separate project environments and install from the lockfile.
The legacy Python/driver/OS combination must be verified on actual instrument
hardware. The existing pinned requirements files are retained for historical
pip-based build compatibility; uv groups are the primary build configuration.

## Notes

The VISA bridge is a SCPI message bridge, not USB-over-IP. TCP requests are newline-framed; query responses use raw VISA reads so binary IEEE 488.2 blocks can be returned unchanged.
