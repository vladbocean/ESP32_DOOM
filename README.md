ESP32 (WROOM-32) example project

This workspace contains a minimal ESP-IDF project skeleton for an `ESP32-WROOM-32` module.

Quick notes
- Directory: `d:\STM32\STM32_DOOM\esp32_project`
- Example: `main/main.c` toggles GPIO2 (on most devkits this is the on-board LED).

Do you want me to download and install the full ESP-IDF and prebuilt toolchain into this workspace now? The recommended option is ESP-IDF (native SDK). Typical download size is ~300-900 MB depending on chosen toolchain and components.

If you prefer a different workflow, choose one and tell me:
- `ESP-IDF` (recommended)
- `Arduino` core for ESP32
- `PlatformIO` (VS Code integration)

Windows build/flash quick commands (when ESP-IDF is installed)

PowerShell example (once `idf.py` is ready):

```powershell
# Set IDF_PATH to your esp-idf location (example)
$Env:IDF_PATH = "C:\path\to\esp-idf"
python -m pip install -r $Env:IDF_PATH\requirements.txt
# set the target (esp32)
idf.py set-target esp32
# configure
idf.py menuconfig
# build
idf.py build
# flash (replace COM3 with your port)
idf.py -p COM3 flash monitor
```

Drivers: on Windows you may need CP210x or CH34x USB-serial drivers depending on your board's USB-to-UART chip.

Next steps I can take for you:
- Download and install ESP-IDF + prebuilt toolchain into `d:\STM32\STM32_DOOM\esp32_project\tools` (requires ~300-900 MB).
- Or configure PlatformIO/Arduino project files instead.

Tell me which option you prefer and whether to proceed with downloading ESP-IDF now.
"# ESP32_DOOM" 
