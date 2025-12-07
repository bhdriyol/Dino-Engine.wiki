# User Guide

##  Controls

| Key / Action | Function |
| :--- | :--- |
| **Left Mouse Button** | Draw Element / Apply Tool |
| **Mouse Wheel** | Increase / Decrease Brush Size |
| **T** | Toggle **Thermal Vision Mode** (See Heat) |
| **R** | Reset the Simulation (Clear All) |
| **D** | Toggle Debug Overlay (FPS, Grid Info) |
| **ESC** | Exit Application |

##  Laboratory Tools

Dino features specialized tools for thermal experiments.

###  HEAT Tool
* **Function:** Injects thermal energy into matter.
* **Smart Interaction:** This tool is **Material-Aware**. It ignores empty air pixels to prevent creating chaotic hot air pockets. It only heats solid or liquid matter.
* **Visual Feedback:** Heated objects will start to glow even without Thermal Mode active.

###  COOL Tool
* **Function:** Removes thermal energy from matter.
* **Use Case:** Can be used to freeze Water into Ice, solidify Molten Glass back into Sand, or extinguish Fire.

##  Thermal Vision Mode (Key: T)
Switches the renderer to a **Jet Color Palette**:
* **Blue/Cyan:** Cold / Ambient Room Temperature (22°C)
* **Green:** Warm (~100°C)
* **Yellow/Orange:** Hot (~500°C)
* **Red/White:** Extreme Heat / Plasma (>1000°C)