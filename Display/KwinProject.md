## Project to set up orientation clarification for KWIN

no modes enable screen mirroring
 
Five Screen Modes

Keyboard is detached for dual screen modes

Second screen turns on automatically when keyboard is detached

Laptop, Dual, Tent, Sharing, Book modes

# Laptop mode
Single screen - Keyboard attached - Don't see the need for auto rotation here but it already works so leave it alone.

 
# Dual Screen Mode
Standard Dual Screens One above the other - Check mouse transfer. Orientation is perfect leave it alone.

# Tent Mode
Dual Screen A-Frame - The primary display is flipped away from the user into an A-Frame with hinge sensors around 200. In this mode the secondary screen remains in front of user while the primary screen will need to flip orientation by 180 degrees.

# Sharing mode
Both screens lay down flat - will also need flipped like tent mode. This will need to check that the screens are both flat.
this might need hinge at 180 as well as another sensor to know the base is laying flat. or else it might flip screen when on dual screen.

# Book Mode
Dual screen screens are side by side. This can be done two ways. Both clockwise 90 degrees and counter clockwise 90 degrees from standard position.
with book mode the accelerometer that detects orientation can use that orientation on both screens in this mode 


# id each screen
# check mouse transfer with each orientation 

On default settings, Windows still treats the two screens as stacked vertically (top and bottom), 
so, you move the mouse off the top or bottom edge of your screen—specifically pushing the cursor up past the top edge of the main (top) display to cross over onto the second screen.


# current my build does not move the start menu.
not looked into setting for this to even know if its related.

On default Windows 11 settings, the Start button appears on the taskbar at the bottom of both displays
meaning it stays at the bottom-center of your primary screen and also shows up at the bottom-center of the second screen.
Because Windows 11 enables "Show my taskbar on all displays" out of the box, both screens get their own taskbar with a Start icon.





# hardware id code




QStringList findHingeSensors()
{
    QStringList found;

    // Intel / IIO: find an angular channel labelled "hinge"
    QDir iio("/sys/bus/iio/devices");

    for (const QFileInfo &dev :
         iio.entryInfoList({"iio:device*"}, QDir::Dirs | QDir::NoDotAndDotDot)) {

        QDir device(dev.filePath());

        for (const QFileInfo &label :
             device.entryInfoList({"in_angl*_label"}, QDir::Files)) {

            QFile file(label.filePath());

            if (!file.open(QIODevice::ReadOnly))
                continue;

            if (file.readAll().trimmed() != "hinge")
                continue;

            QString raw = label.filePath();
            raw.chop(QStringLiteral("_label").size());
            raw += "_raw";

            if (QFileInfo::exists(raw))
                found << "Intel/IIO: " + raw;
        }
    }

    // AMD / SFH: find the hinge_angle sysfs attribute
    QDir amd("/sys/bus/pci/drivers/pcie_mp2_amd");

    for (const QFileInfo &dev :
         amd.entryInfoList(QDir::Dirs | QDir::NoDotAndDotDot)) {

        QString angle = dev.filePath() + "/hinge_angle";

        if (QFileInfo::exists(angle))
            found << "AMD/SFH: " + angle;
    }

    return found;
}





# General Hardware identification 

1. Accelerometer
There is a standardized hardware identifier in the HID Sensor specification:
Identifier	Value
Sensor type	3D Accelerometer
HID Usage Page	0x20
HID Usage ID	0x73
Combined Usage	0x200073

Linux also has a standardized IIO interface for identifying an accelerometer through its exposed X/Y/Z acceleration channels. 



2. Hinge-angle sensor
There is also a standardized HID identifier specifically for this sensor.

The USB-IF approved HID Usage Table Review Request 92, titled Hinge Angle Sensor.
Identifier	Value
Sensor type	Other: Hinge Angle
HID Usage Page	0x20
HID Usage ID	0xE4
Data field	Hinge Angle (0x05E1)


Linux also supports an Intel-specific implementation that exposes the hinge sensor through IIO, including a channel label of hinge.





Quick LLM code that needs to be checked manually don't even think it knew the plan...


import fcntl
import glob
import json
import math
import os
import shutil
import struct
import subprocess


def read_file(path):
    try:
        with open(path, "r") as f:
            return f.read().strip()
    except Exception:
        return None


def get_display_rotations():
    print("=== 1. DISPLAY ROTATIONS ===")
    if shutil.which("kscreen-doctor"):
        res = subprocess.run(["kscreen-doctor", "-j"], capture_output=True, text=True)
        if res.returncode == 0 and res.stdout.strip():
            data = json.loads(res.stdout)
            rot_map = {1: "0° (Normal)", 2: "90° (Left)", 4: "180° (Inverted/Tent)", 8: "270° (Right)"}
            for out in data.get("outputs", []):
                if out.get("enabled"):
                    name = out.get("name", "Unknown")
                    rot = rot_map.get(out.get("rotation", 1), f"Raw({out.get('rotation')})")
                    pos = out.get("pos", {})
                    print(f"{name:<12} : {rot:<22} | Pos: ({pos.get('x')}, {pos.get('y')})")
            return

    for cmd in ("wlr-randr", "xrandr"):
        if shutil.which(cmd):
            res = subprocess.run([cmd], capture_output=True, text=True)
            for line in res.stdout.splitlines():
                if " connected" in line or line.startswith(("eDP", "DP-")):
                    print(line.strip())
            return


def check_tablet_mode_switches():
    print("\n=== 2. KERNEL TABLET / TENT SWITCHES (EV_SW) ===")
    # EVIOCGSW(len) ioctl: reads current state of all switches on an input device
    EVIOCGSW = 0x8008451B  # _IOR('E', 0x1b, 8 bytes)
    SW_TABLET_MODE = 0x01  # Bit 1 = SW_TABLET_MODE

    found_switch = False
    for ev_path in sorted(glob.glob("/dev/input/event*")):
        ev_name = os.path.basename(ev_path)
        sys_name = read_file(f"/sys/class/input/{ev_name}/device/name") or "Unknown"
        sw_caps = read_file(f"/sys/class/input/{ev_name}/device/capabilities/sw")

        # Check if device supports SW_TABLET_MODE (bit 1 -> mask 0x2)
        if sw_caps:
            try:
                caps_int = int(sw_caps.split()[-1], 16)
                if caps_int & (1 << SW_TABLET_MODE):
                    found_switch = True
                    try:
                        with open(ev_path, "rb") as f:
                            buf = fcntl.ioctl(f, EVIOCGSW, b"\x00" * 8)
                            sw_state = struct.unpack("Q", buf)[0]
                            is_tent = bool(sw_state & (1 << SW_TABLET_MODE))
                            status = "TENT / TABLET MODE (1)" if is_tent else "Laptop Mode (0)"
                            print(f"{ev_path} [{sys_name}] : {status}")
                    except PermissionError:
                        print(f"{ev_path} [{sys_name}] : Supports SW_TABLET_MODE (run with sudo to read live state)")
            except ValueError:
                pass

    if not found_switch:
        print("No input device exposing SW_TABLET_MODE found.")


def check_single_accelerometer():
    print("\n=== 3. SINGLE ACCELEROMETER ORIENTATION ===")
    for dev in sorted(glob.glob("/sys/bus/iio/devices/iio:device*")):
        name = read_file(os.path.join(dev, "name")) or "unknown"
        x_raw = read_file(os.path.join(dev, "in_accel_x_raw"))
        y_raw = read_file(os.path.join(dev, "in_accel_y_raw"))
        z_raw = read_file(os.path.join(dev, "in_accel_z_raw"))

        if x_raw and y_raw and z_raw:
            scale = float(read_file(os.path.join(dev, "in_accel_scale")) or 1.0)
            x = float(x_raw) * scale
            y = float(y_raw) * scale
            z = float(z_raw) * scale
            mag = math.sqrt(x*x + y*y + z*z)

            # Calculate tilt angle from vertical (Y-axis is typically vertical along screen height)
            pitch_deg = round(math.degrees(math.atan2(z, -y)), 1) if mag > 0 else 0.0

            print(f"Sensor ({name}) : X={x:.2f}, Y={y:.2f}, Z={z:.2f} m/s²")
            print(f"Screen Tilt Angle  : {pitch_deg}° (0° = upright, <0° = tilted back, ±180° = upside down)")

            # In Tent Mode, the lid is pitched forward/downward or inverted compared to normal clamshell
            if y > 5.0:
                print("Physical Posture   : UPSIDE DOWN / INVERTED (Tent Screen Side)")
            elif abs(pitch_deg) > 100:
                print("Physical Posture   : FOLDED PAST 180° (Tent / Tablet Range)")
            else:
                print("Physical Posture   : Upright / Normal Clamshell Tilt")


if __name__ == "__main__":
    get_display_rotations()
    check_tablet_mode_switches()
    check_single_accelerometer()
