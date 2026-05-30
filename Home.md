# OpenVR-CloudXR driver is now available in [KRVR](https://krvr.app/) for Apple Vision Pro!

**----> HEAD TO [https://krvr.app/](https://krvr.app/) FOR FULL INSTRUCTIONS <----**

# Check out the [[Troubleshooting]] instructions

# Take a look at Advanced [[Settings]]

## Known issues

### No controller haptics

This is a limitation of CloudXR, which as of version 6.2, does not support haptics (limitation is documented by Nvidia).

- This means no controller vibrations in game
- Note that the KRVR platform implemented a workaround, and the controller vibrations work with KRVR

### No head and controller velocity

This is a limitation of CloudXR, which as of version 6.2, does not report velocities (confirmed by Nvidia developers).

- This means increased jitter in head and controller prediction
- This means inability to throw objects with your motion controllers

### Missing Menu button, L3 and R3 bindings

This is a limitation of CloudXR, which as of version 6.2, does not correctly handle these buttons (confirmed by other developers using the platform).

- This means inability to open the SteamVR dashboard with the menu button
- This means inability to use L3 and R3 in games

### Room Setup does not persist

This is a limitation of the OpenVR-CloudXR driver.

- This means that a minimum, a Recenter within SteamVR is needed at startup
- If height is not correctly preserved, re-running the Room Setup in SteamVR is needed at startup

### Donations

Donations are welcome and totally optional. You may use [GitHub sponsorship](https://github.com/sponsors/mbucchia) or [Ko-fi](https://ko-fi.com/mbucchia#) to make a donation. Thanks!