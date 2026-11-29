The ROG Zephyrus Duo GX651AR reports WMI event 0x5e when the
keyboard is attached or detached. The generic ASUS WMI keymap
maps this event to KEY_WLAN.

Add a model-specific quirk to ignore only event 0x5e on the
GX651AR, preserving existing handling of events 0x5d and 0x5f
and leaving other ASUS models unchanged.

Tested with AI on ASUS ROG Zephyrus Duo GX651AR running Fedora 44 kernel
7.2.11-200.fc44.x86_64, using a temporary module built from the
v7.2.11 driver source with the KEYBOARD_KEY_5e udev override
disabled. Keyboard detachment, reattachment, and typing continued
to work. Wi-Fi remained enabled, and evtest no longer reported
scan code 0x5e.

Found that the firmware does two things when the keyboard is attached and detached one is to enable and disable the second display and the second is for orientation prompt.

As I use Fedora 44 KDE Plasma I and other ASUS dual screen laptop users choose to disable the orientation prompt as the kde interface can already control orientation automatically.

Upstream info:
Sent in 10/28/26

Main Linux Kernel:  https://patchwork.kernel.org/series/1195095/
it never got a reply so I made V2
https://lore.kernel.org/platform-driver-x86/20261128221454.6749-1-cymirk874@gmail.com/T/
