
# 🐍 Standalone Python 3.11 + PyQt6 on Ubuntu 20.04

These steps install a self-contained Python 3.11 build with **PyQt6** (and bundled Qt 6),
without touching the system Python or using Conda.

---

## 1. Install build dependencies

```bash
sudo apt update
sudo apt install -y build-essential     zlib1g-dev libffi-dev libssl-dev libsqlite3-dev     libbz2-dev libreadline-dev libncurses5-dev libgdbm-dev     liblzma-dev tk-dev libuuid1 uuid-dev wget
```

---

## 2. Build and install Python 3.11 locally

```bash
mkdir -p $HOME/opt/python311
cd /tmp
wget https://www.python.org/ftp/python/3.11.9/Python-3.11.9.tgz
tar -xf Python-3.11.9.tgz
cd Python-3.11.9
./configure --prefix=$HOME/opt/python311 --enable-optimizations --with-ensurepip=install
make -j$(nproc)
make install
```

Check it:

```bash
$HOME/opt/python311/bin/python3.11 -V
# → Python 3.11.9
```

---

## 3. Install PyQt6 (with bundled Qt 6)

Upgrade tools and install:

```bash
$HOME/opt/python311/bin/pip3.11 install --upgrade pip setuptools wheel packaging
$HOME/opt/python311/bin/pip3.11 install --only-binary=:all: PyQt6
```

This pulls:
- **PyQt6** (Python bindings)
- **PyQt6-Qt6** (Qt 6 runtime libraries)
- **PyQt6-sip** (SIP runtime)

All installed inside `$HOME/opt/python311`.

If binary wheels are not found, download them manually:
```bash
pip download PyQt6
$HOME/opt/python311/bin/pip3.11 install ./PyQt6*.whl
```

---

## 4. Fix missing X11 runtime libraries

If you get an error like  
> Could not load the Qt platform plugin "xcb"

install these system libs:

```bash
sudo apt install -y libxcb-cursor0 libxkbcommon-x11-0 libxcb-xinerama0     libx11-xcb1 libglu1-mesa libxrender1 libxi6 libsm6 libxext6
```

Then retry your PyQt6 program.

---

## 5. Test the installation

### Minimal import test
```bash
$HOME/opt/python311/bin/python3.11 -c "import PyQt6; print('PyQt6 OK')"
```

### Check Qt runtime version
```bash
$HOME/opt/python311/bin/python3.11 - <<'EOF'
from PyQt6.QtCore import QT_VERSION_STR, QLibraryInfo
print("Qt version:", QT_VERSION_STR)
print("Qt Libraries Path:", QLibraryInfo.path(QLibraryInfo.LibraryPath.LibrariesPath))
EOF
```

### GUI test
Save as `test_qt6.py`:
```python
from PyQt6.QtWidgets import QApplication, QLabel
from PyQt6.QtCore import Qt
import sys

app = QApplication(sys.argv)
label = QLabel("✅ PyQt6 + Qt6 are working!")
label.setAlignment(Qt.AlignmentFlag.AlignCenter)
label.resize(400, 200)
label.show()
app.exec()
```

Run it:
```bash
$HOME/opt/python311/bin/python3.11 test_qt6.py
```

You should see a small window.

---

## 6. (Optional) Add Python to PATH

```bash
echo 'export PATH=$HOME/opt/python311/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

Then you can use:
```bash
python3.11
pip3.11
```

---

## 7. Run in headless mode (optional)

If you are on a remote or headless system with no X11 display, you can run offscreen:

```bash
QT_QPA_PLATFORM=offscreen python3.11 test_qt6.py
```

---

## 8. Verify Qt platform plugin

After fixing the X11 libs, check what Qt uses:

```bash
$HOME/opt/python311/bin/python3.11 - <<'EOF'
from PyQt6.QtGui import QGuiApplication
app = QGuiApplication([])
print("Platform plugin in use:", app.platformName())
EOF
```

Expected output:
```
Platform plugin in use: xcb
```

---

## ✅ Summary

- Standalone Python 3.11 installed under `$HOME/opt/python311`
- PyQt6 + Qt6 fully functional, no system Qt dependency
- Minimal required system libs: `libxcb-cursor0`, `libxkbcommon-x11-0`, `libxcb-xinerama0`
- GUI verified with `test_qt6.py`
- Optional headless/offscreen mode supported

---

© 2025 — Standalone PyQt6 Installation Guide