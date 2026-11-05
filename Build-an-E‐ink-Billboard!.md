> Follow along with us as we build the Very First One!

## What You Need

- Raspberry Pi 3 B+ (1GB)
- Pimoroni Inky Impression 7.3" display
- Micro-SD card (16GB+)
- PSU with USB-Micro plug
- Frame (not available at this time)
- Raspberry Pi Imager Software (install from The Internet)
- Very Tiny Philips Screwdriver (like for Glasses Repair)

<img width="256" alt="20261031_140723" src="https://github.com/user-attachments/assets/96053a3f-dda0-4399-aafb-364733d9fc94" />
<img width="256" alt="20261102_170751" src="https://github.com/user-attachments/assets/d142f203-5fbe-4b13-a6a2-112764553853" />

## Flash Your Micro-SD Card
- Locate your Micro-SD card
- Load it into your "Adapter"
- Insert into a USB port On Your Workstation (not the PI)
- Run the Raspberry Pi Imager Software
- Select Raspberry Pi Lite Trixie
- Configure your WiFi for best outcome
- Set up your user; Password method is easiest

## Prep Your RPI
- Unbox your RPi
- Locate the SD slot
  - On the 3B+ it's on the underside of the circuit board
- Load the Micro-SD card; it slides in without a clicking in
- Affix the 40-pin header extension onto the Pi's 40-pin GPIO header

<img width="256" alt="20261102_171404" src="https://github.com/user-attachments/assets/c631771d-e1f7-4f42-b7f6-43d72a450b9c" />

## Prep Your Pimoroni Display
- Unbox your Display
- Handle Carefully!  It is Glass!
- Set picture side down on its bubble wrap
- Peel off the orange stickers from the standoff pins
- Hand tighten the standoffs into their pins
- Carefully position the RPi over the 40-pin socket on the panel
- Insert the stand-off screws one-by-one and attach them to the standoffs

## Final Prep
- Attach the Micro-USB to the power coupling
- Plug it in!
- System should be booted and on your network within 5 minutes; be patient
- SSH into the system; don't forget your password!
- Run the curl bootstrap command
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

- The easiest way to proceed: scan the QR code from your phone
  - Alternate way: open Web Application URL in your browser
- This takes you to the Web Application Claim Device dialog
  - QR scan: 8-digit code is pre-filled
  - Alternate way: enter the 8-digit code yourself
- Complete claim by entering your device password
- Remember this password; it is required to access the Web Application!

## Device Active

At this point, you should see the No Playlist page display.  Use the Web Application to create your first playlist.

> At some point, there will be a Starter Playlist

### Set Your Location

> Not Required, but some features won't be available.

Many features require your location to be useful: Weather, Sundial, Transit.