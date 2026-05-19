**Only follow these instructions when instructed to do so by the developer.**

## THE LOGS COLLECTED THROUGH THESE STEPS MAY CONTAIN PERSONAL INFORMATION, SUCH AS YOUR USER NAME OR YOUR COMPUTER NAME. BY PROCEEDING, YOU CONSENT TO SHARING THIS INFORMATION WITH THE DEVELOPER. YOU ARE SOLELY RESPONSIBLE FOR PROPER HANDLING OF YOUR OWN PERSONAL DATA AND THE DEVELOPER ASSUMES NO RESPONSIBILITY WHEN HANDLING YOUR PERSONAL DATA BEYOND THE USE OF "REASONABLE PRECAUTIONS".

# Creating a SteamVR Report

Click on the SteamVR Status window, then select **Create System Report**.

![image](https://github.com/user-attachments/assets/882891de-9528-46e2-becd-f243ba81bb4f)

In the dialog that appears, click **Save to File**.

# Capturing Advanced Traces

Exit your application and/or SteamVR before beginning.

Locate and open the folder where the SteamVR driver is installed.

In the `Tracing` subfolder, right-click on `Capture-ETL` and select **Run as Administrator**.

![image](https://github.com/user-attachments/assets/9889eac2-f989-4d87-80bc-060c2fa88bb6)

Click Yes on the prompt asking permission to make changes to your device. A new window will open. **DO NOT CLOSE THIS WINDOW WITH THE X SIGN IN THE TOP RIGHT CORNER.**

![image](https://github.com/user-attachments/assets/7f601d5d-83cc-4747-b0c9-170a0791ec90)

With this window left opened, you may now reproduce your issue.

When done, go back to this window, and press any key to terminate collection of logs. **DO NOT CLOSE THIS WINDOW WITH THE X SIGN IN THE TOP RIGHT CORNER.**

A file named `DriverTracing.etl` was created in the `Tracing` subfolder.

# Saving a Core Dump

After a crash, head to `%LocalAppData%\CrashDumps` and grab the most recent `vrserver.exe.xxxxx.dmp` file. The file shall be compressed before being sent over to the developer.
