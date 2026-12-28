# Fix light three-finger swipes (ThinkPad T14 Gen 2a)

**Problem:** quick, light three-finger swipes do nothing, but slower or firmer ones work.

**Cause:** on Synaptics PS/2 touchpads, libinput can ignore three-finger movement for the first 180 ms while it checks for a tap. Light swipes can end before that.

## Fix

1. Open the override file:

   ```bash
   sudo mkdir -p /etc/libinput && sudo nano /etc/libinput/local-overrides.quirks
   ```

2. Add this at the end, then save:

   ```ini
   [ThinkPad T14 Gen 2a three-finger swipe]
   MatchUdevType=touchpad
   MatchName=SynPS/2 Synaptics TouchPad
   MatchDMIModalias=dmi:*:svnLENOVO:*:pvrThinkPadT14Gen2a:*
   ModelSynapticsSerialTouchpad=0
   ```

3. Log out and back in.

## Side effects

- Three-finger tap (middle click) may sometimes fail or count as a swipe.
- Gestures may occasionally jump when you add or lift a finger.

## Undo

Remove the section you added, then log out and back in.

*Tested on one laptop with GNOME 50 (Wayland) and libinput 1.31.3.*
