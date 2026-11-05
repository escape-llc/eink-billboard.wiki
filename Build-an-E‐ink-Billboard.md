> Follow along with us as we build the Very First One!

If you are comfortable with some light assembly and running the Imager Software, you can have your very own E-ink Billboard.

## What You Need

- Raspberry Pi 3 B+ (1GB)
  - Plenty of horsepower for this project
  - Prototyped on a Pi 5 w/o a panel
- Pimoroni Inky Impression 7.3" display
  - It auto-detects; all 3 sizes should work
- Micro-SD card (16GB+)
- Micro-SD Flash Device
  - E.g. CanaKit USB Micro-SD Card Reader
- PSU with USB-Micro plug
- Frame (not available at this time)
- Raspberry Pi Imager Software (install from The Internet)
- Very Tiny Philips Screwdriver (like for Glasses Repair)

<img width="256" alt="20261031_140723" src="https://github.com/user-attachments/assets/96053a3f-dda0-4399-aafb-364733d9fc94" />
<img width="256" alt="20261102_170751" src="https://github.com/user-attachments/assets/d142f203-5fbe-4b13-a6a2-112764553853" />

## Flash Your Micro-SD Card
- Locate your Micro-SD card
  - Mine came taped to the box in a plastic bag
- Load it into your "Adapter"
- Insert into a USB port On Your Workstation (not the PI)
- Run the Raspberry Pi Imager Software
  - Select Raspberry Pi Lite Trixie
    - *Do Not* install Desktop version!
  - Set up the WiFi so it auto-connects on first boot
  - Set up the user; Password method is easiest

## Prep Your RPI
- Unbox your RPi
- Locate the SD slot
  - On the 3B+ it's on the underside of the circuit board
- Unload the Micro-SD from the USB "holster" you flashed it in
- Load the Micro-SD card to the Pi; it slides in without clicking in
- Open the Pimoroni box and obtain the 40-pin header extension
- Affix the 40-pin header extension onto the Pi's 40-pin GPIO header
<img width="256" alt="20261102_171404" src="https://github.com/user-attachments/assets/c631771d-e1f7-4f42-b7f6-43d72a450b9c" />

## Prep Your Pimoroni Display
- Remove your Display from its bubble wrap; use it as a mat for following steps
- Handle Carefully!  It is Glass!
- Set picture side down on the bubble wrap
- Peel off the orange stickers from the standoff pins
<img width="256" alt="20261102_171542" src="https://github.com/user-attachments/assets/7c72536e-be38-408a-84e1-6b295e50aef5" />
<img width="256" alt="20261102_171548" src="https://github.com/user-attachments/assets/b59ae242-87ac-4e18-aa54-93278a430980" />
<img width="256" alt="20261102_171545" src="https://github.com/user-attachments/assets/fa8ac2c8-a481-49be-a043-882ba571652d" />

- Hand tighten the standoffs into their pins
<img width="256" alt="20261102_171736" src="https://github.com/user-attachments/assets/64b5e644-7b9c-4b5f-946d-f85332589e06" />

- Carefully position the RPi over the 40-pin socket on the panel
- Engage the 40-pin header extender into the 40-pin socket on the panel
  - BE GENTLE! Did we mention this thing is GLASS!?
- Insert the stand-off screws one-by-one and attach them to the standoffs
<img width="256" alt="20261103_143406" src="https://github.com/user-attachments/assets/c14fbfc2-3c40-4bb3-b233-a338024507ab" />

## Final Prep
- Attach the Micro-USB to the power coupling
- Plug it in!
- System should be booted and on your network within 5 minutes; be patient
<img width="256" alt="20261103_144444" src="https://github.com/user-attachments/assets/0d12c512-8c9f-44d9-a7da-8f792c281b04" />

- SSH into the system; don't forget your password!
- Run the curl bootstrap command
```
curl -fsSL https://raw.githubusercontent.com/escape-llc/eink-billboard/master/deploy/bootstrap.sh | bash
```
- Follow the prompts
- Reboot

## Post-Reboot
- SSH back into the system
- Rerun the curl bootstrap command
  - It resumes where it left off
- Bootstrap completes
- Container image download and extract
- App start up
- Start up Code

## Claim Device

At this point, you should be running and the initial Claim Device page should display.

<img width="256" alt="20261103_173821" src="https://github.com/user-attachments/assets/16e6782c-5faf-4331-b992-79f29d1c34cd" />

- The easiest way to proceed: scan the QR code from your phone
  - Alternate way: open Web Application URL in your browser
- This takes you to the Web Application Claim Device dialog
  - QR scan: 8-digit code is pre-filled
  - Alternate way: enter the 8-digit code yourself
- Complete claim by entering your device password
- Remember this password; it is required to access the Web Application!

## Device Active

At this point, you should see the No Playlist page display.  Use the Web Application to create your first playlist.

<img width="256" alt="20261103_174611" src="https://github.com/user-attachments/assets/792dd371-0fde-41b7-803b-156382de6974" />

> At some point, there will be a Starter Playlist

### Set Your Location

> Not Required, but some features won't be available.

Many features require your location to be useful: Weather, Sundial, Transit.

<img width="256" alt="20261103_175231" src="https://github.com/user-attachments/assets/e74d16b2-0ff8-4c29-b5b7-06425323a5f2" />
<img width="256" alt="20261103_175539" src="https://github.com/user-attachments/assets/86f08cc5-a6ae-4d5e-80c1-421084de0af3" />

