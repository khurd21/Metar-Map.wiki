# Welcome to the Metar-Map Wiki!

This wiki will guide you through building your own Metar Map, including parts lists, printable map resources, and step-by-step assembly instructions.

---

## Table of Contents

- [Parts List](#parts-list)
- [Printable Map Resources](#printable-map-resources)
- [Assembly Guide](#assembly-guide)
- [Software Setup](#software-setup)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## Parts List

- Raspberry Pi Zero (or similar)
- Addressable LEDs (e.g., WS2812/NeoPixel strip)
- Power supply for LEDs
- Wires, connectors, soldering supplies
- Printed map (see resources below)
- Acrylic or wood backing for mounting
- Standoffs, screws, and mounting hardware

---

## Printable Map Resources

Below are high-resolution PDF maps designed for 12x18 inch printing. Click to download and print at your local print shop:

- [US Lower 48 Map (12x18 PDF)](link-to-your-pdf-1)
- [Alaska Map (12x18 PDF)](link-to-your-pdf-2)
- [Custom Region Map (12x18 PDF)](link-to-your-pdf-3)

> **Tip:** Print on heavy cardstock or glossy photo paper for best results.

---

## Assembly Guide

1. **Print and mount your map:**  
   Attach the printed map to your backing board using spray adhesive or double-sided tape.

2. **Plan LED placement:**  
   Mark airport locations on the map and pre-drill holes for LEDs.

3. **Install LEDs:**  
   Insert LEDs from the back and secure with glue or tape.

4. **Wire LEDs to Raspberry Pi:**  
   Follow your LED strip’s wiring diagram. Connect data, power, and ground.

5. **Mount Raspberry Pi:**  
   Secure the Pi to the back of the board.

6. **Power up and test:**  
   Connect power and run the Metar Map software.

---

## Software Setup

See the [README](../README.md) for instructions on installing and configuring the Metar Map software.

---

## Configuration

Customize your LED colors, blink patterns, and airport list in the `config.yaml` file.

---

## Troubleshooting

- **LEDs not lighting up?** Double-check wiring and power supply.
- **Wrong colors?** Verify your configuration and LED type.
- **Software errors?** Check the logs and ensure dependencies are installed.

---

Happy building!  
If you have questions or want to share your build, open an issue or start a discussion.
