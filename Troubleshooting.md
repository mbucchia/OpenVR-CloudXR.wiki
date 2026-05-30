# Make sure the driver is not blocked in SteamVR

SteamVR will sometimes enter "Safe Mode" and block some drivers. Check that "cloudxr" is unblocked and set to ON in the _SteamVR Settings_ under _Startup / Shutdown_ -> _Manage Add-Ons_.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/53459ac2-9bc3-4700-8f61-8ceff6b04dfc" />

<img width="600" alt="image" src="https://github.com/user-attachments/assets/e9f69659-5c43-4348-b476-0f0accae719b" />

# Disable other SteamVR Add-Ons

There are many 3rd party Add-Ons available for SteamVR and some of them may be incompatible with each other or with OpenVR-CloudXR. Turn OFF all Add-Ons other than "cloudxr" in the _SteamVR Settings_ under _Startup / Shutdown_ -> _Manage Add-Ons_.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/53459ac2-9bc3-4700-8f61-8ceff6b04dfc" />

<img width="600" alt="image" src="https://github.com/user-attachments/assets/ea278ea3-af9c-43a2-b024-0410fd45a6b8" />

Once your issue is resolved, you may start turning Add-Ons back ON one at a time to identify the incompatibility.

# Motion Controllers compatibility

By default, OpenVR-CloudXR will present the motion controllers to SteamVR as "PlayStation VR2 Sense" controllers. However, some applications do not correctly handle this type of controller. Instead, it is possible to force OpenVR-CloudXR to impersonate the "Oculus Touch" controllers, which are widely supported. To do this, open the _SteamVR Settings_, then head to _CloudXR_ and switch _Motion Controllers Personality_ to "Oculus Touch".

<img width="600" alt="image" src="https://github.com/user-attachments/assets/7e4884d4-0607-4cf2-8aee-d0e703d529fd" />

Upon restarting SteamVR, the motion controllers will show up as Oculus Touch controllers, and (hopefully) work properly with games that do not properly support other controller types.

# Understanding SteamVR vs OpenXR integration

CloudXR is an OpenXR platform capable of running OpenXR games (such as Beat Saber, Microsoft Flight Simulator) directly without SteamVR.

Games developed for SteamVR (aka OpenVR) and not OpenXR cannot run directly with CloudXR, and this is where OpenVR-CloudXR comes at play.

When you run SteamVR with the OpenVR-CloudXR driver, **SteamVR becomes and OpenXR application** and it bridges support for OpenVR games. One very important limitation to understand is that **CloudXR supports EXACTLY ONE OpenXR application running concurrently**. Therefore, when SteamVR is running, it is not possible to start another OpenXR application (since SteamVR is now an OpenXR application).

This means that in order to start an OpenXR game, you must either:

1. **Exit SteamVR** and run your OpenXR game through your Steam Library, Windows Start Menu, or other launcher;
<br>or
2. Set up OpenXR applications to run through SteamVR, by setting the OpenXR runtime to SteamVR.

   <img width="600" alt="image" src="https://github.com/user-attachments/assets/4ff44948-4363-41f4-aaec-b510e23930e6" />

Note that running OpenXR applications through SteamVR has both pros and cons - it opens the full SteamVR ecosystem (Dashboard, controller bindings, per-application settings, 3rd party tools such as fpsVR or OVR Toolkit...) but also comes at the cost of added performance overhead.