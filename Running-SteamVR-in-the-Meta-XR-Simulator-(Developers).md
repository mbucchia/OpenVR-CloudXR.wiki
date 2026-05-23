The primary purpose of OpenVR-CloudXR is to enable SteamVR content on CloudXR platforms. However, at its core, OpenVR-CloudXR is a generic SteamVR-to-OpenXR bridge. This enables some convenients scenarios, such as running SteamVR without a headset, through the [Meta XR Simulator](https://developers.meta.com/horizon/downloads/package/meta-xr-simulator/).

1. Install the [Meta XR Simulator](https://developers.meta.com/horizon/downloads/package/meta-xr-simulator/).

1. Add an entry for the simulator in your system's `AvailableRuntimes`. Open the registry editor and navigate to `HKEY_LOCAL_MACHINE\SOFTWARE\Khronos\OpenXR\1\AvailableRuntimes` (create the keys if necessary). Create a `DWORD` value where the name is the path to the Meta XR Simulator JSON file (full path to the `meta_openxr_simulator.json` file).

   <img width="600" alt="image" src="https://github.com/user-attachments/assets/75a24abc-3a8b-4dca-842e-0e1ba0d34c4f" />

1. Set up OpenVR-CloudXR to use the Meta XR Simulator runtime instead of CloudXR. This is done by creating an `openxr_runtime_json` setting in the `driver_cloudxr` section of SteamVR settings. This can be done with `vrcmd`. Do not use the full path here, only the file name `meta_openxr_simulator.json`:

   ```
   "C:\Program Files (x86)\Steam\steamapps\common\SteamVR\bin\win64\vrcmd.exe" --set-settings-string driver_cloudxr.openxr_runtime_json meta_openxr_simulator.json
   ```

You can now start SteamVR and run it inside the simulator, without a headset.

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/8378c60b-9488-45a4-b9de-1d1dd05f0e19" />
