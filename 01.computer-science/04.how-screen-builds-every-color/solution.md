# 📝 Solution: How Thousand Pages Become Ten Steps?

**Student Name:** [Hein Khant Lin]
**Date:** [2026.08.6]


### 1. Concept Questions
* **(a)** Explain briefly how a computer screen creates various colors (like Yellow or White) using only **Red, Green, and Blue** light.

A computer screen creates colors using the RGB (Red, Green, Blue) color system. Each pixel on the screen contains three tiny light elements: red, green, and blue. By changing the intensity of these three colors, the screen can create different colors.

For example, yellow is created by combining red and green light at full intensity:

RGB(255, 255, 0)

White is created when all three colors are displayed at their maximum intensity:

RGB(255, 255, 255)

The combination of different RGB values allows screens to display millions of different colors.

* **(b)** Why does standard digital color use **8 bits (1 byte) per color channel** (R, G, B)? How many total color channels are in a standard pixel, and how many total bits does a full RGB pixel use?
Standard digital color uses 8 bits (1 byte) per color channel because 8 bits can represent 256 different values, from 0 to 255. The value 0 means no color intensity, while 255 means the maximum intensity of that color.

A standard pixel has three color channels:

Red (R)
Green (G)
Blue (B)

Since each channel uses 8 bits:

8 bits × 3 channels = 24 bits

Therefore, a full RGB pixel uses 24 bits (3 bytes) to represent one color.

### 2. RGB Values & Hex Codes
* **(a)** In an 8-bit per channel RGB system, each color channel ranges from `0` to `255`. State the RGB values for the following colors:
  * **Pure Red:** `RGB( _255_, __0__, __0__ )`
  * **Pure White:** `RGB( ___255_, ___255_, _255___ )`
  * **Pure Black:** `RGB( _0___, __0__, _0___ )`


* **(b)** Hexadecimal (Hex) color codes convert RGB values into base-16 representations. Express the RGB value `RGB(255, 0, 0)` as a **6-digit Hex Code** (e.g., `#FFFFFF`).
In hexadecimal, each RGB value is represented by two digits:

Red: 255 = FF
Green: 0 = 00
Blue: 0 = 00

Therefore:

RGB(255, 0, 0) = #FF0000


### 3. Resolution & Image Memory Calculation
Consider an uncompressed digital photo with a resolution of **1920 × 1080 pixels** (Full HD) using **24-bit True Color** (3 Bytes per pixel):

Given:

Resolution: 1920 × 1080 pixels
Color format: 24-bit True Color
Memory per pixel: 3 Bytes

* **(a)** How many total **pixels** are on this screen/image?

Calculation:

1920 × 1080 = 2,073,600 pixels

Answer:

2,073,600 pixels

* **(b)** Calculate the total raw file size in **Bytes**. *(Show your calculation step)*

Calculation:

Total Pixels × Bytes per Pixel

= 2,073,600 × 3

= 6,220,800 Bytes

Answer:

6,220,800 Bytes

* **(c)** Convert the total size into **Megabytes (MB)**. *(Note: 1 MB = 1,024 × 1,024 Bytes or 1,048,576 Bytes)*

Calculation:

6,220,800 Bytes ÷ 1,048,576

= 5.93 MB

Answer:

Approximately 5.93 MB