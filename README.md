# JXE Glory

Free Fire BR rank glory automation panel built with Python and aiohttp.

## Requirements

- Python 3.10+ (3.12 recommended; Termux ships 3.14)
- No database: accounts, teams, tokens and settings are JSON files next to the code

## Quick start (any platform)

1. Install the dependencies (commands below).
2. Run `python3 app.py`.
3. Open <http://localhost:25573> in a browser.

The server listens on port `25573` by default. Set `PORT` to use another port.

---

## Android / Termux (phone)

Fresh install, copy-paste one by one:

```bash
pkg update -y && pkg upgrade -y
pkg install -y python clang
```

If the project is on shared storage (`/sdcard` or `/storage/emulated/0`), grant access once:

```bash
termux-setup-storage
```

Then install and start:

```bash
cd /storage/emulated/0/Alarms/xirus
python3 -m pip install --upgrade pip
pip install -r requirements.txt
bash build_udp_fast.sh          # optional: native UDP speed-up
python3 app.py                 # or: PORT=8080 python3 app.py
```

Open <http://localhost:25573> in the phone browser.

Termux notes:

- `uvloop` does not build on Android and is not required; the app falls back to asyncio's default loop.
- The multi-process squad pool is disabled automatically on Android (POSIX semaphores are unreliable). Everything runs in one asyncio process. `FORCE_SQUAD_POOL=1` tries the pool anyway.
- Scripts on `/storage` cannot be executed directly (`Permission denied`). Always run them as `bash script.sh`.
- Native libraries cannot be loaded from `/storage`, so `build_udp_fast.sh` installs `_udp_fast` into the Python user site-packages instead.
- If Garena rate-limits your carrier IPv4, the app tries IPv6 automatically. Force a family with `GUEST_GEN_IP_FAMILY=4` or `6`, or add proxies to `guest_proxies.json`.

---

## Linux PC / VPS (Ubuntu / Debian)

Fresh install:

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv build-essential git
```

Then:

```bash
cd /path/to/xirus
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install uvloop      # optional, faster event loop on Linux
gcc -O3 -shared -fPIC $(python3-config --includes) _udp_fast.c -lm -o "_udp_fast$(python3-config --extension-suffix)"   # optional
python3 app.py
```

Other distros:

```bash
# Fedora
sudo dnf install -y python3 python3-pip gcc

# Arch
sudo pacman -S --needed python python-pip gcc
```

Run it in the background on a VPS:

```bash
nohup python3 app.py > stormy.log 2>&1 &
```

Access the panel at `http://<server-ip>:25573`.

---

## Windows PC (PowerShell)

Install Python first:

```powershell
winget install -e --id Python.Python.3.12
```

Or install from <https://www.python.org/downloads/> and tick **Add python.exe to PATH**.

Then:

```powershell
cd C:\path\to\xirus
py -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

If PowerShell blocks the virtualenv activation:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Windows notes:

- `uvloop` is not supported on Windows; the app uses asyncio's default loop.
- `_udp_fast` is optional and needs the MSVC Build Tools to compile. Skip it; the pure-Python fallback is automatic.

---

## Docker (Render / Railway / any server)

```bash
docker build -t stormyfx .
docker run --rm -p 25573:25573 stormyfx
```

The `Dockerfile` installs all dependencies (including `uvloop`) and compiles `_udp_fast`.
On Render/Railway just point the service at the repository; the Dockerfile is detected automatically.

---

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `25573` | Web server port |
| `DEFAULT_USERNAME` | `STORMY FX` | Owner name shown in the panel |
| `DEFAULT_BIO_PREFIX` | rainbow `STORMY FX` bio | In-game bio text (`[RRGGBB]` colour codes) |
| `GUEST_GEN_PROXIES` | unset | Comma-separated guest-generation proxies (`ip:port` or `ip:port:user:pass`) |
| `GUEST_GEN_IP_FAMILY` | `auto` | `4` or `6` to force IPv4/IPv6 for guest creation |
| `DISABLE_SQUAD_POOL` | `0` | `1` runs everything in one asyncio process |
| `SQUAD_WORKERS` | auto | Number of squad worker processes |
| `MAX_CONCURRENT_GUILDS` | `5` | Guild queue concurrency |

Guest proxies can also be listed in `guest_proxies.json`:

```json
["1.2.3.4:8080", "5.6.7.8:3128:user:pass"]
```

Regenerate working free proxies with `python3 refresh_proxies.py`.

---

## Public API

The panel exposes two unauthenticated JSON endpoints:

```text
POST /api/v1/launch
GET  /api/v1/info
```

Launch body:

```json
{"guild_id":"1234567890","count":4,"region":"IND"}
```

Runtime JSON files contain local accounts, devices, tokens, and state. They
are intentionally ignored and must be supplied or generated on the host.
