# Installing OSSM-Sauce (Skip if already installed)

1. Plug your OSSM into your computer via a USB-C Cable in the USB port (Power not required for networking setup)
2. Visit [the OSSM-Sauce install page](https://clbhundley.github.io/OSSM-Sauce/)

If you are on Windows, download the drivers needed to install OSSM Sauce (also linked under "Installer Requirement" on the OSSM-Sauce setup page).

3. Select to install OSSM-Sauce Firmware and then press connect. Your browser should prompt you to select a device. Pick `CP210x UART Bridge` (name may vary depending on your machine) and click `Allow`.

4. Click Install OSSM Sauce and follow the prompts to install OSSM-Sauce

# Configuring OSSM-Sauce (Skip if you've already set up a websocket address)

1. Find your local IP address for the machine that is hosting BounceX-Viewer. The easiest way to do this is start the website and pick the IP address out of the URL for the home page.

For example if the website's address is `http://123.456.7.89:8000`, then the local IP address is `123.456.7.89`

2. Return to [the OSSM-Sauce install page](https://clbhundley.github.io/OSSM-Sauce/), select OSSM Sauce and Connect.

3. In the Device Dashboard, click "Logs & Console".

4. Click "Reset Device", and within 5 seconds type C into the console above

5. Type 2 to "Update WebSocket server address"

6. Type out your local IP address and press ENTER

# Connecting to Bounce-X Viewer

1. Close the OSSM-Sauce App or any other programs that use port 8008 on your network

1.5. If you would like to configure the port instead, edit config.json's "ossmPort" option to your liking, make sure to adjust in OSSM-Sauce as well.

2. Start Bounce-X Viewer and confirm that there is a message that says `[ossm-relay] listening on port 8008`, indicating that the OSSM components started successfully. 

3. In the Settings menu, scroll down to the `OSSM` section and enable the OSSM. Adjust your settings and click `Save OSSM` and then save your settings.

Note: By default, it uses these settings which are the maximum settings in the OSSM-Sauce App:

Max Speed = 25000 Steps/s

Max Acceleration: 500000 Steps/s^2

Range min = 0%

Range max = 100%

Syncing speed = 1000 Steps/s

Sync offset = 0

I would HIGHLY recommend installing the OSSM-Sauce App to get an understanding and feel of what these settings do and finding your ideal setup.

If you find that certain, very fast sections do not play correctly, you may adjust the settings to be higher, but **_please be careful when adjusting._**

Syncing speed refers to the speed at which the machine will "snap" into place when moving through a video.