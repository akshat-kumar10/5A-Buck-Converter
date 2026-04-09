# 5A High-Efficiency Buck Converter & Motor Driver (XL4015)

## Overview
This repository contains the KiCad 9.0 design files and manufacturing Gerbers for a custom DC-DC step-down converter based on the XL4015 IC. It is engineered to take high-voltage inputs (up to 36V) and provide a stable, high-current output (up to 5A peak) specifically designed for robotic actuator drive systems and embedded projects.

![3D View of PCB](Buck%20Converter%20Board.jpg)

## Key Engineering Features
* **High Current Capacity:** Designed with 1.5mm power tracks on the primary input/output paths to safely handle heavy motor stall currents without track degradation.
* **EMI & Noise Reduction:** Implemented a compact, dedicated switching node "island" on the top copper layer (F.Cu) separated from the main ground plane to minimize electromagnetic interference and ensure signal integrity at the 180kHz switching frequency.
* **Thermal Management:** Utilized a continuous solid bottom copper (B.Cu) ground plane and via stitching to act as a physical heatsink for the switching diode and IC, allowing for better thermal dissipation under load.
* **Design for Manufacturing (DFM):** Fully verified DRC with appropriate thermal reliefs, 0.5mm clearance rules, and optimized component placement for rapid, low-cost fabrication.

## Repository Contents
* `5A-Buck-Converter.kicad_pro`: KiCad project file.
* `5A-Buck-Converter.kicad_sch`: Schematic file detailing the XL4015 circuit and component values.
* `5A-Buck-Converter.kicad_pcb`: The 2-layer PCB layout.
* `Gerbers.zip`: Production-ready ZIP file containing all necessary layers and drill files for direct upload to fabrication houses (e.g., JLCPCB, PCBWay).
* `Buck Converter Board.jpg`: Visual reference of the finalized board layout.

## Manufacturing
To manufacture this board, simply download `Gerbers.zip` and upload it to your preferred PCB manufacturer. The board is designed for a standard 1.6mm FR4, 1oz copper, 2-layer process. 
