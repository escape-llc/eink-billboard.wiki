Welcome to the eink-billboard wiki!

## How To Run It
This project is designed for you to pull images to your RPI for `podman` via a CLI.

The CLI and supporting files are installed via a typical `curl` to `bash` pipe "bootstrap" script.

The bootstrap installs `git` and `podman` and little else; all the other deps are inside the image.

## Image Channels
The images are produced in Github and there are two "channels":
- `stable` is tagged versions, and represent checkpoints deemed "safe"
- `insiders` is the head, aka The Bleeding Edge
  - you've been warned!
  - maintains a small image history

## Build on Device
This is possible if you have RPI 4 or 5 with sufficient RAM, but it is fairly slow.

## Develop on Local Workstation
You need `podman` installed for best results.  Your WSL should be upgraded to latest as well.

It also runs in Windows with the Mock device.

> See the `README.md` etc. in the Repo root.

