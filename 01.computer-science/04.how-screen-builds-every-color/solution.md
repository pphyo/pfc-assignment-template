# 📝 Assignment 04: How Screen Builds Every Color?

**Student Name:** Zay Moe Yan
**Date:** 2026-08-05

---

### Task 1. Concept Questions
* **(a)** Explain briefly how a computer screen creates various colors (like Yellow or White) using only **Red, Green, and Blue** light.
  > Every pixel on the computer screen contains three tiny light sources: Red, Green, and Blue. By turning these lights on at different brightness levels, our eyes blend them together to see a wide range of colors.
* **(b)** Why does standard digital color use **8 bits (1 byte) per color channel** (R, G, B)? How many total color channels are in a standard pixel, and how many total bits does a full RGB pixel use?
  > Using 8 bits per color channel allows for 256 different brightness levels (ranging from 0 to 255). This gives enough detail for smooth color transitions that look realistic to the human eye, without wasting too much storage space or memory. There are 3 color channels (Red, Green, and Blue) in a standard pixel. A full RGB pixel uses 24 bits in total (8 bits × 3 channels).

### Task 2. RGB Values & Hex Codes
* **(a)** In an 8-bit per channel RGB system, each color channel ranges from `0` to `255`. State the RGB values for the following colors:
  * **Pure Red:** `RGB(255, 0, 0)`
  * **Pure White:** `RGB(255, 255, 255)`
  * **Pure Black:** `RGB(0, 0, 0)`
* **(b)** Hexadecimal (Hex) color codes convert RGB values into base-16 representations. Express the RGB value `RGB(255, 0, 0)` as a **6-digit Hex Code** (e.g., `#FFFFFF`).
  > #FF0000

### Task 3. Resolution & Image Memory Calculation
Consider an uncompressed digital photo with a resolution of **1920 × 1080 pixels** (Full HD) using **24-bit True Color** (3 Bytes per pixel):

* **(a)** How many total **pixels** are on this screen/image?
  > Total Pixels = 1920 × 1080 = 2,073,600 pixels
* **(b)** Calculate the total raw file size in **Bytes**. *(Show your calculation step)*
  > Total Bytes = 2,073,600 pixels × 3 Bytes per pixel = 6,220,800 Bytes
* **(c)** Convert the total size into **Megabytes (MB)**. *(Note: 1 MB = 1,024 × 1,024 Bytes or 1,048,576 Bytes)*
  > Size in Megabytes (MB) = 6,220,800 Bytes/1,048,576 Bytes = 5.93 MB (5.9326171875 MB)

---