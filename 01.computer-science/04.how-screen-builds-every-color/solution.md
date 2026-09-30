# 📝 Assignment 04: How Screen Builds Every Color?

**Student Name:** Bhone Myat Paing
**Date:** 2026-8-9
---

### Task 1. Concept Questions
* **(a)** Explain briefly how a computer screen creates various colors (like Yellow or White) using only **Red, Green, and Blue** light.
  > A screen uses Red, Green and Blue light to make different colors. eg. Red + Green = Yellow and Red + Green + Blue = White.
* **(b)** Why does standard digital color use **8 bits (1 byte) per color channel** (R, G, B)? How many total color channels are in a standard pixel, and how many total bits does a full RGB pixel use?
  > each colour has 8 bits becoz 0-255 (256).3 colours(RGB) = 24 bit and one pixel = 24 bits full
### Task 2. RGB Values & Hex Codes
* **(a)** In an 8-bit per channel RGB system, each color channel ranges from `0` to `255`. State the RGB values for the following colors:
  * **Pure Red:** `RGB( 255,0,0 )`
  * **Pure White:** `RGB( 255,255,255)`
  * **Pure Black:** `RGB( 0,0,0)`
* **(b)** Hexadecimal (Hex) color codes convert RGB values into base-16 representations. Express the RGB value `RGB(255, 0, 0)` as a **6-digit Hex Code** (e.g., `#FFFFFF`).
  > #FF0000

### Task 3. Resolution & Image Memory Calculation
Consider an uncompressed digital photo with a resolution of **1920 × 1080 pixels** (Full HD) using **24-bit True Color** (3 Bytes per pixel):

* **(a)** How many total **pixels** are on this screen/image?
  > a 2,073,600
* **(b)** Calculate the total raw file size in **Bytes**. *(Show your calculation step)*
  > 2,073,600 x 3 bytes (becoz RBG)=6,220,800
* **(c)** Convert the total size into **Megabytes (MB)**. *(Note: 1 MB = 1,024 × 1,024 Bytes or 1,048,576 Bytes)*
  > 1MB = 1,048,576 bytes
  6,220,800 bytes = 5.93MB
---