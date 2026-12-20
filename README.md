# 📱 Vivo Y15s Termux Lab & Automation Scripts

Hey, I'm **Gourav**—a first-year BCA student tinkering with Linux, Termux, C, Python, and hardware automation. 

Instead of letting an old **Vivo Y15s** (3GB RAM, broken screen) collect dust, I stripped out its bloatware and turned it into a headless pocket Linux box to learn how systems, networks, and code actually work under the hood.

---

### 🛠️ The Hardware & Setup (Phase 1)
* **Device:** Vivo Y15s (3GB RAM / 32GB Storage — headless/no display)
* **Debloating & RAM Optimization:** Removed system bloat and restricted background services via **ADB**, **Shizuku**, and **AppOps**, freeing up ~1.8GB of idle RAM.
* **FOSS Stack:** Swapped heavy stock apps for lightweight open-source alternatives.
* **Headless Remote Control:** Configured **Termux** + **SSH** (and `scrcpy` over ADB) to control the phone remotely from my Windows PC.

---

### 🐍 Termux Python Automation (Phase 2)
Started from scratch with `cd`, `pwd`, and `ls`—using AI as a tutor to understand concepts, then breaking and fixing the scripts myself.

#### Requirements
```bash
pkg install python termux-api
termux-setup-storage
```

#### Scripts Built
1. **`storage.py`** — Checks total, used, and free phone storage using `df` and Termux.
   * Run: `python storage.py`
2. **`battery.py`** — Monitors battery percentage, health, status, and temperature via `termux-battery-status` with low-battery warnings.
   * Run: `python battery.py`
3. **`wifi_info.py`** — Pulls SSID, IP, and signal strength (dBm) via `termux-wifi-connectioninfo`, rates the connection, and pushes a status notification.
   * Run: `python wifi_info.py`
4. **`clipboard.py`** — Logs clipboard text with timestamps to `clipboard_history.txt`, ignores empty clips, sends preview notifications, and speaks out loud if you copy `"bruh"`.
   * Run: `python clipboard.py` | View logs: `cat clipboard_history.txt`

---

### 🚀 What I'm Working on Next (Phase 3)
* [ ] Re-documenting my exact ADB debloat list & headless Termux SSH setup so I never lose the workflow again.
* [ ] Learning **C** (currently mastering loops & conditionals) and building CLI mini-projects in VS Code.
* [ ] Exploring **Tailscale** for remote SSH access outside local Wi-Fi, plus virtual microcontrollers (**Wokwi** / **ESP32**).
