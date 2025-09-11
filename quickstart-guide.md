# ARM Automotive Kit - Zephyr Actuation Module Quickstart Guide

This guide provides step-by-step instructions for setting up, building, and running the ARM Automotive Kit Zephyr-based actuation module project.

## Prerequisites

### System Requirements
- **Operating System**: Linux (Ubuntu 20.04+ recommended)
- **Memory**: Minimum 8GB RAM (16GB recommended)
- **Storage**: At least 10GB free space
- **Python**: 3.8 or later

### Required System Packages

Install all required system dependencies:

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y \
    cmake \
    ninja-build \
    python3 \
    python3-pip \
    python3-venv \
    git \
    wget \
    build-essential \
    device-tree-compiler \
    minicom \
    screen
```

## Environment Setup

### 1. Python Virtual Environment

Create and activate a Python virtual environment to avoid conflicts:

```bash
# Create virtual environment
python3 -m venv ~/zephyr-env

# Activate virtual environment (run this every time you work on the project)
source ~/zephyr-env/bin/activate

# Install West (Zephyr's meta-tool)
pip install west
```

### 2. Zephyr SDK Installation

The Zephyr SDK provides the ARM cross-compilation toolchain required for this project:

```bash
# Download and install Zephyr SDK
cd ~
wget https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.16.5-1/zephyr-sdk-0.16.5-1_linux-x86_64.tar.xz
tar xvf zephyr-sdk-0.16.5-1_linux-x86_64.tar.xz
cd zephyr-sdk-0.16.5-1
./setup.sh
```

### 3. Environment Variables

Set up required environment variables:

```bash
# Set environment variables for current session
export ZEPHYR_TOOLCHAIN_VARIANT=zephyr
export ZEPHYR_SDK_INSTALL_DIR=~/zephyr-sdk-0.16.5-1

# Add to ~/.bashrc for persistence (recommended)
echo 'export ZEPHYR_TOOLCHAIN_VARIANT=zephyr' >> ~/.bashrc
echo 'export ZEPHYR_SDK_INSTALL_DIR=~/zephyr-sdk-0.16.5-1' >> ~/.bashrc
source ~/.bashrc
```

### 4. Clone Project and Initialize

```bash
# Clone the repository with submodules
git clone --recursive https://github.com/oguzkaganozt/actuation_porting.git
cd actuation_porting

# If already cloned without submodules:
# git submodule update --init --recursive

# Install Python dependencies
source ~/zephyr-env/bin/activate  # Ensure virtual environment is active
pip install -r zephyr/scripts/requirements.txt

# Initialize West workspace
west init -l actuation_module
west update

# Set up Zephyr environment
source zephyr/zephyr-env.sh
```

## Build Instructions

### Quick Build (Default Configuration)

Build for the default target (ARM FVP):

```bash
# Ensure virtual environment is activated
source ~/zephyr-env/bin/activate

# Build using the provided script
./build.sh
```

### Target-Specific Builds

The project supports three main targets:

```bash
# 1. ARM FVP (Fixed Virtual Platform) - Default
./build.sh -t fvp_baser_aemv8r_smp

# 2. NXP Evaluation Board
./build.sh -t s32z270dc2_rtu0_r52

# 3. ARM Automotive Kit (recommended for hardware)
./build.sh -t s32z270dc2_rtu0_r52@D
```

### Test Builds

Build test applications for development and debugging:

```bash
# Unit test program
./build.sh --unit-test

# DDS publisher test
./build.sh --dds-publisher

# DDS subscriber test
./build.sh --dds-subscriber
```

### Clean Build

Remove all build artifacts:

```bash
./build.sh -c
```

### Build Artifacts

After successful build, artifacts are located in:
```
build/
├── actuation_module/
│   └── zephyr/
│       ├── zephyr.elf        # Main executable
│       ├── zephyr.bin        # Binary image for flashing
│       ├── zephyr.hex        # Intel HEX format
│       └── zephyr.map        # Memory map
└── cyclonedx_host/           # CycloneDDS host tools
```

## Hardware Flashing

### ARM Automotive Kit Connection

1. **Physical Connections**:
   ```
   ARM Automotive Kit → Host PC
   ├── USB-C (Power + Debug)    → USB port
   ├── Ethernet (Optional)      → Network switch/router
   └── UART Console             → USB-to-Serial adapter
   ```

2. **UART Console Connection**:
   - **UART Port**: UART9 (configured in device tree)
   - **Baud Rate**: 115200
   - **Data Bits**: 8
   - **Stop Bits**: 1
   - **Parity**: None
   - **Flow Control**: None

### Flashing Methods

#### Method 1: Using West with NXP S32 Debug Probe (Recommended)

For ARM Automotive Kit with NXP S32Z270, you need to use the NXP S32 debugger:

```bash
# Flash the built firmware using west debug (west flash is not supported)
west debug --s32ds-path=/usr/local/NXP/S32DS.3.6.2 -d build/actuation_module --tool-opt='--batch'
```

**Prerequisites for NXP S32 Flashing:**
- Install NXP S32 Design Studio (typically in `/usr/local/NXP/S32DS.3.6.2`)
- Connect NXP S32 Debug Probe to the ARM Automotive Kit
- Ensure debug probe drivers are installed

#### Method 2: Manual Flashing

Alternative methods for specific scenarios:

```bash
# Using S32 Design Studio GUI (if preferred)
# 1. Open S32 Design Studio
# 2. Import project and configure debug probe
# 3. Flash using IDE interface

```

### Flashing Troubleshooting

| Issue | Solution |
|-------|----------|
| `s32ds.sh not found` | Install S32 Design Studio or update `--s32ds-path` parameter |
| `runner nxp_s32dbg does not support command flash` | Use `west debug` instead of `west flash` for this target |
| Permission issues | Add user to dialout group: `sudo usermod -a -G dialout $USER` |
| Debug probe not detected | Check USB connections and install S32 debug probe drivers |
| Flash verification failed | Ensure target is in programming mode and debug probe is connected |

## Serial Console Monitoring

### Using Minicom

```bash
# Install minicom (if not already installed)
sudo apt install minicom

# Configure and connect (replace /dev/ttyUSB0 with your device)
sudo minicom -s  # Configure once: Serial port setup → /dev/ttyUSB0, 115200 8N1
minicom -D /dev/ttyUSB0 -b 115200

# Or direct connection with logging
minicom -D /dev/ttyUSB0 -b 115200 -C boot_log.txt
```

### Using Screen

```bash
# Connect to serial console
screen /dev/ttyUSB0 115200

# With logging
script -c "screen /dev/ttyUSB0 115200" boot_session.log

# Exit screen: Ctrl+A, then K, then Y
```

### Finding Serial Device

```bash
# List available serial devices
ls -la /dev/tty*

# Monitor device connections (run before connecting hardware)
dmesg -w | grep tty

# Check USB devices
lsusb
```

### Serial Console Troubleshooting

| Issue | Solution |
|-------|----------|
| No output | Check baud rate (115200), device path, and connections |
| Garbled text | Verify baud rate and UART configuration |
| Permission denied | Add user to dialout group: `sudo usermod -a -G dialout $USER` |
| Device not found | Check `dmesg` output and USB connections |
| Intermittent connection | Check USB cable and power supply |

### Development Workflow

1. **Setup**: Activate virtual environment and set up serial monitoring
2. **Build**: Make code changes and rebuild with `./build.sh`
3. **Flash**: Deploy to hardware with `west debug`
4. **Monitor**: Watch boot process and application logs via serial console
5. **Debug**: Use GDB (`west debug`) or log analysis for troubleshooting
6. **Iterate**: Repeat the cycle for development

### Quick Reference Commands

```bash
# Daily workflow commands
source ~/zephyr-env/bin/activate    # Activate environment
./build.sh -t s32z270dc2_rtu0_r52@D # Build for ARM Automotive Kit

# Flash to hardware (adjust S32DS path as needed)
west debug --s32ds-path=/usr/local/NXP/S32DS.3.6.2 -d build/actuation_module

minicom -D /dev/ttyUSB0 -b 115200   # Monitor serial console
```

---

## Advanced Usage

### Using Custom ELF Files

If you need to flash a custom ELF file (e.g., from a different build or location), you can specify it explicitly:

```bash
# Flash custom ELF file with batch mode
west debug --s32ds-path=/usr/local/NXP/S32DS.3.6.2 \
           --elf-file /path/to/your/zephyr.elf \
           --tool-opt='--batch'

# Flash custom ELF file with interactive debugging
west debug --s32ds-path=/usr/local/NXP/S32DS.3.6.2 \
           --elf-file /path/to/your/zephyr.elf
```

**Note**: The `--tool-opt='--batch'` option runs the flash operation without starting an interactive debugging session.

