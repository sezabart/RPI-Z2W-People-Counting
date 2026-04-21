# RPI-Z2W-People-Counting
A project to build a simple people counter on the basis of a Raspberry Pi Zero 2W.
Main goal is to be able to count visitors to gallery showings.
Features would include
- Privacy, being able to hide personal indetifiable features early in the pipeline
- Offline
- Present results over secured local hotspot utilizing captive portal functionality

## Status
|Concept

## Inspiration
- PiCamera2
- 

## TODO's
[x] Choose strategy
    - Person detection and proper tracking
    - > Person detection and left/right tracking
    - Blob detection and proper tracking
    - Blob detection and left/right tracking
    
[ ] Get Rasperry Pi AI camera

[ ] Choose model
     - YOLOv8n, old reliable
     - YOLO26, new
     - MobileNet, maybe faster?
     
[ ] Privacy feature

[ ] Hotspot (via NetworkManager)

[ ] Captive portal
     
## Setup
 - Install RPi OS Lite 64 bit
 - Install dependencies (lightweight tensorflow)
 `sudo apt install -y python3-libcamera python3-kms++ libatlas-base-dev
pip install tflite-runtime numpy`
- Increase swapfile size in `/etc/dphys-swapfile` to 512MB or 1GB
- Acquire model and quantize to `INT8`

## Implementation
- Picamera2 YUV or RGB 320x320 or 192x192 straight into Tflite
- 2 Tflite threads
- Virtual line (dead zone?)
- Store active person ID y-location
- If last_y < line and current_y >= line; count ++
- Logging
- Systemd
- Hotspot
- Captive portal with security (password?, whitelist?)

