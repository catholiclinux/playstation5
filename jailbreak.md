# Jailbreak

The jailbreak is a procedure that removes the software limitation that Sony imposes on our PlayStation hardware.
My guide provides the instructions to free **your** PlayStation (you are the owner, not Sony) from such limitations.
As it stands, two things are true:

1. The setup for the jailbreak needs to be executed once;
2. The jailbreak needs to be restored after each PS5 shutdown/restart. However, if the setup (item 1 of this list) has been done, re-applying the jailbreak is a matter of opening one app at startup and it takes 10 seconds (at most).

For a guide on how to load your backup games, click [here](backup-games.md).

# First time

<details> <!-- Start of section 1 -->
<summary><h2>Step 1: Pre-requisites</h2></summary>

- A computer with python 3.x installed
- A PS5 with a firmware up to version 13.60
- An internet connection
- A USB drive (either a SSD or a USB stick) formatted in FAT32/exFAT

<details> <!-- Start of section 1.1 -->
<summary><h2>Step 1.1: Windows computers only</h2></summary>
As part of the prerequisites for a Windows computer, you need to have WSL (Windows Subsystem for Linux) installed.
The reason being that all of these instructions are requiring tools that are available on Linux.
Please follow the instructions <a href="https://learn.microsoft.com/en-us/windows/wsl/install">here</a> (basically just run this command `wsl --install` in your PowerShell window as an administrator.
</details> <!-- End of section 1.1. -->

<details> <!-- Start of section 1.2 -->
<summary><h2>Step 1.2: apple computers only</h2></summary>
As part of the prerequisites for your apple computer, you will need to install homebrew. 
Please follow the instructions <a href="https://brew.sh/">here</a>
</details> <!-- End of section 1.2 -->

</details> <!-- End of section 1 -->

<details> <!-- Start of section 2 -->
<summary><h2> Step 2: Disable your VPN </h2></summary>
If your computer is connected to a VPN, please disable it before proceeding.
</details> <!-- End of section 2 -->


<details> <!-- Start of section 3 -->
<summary><h2>Step 3: Download files</h2></summary>

<details> <!-- Start of section 3.1 -->
<summary><h3>Step 3.1: Download WebKit Autoloader</h3></summary>

<details> <!-- Start of section 3.1.a -->
<summary><h4>Step 3.1.a: Linux / BSD / apple computer</h4></summary>
Scroll to the bottom of the page, then download the file having a name ending with ".py" from: https://github.com/itsPLK/ps5-webkit-autoloader/releases/latest
If asked, choose the "Downloads" folder of your user.
</details> <!-- End of section 3.1.a -->

<details> <!-- Start of section 3.1.b -->
<summary><h4>Step 3.1.b: Windows</h4></summary>
Scroll to the bottom of the page, then download the file having a name ending with ".exe" from: https://github.com/itsPLK/ps5-webkit-autoloader/releases/latest
</details> <!-- End of section 3.1.b -->

</details> <!-- End of section 3.1 -->

<details> <!-- Start of section 3.2 -->
<summary><h3>Step 3.2: Activate WebKit Autoloader on your computer</h3></summary>

<details> <!-- Start of section 3.2.a -->
<summary><h4>Step 3.2.a: Linux / BSD / apple computer</h4></summary>
Open your terminal application and run the following command:

```sh
filename=$(ls -1 "$HOME/Downloads" | grep "webkit-autoloader-host" | grep "py"); sudo python3 "$HOME/Downloads/$filename"
```

NOTE: You will be asked for a password. It is safe to enter.

You will see something like this:

```

   ┌────────────────────────────────────────────────────┐
   │            PS5 WEBKIT AUTOLOADER v0.9.0            │
   │               PS5 User's Guide host                │
   │              serving embedded bundle               │
   └────────────────────────────────────────────────────┘

[+] Spoofing manuals.playstation.net -> 192.168.178.50
    everything else gets NXDOMAIN (blocks PSN and update prompts)
[+] Serving embedded in-memory bundle
[+] DNS on UDP 53
/home/user/Downloads/webkit-autoloader-host_v0.9.0.py:35107: DeprecationWarning: ssl.TLSVersion.TLSv1 is deprecated
  ctx.minimum_version = ssl.TLSVersion.TLSv1
[+] HTTPS on TCP 443 (self-signed)

[+] Set the PS5 DNS to 192.168.178.50
    Settings -> Network -> Settings -> Set Up Internet Connection
    -> Set Up Manually -> DNS Settings -> Primary DNS

[+] Waiting for the PS5. Open Settings -> User's Guide when ready.


```

**Write down the numbers from the line "Set the PS5 DNS to "**, as you will need them.  In my case, the numbers are: 192.168.178.50. Yours will be different.

**Keep the window open**

</details> <!-- End of section 3.2.a -->

<details> <!-- Start of section 3.2.b -->
<summary><h4>Step 3.2.b: Windows computer</h4></summary>
Go to your Downloads folder, find the webkit-autoloader-host exe file and double click it.<br/> <br/>
You will see a blue window, alerting you that <code>Windows protected your PC</code>. <br/> <br/>
There is a small underlined <code>More info</code> text; click it. <br/> <br/>
Once you do, you will see a <code>Run anyway</code> button appearing at the bottom of the window. Click the <code>Run anyway</code> button. <br/> <br/>
Another window, this time from Windows Security, will appear. <br/> <br/>
It will ask you whether to allow access to public and private networks to the webkit autoloader.  <br/> <br/>
Click <code>Allow</code>. Then, you will see a terminal window displaying something like this: <br/> <br/>


```

   ┌────────────────────────────────────────────────────┐
   │            PS5 WEBKIT AUTOLOADER v0.9.0            │
   │               PS5 User's Guide host                │
   │              serving embedded bundle               │
   └────────────────────────────────────────────────────┘

[+] Spoofing manuals.playstation.net -> 192.168.178.50
    everything else gets NXDOMAIN (blocks PSN and update prompts)
[+] Serving embedded in-memory bundle
[+] DNS on UDP 53
webkit-autoloader-host_v0.9.py:35107: DeprecationWarning: ssl.TLSVersion.TLSv1 is deprecated
  ctx.minimum_version = ssl.TLSVersion.TLSv1
[+] HTTPS on TCP 443 (self-signed)

[+] Set the PS5 DNS to 192.168.178.50
    Settings -> Network -> Settings -> Set Up Internet Connection
    -> Set Up Manually -> DNS Settings -> Primary DNS

[+] Waiting for the PS5. Open Settings -> User's Guide when ready.


```

**Write down the numbers from the line "Set the PS5 DNS to "**, as you will need them. In my case, the numbers are: 192.168.178.50. Yours will be different.

**Keep the window open**
</details> <!-- End of section 3.2.b -->

</details> <!-- End of section 3.2 -->

</details> <!-- End of section 3 --> 

<details> <!-- Start of section 4 -->
<summary><h2>Step 4: Enable the Jailbreak for the first time</h2></summary>
<br/>Back to your PlayStation 5, execute the following steps:<br/><br/>
<ol>
  <li>Toggle on the "Connect to the internet" switch;</li>
  <li>Set up internet connection;</li>
  <li>If you have previously connected to a network, select it with the analog stick, then click the "Options" (formerly known as start) button and choose "Forget";</li>
  <li>Go to the bottom, and find Set Up Manually. Choose it with X;</li>
  <li>Choose WiFi if you are not using a wireless connection, otherwise choose "Ethernet";</li>
  <li>Choose "Enter Manually";</li>
  <li>Immediately use the analog stick to choose "DNS Settings" and press X to change the choice from "Automatic" to "Manual";</li>
  <li>Insert the numbers, including the dots, you wrote down at step 3.2 for the "Primary DNS" field;</li>
  <li>Leave the "Secondary DNS" field to 0.0.0.0;</li>
  <li>(WiFi only) Navigate to the top of the page, to the SSID field, and enter the name of your WiFi network;</li>
  <li>(WiFi only) Change the Security Method from "None" to "WPA-Personal/WPA2-Personal/WPA3-Personal";</li>
  <li>(WiFi only) Then, in the "Password" field, enter the WiFi password;</li>
  <li>Then, press X on "Done";</li>
  <li>After doing this, you will see that the PS will be able to connect to your PC, but not to the wider internet (It will have "Failed" status for Internet. This is **INTENDED**);</li>
  <li>Head back to the main settings page by pressing the circle button O;</li>
  <li>Go to the first option: "Guide & Tips, Health and Safety, and Other Information";</li>
  <li>Choose "Guide and Tips" from the left-hand side;</li>
  <li>Choose "User's Guide" from the right-hand side;</li>
  <li>NOTE: At this point, you will see text appearing on the computer window we left open at step 3.2;</li>
  <li>You will see an alert saying "The security of the page can't be confirmed. The certificate provided by the server is invalid. Do you want to display the page?". Select Yes;</li>
  <li>Wait a few seconds for the jailbreak process to successfully completely on your PS5;</li>
  <li>Once the process of the WebKit Autoloader installation is complete, we can disconnect from the internet;</li>
  <li>Back to settings, we can choose "Network" again;</li>
  <li>In the left pane, choose "Settings";</li>
  <li>In the right pane, switch the "Connect to the Internet" toggle **OFF**;</li>
  <li>Congratulations, you now have a jailbroken PS5!</li>
</ol>
</details> <!-- End of section 4 -->

<details> <!-- Start of section 5 -->
  <summary><h2>Step 5: Add new features </h2></summary>

<details> <!-- Start of section 5.1 -->
  <summary><h3>Step 5.1: Download plugins </h3></summary>

  
<br/>We can add new features to our PlayStation 5 via plugins. A list of plugins I personally find useful below:

<details> <!-- Start of section 5.1.1 -->
<summary><h4>Step 5.1.1: Mandatory plugins </h4></summary>

<details> <!-- Start of section 5.1.1.1 -->
<summary><h5>Step 5.1.1.1: Shadow Mount plus plugin</h5></summary>
This plugin allows the PS5 to load external USB drives/sticks.
Back at your computer: <br/>
<br/>
<ul>
  <li>Click <a="https://github.com/drakmor/ShadowMountPlus/releases/latest">here</a>;</li>
  <li>Scroll down to the bottom of the page;</li>
  <li>Download <code>shadowmountplus.elf</code>;</li>
  <li>Copy shadowmountplus.elf to the USB drive/stick (in the main directory, not in a subfolder).</li>
</ul>
</details> <!-- End of section 5.1.1.1 -->

<details> <!-- Start of section 5.1.1.2 -->
<summary><h5>Step 5.1.1.2: Kstuff plugin</h5></summary>
This plugin allows you to play backup games.
Back at your computer:<br/>
<br/>
<ul>
    <li>Click <a="https://github.com/EchoStretch/kstuff-ng/releases/latest">here</a>;</li>
    <li>Scroll down to the bottom of the page;</li>
    <li>Download <code>kstuff.elf</code>;</li>
    <li>Copy kstuff.elf to the USB drive/stick (in the main directory, not in a subfolder).</li>
</ul>
</details> <!-- End of section 5.1.1.2 -->

<details> <!-- Start of section 5.1.1.3 -->
<summary><h5>Step 5.1.1.3: NanoDNS plugin</h5></summary>
This plugin allows you to connect the PS5 to the internet, without connecting to Sony's servers. Connecting to internet without this risks you losing the Jailbreak.
Back at your computer:<br/>
<br/>
<ul>
  <li>Click <a href="https://github.com/drakmor/nanoDNS/releases/latest">here</a>;</li>
  <li>Scroll down to the bottom of the page;</li>
  <li>Download <code>nanodns.elf</code>;</li>
  <li>Copy nanodns.elf to the USB drive/stick (in the main directory, not in a subfolder).</li>
</ul>
</details> <!-- End of section 5.1.1.3 -->


</details> <!-- End of section 5.1.1 -->

<details> <!-- Start of section 5.1.2 -->
  <summary><h4>Step 5.1.2: Optional plugins </h4></summary>
Under construction.
</details> <!-- End of section 5.1.2 -->

</details> <!-- End of section 5.1 -->  

<details> <!-- Start of section 5.2 -->
  <summary><h3>Step 5.2: Enable plugins</h3></summary>
This step only needs to be executed when you want to add new features (i.e. plugins) to your PlayStation 5. You don't need to repeat it every time you turn on your PS5.

<details> <!-- Start of section 5.2.1 -->
  <summary><h4>Step 5.2.1: Install plugins</h4></summary>
<br/>Back to your PS5, follow these steps:
<br/><br/>
<ol>
<li>Plug in the USB drive you prepared at step 5.1;</li>
<li>Navigate to the <code>Media</code> section of your PS5 home screen;</li>
<li>Open the <code>WebKit Autoloader</code> application</li>
<li>Wait for the jailbreak to complete</li>
<li>Back to the <code>Media</code> section of your PS5 home screen, open the <code>Payload Manager</code> application</li>
<li>Move the cursor with your left analogic stick</li>
<li>From the left menu, move the cursor to the <code>Settings</code> option and tap the X button on your joypad</li>
<li>Scroll down using your right analogic stick and toggle on the <code>Scan USB payloads</code> option by pressing the X button</li>
<li>Ensure the <code>Go home after autoload</code> option is toggled on. If it isn't, then press the X button to turn it on</li>
<li>From the left menu, move the cursor to the the <code>Get Payloads</code> option and tap the X button on your joypad</li>
<li>Scroll down to the bottom of the page with your right analogic stick</li>
<li>For every plugin you see listed, follow this procedure:</li>
<ul>
  <li>Hover onto the plugin's <code>Move to internal</code> button and press X</li>
  <li>Scroll down with your right analogic stick and choose the <code>Copy to internal</code> button by pressing X on your joypad</li>
</ul>
<li>Press the <code>Start</code> button on your PS5 to load a menu/card</li>
<li>Select <code>Close card</code> to close <code>Payload Manager</code></li>
</ol>
</details> <!-- End of section 5.2.1 -->

<details> <!-- Start of section 5.2.2 -->
  <summary><h4>Step 5.2.2: Configure plugins </h4></summary>
<ol>
<li>In the <code>Media</code> section of your PS5 home screen, open the <code>Payload Manager</code> application</li>
<li>From the left menu, move the cursor to the <code>Autoload</code> option and tap the X button</li>
<li>Add the <code>Kstuff</code> plugin first</li>
<li>Add the <code>Shadowmount plus</code> plugin second</li>
<li>Add every other plugin after. Order does not matter except for the first two</li>
<li>Press the <code>Start</code> button on your PS5 to load a menu/card</li>
<li>Select <code>Close card</code> to close <code>Payload Manager</code></li>
</ol>
</details> <!-- End of section 5.2.2 -->


</details> <!-- End of section 5.2 -->

</details> <!-- End of section 5 -->

# Second time (and after)

<details> <!-- Start of section X -->
<summary><h2>Step 1: Restoring the jailbreak </h2></summary>
<br/>
Follow these steps:
<br/><br/>
<ol>
<li>On your PS5 homescreen, go to the <code>Media</code> section</li>
<li>Choose <code>WebKit Autoloader</code> by pressing X</li>
<li>Wait a few seconds for the jailbreak to be re-applied</li>
<li>Wait a few more seconds for the plugins to be loaded automatically (you will see, for a few seconds, a screen listing them)</li>
<li>Wait for a notification saying <code>FPKG patch installed</code></li>
<li>Back in the <code>Game</code> section, play your backup games!</li>
</ol>

</details> <!-- End of section X -->
