# 📝 Solution: How Numbers Become Letters?

**Student Name:** Mg Kyaw Zin Latt
**Date:** 2026-8-4

---

### Task 1: Concept Questions

#### (a) How Computers Display Characters
* **Answer:**
 When I press the 'A' key on the keyboard, the keyboard sends a signal to the computer. The computer looks up the character's code in a character encoding standard such as ASCII or Unicode. The code for 'A' in ASCII is 65. The computer then processes this number and displays the character 'A' on the screen using a font.
#### (b) ASCII vs. Unicode
* **Main Difference:** ASCII uses 8 bits per character and supports 128 standard characters (or 256 in extended ASCII). Unicode supports characters from many different languages, symbols, and emojis.
* **Why Unicode was created:** Unicode was created so computers can represent text from almost every language in the world using one common standard.

---

### Task 2: ASCII & Character Encoding

#### (a) ASCII Limitations
* **Bits per character in ASCII:** 8 Bits
* **Maximum unique characters in ASCII:** 128 characters

#### (b) Encoding the word "CAT"
* **'C':** Decimal = `67` | 8-bit Binary = `01000011`
* **'A':** Decimal = `65` | 8-bit Binary = `01000001`
* **'T':** Decimal = `84` | 8-bit Binary = `01010100`

---

### Task 3: Text Storage & Byte Calculation

#### (a) Memory in Bytes for `"Hello, World!"`
* **Answer:** 13 Bytes

#### (b) Total Bits
* **Calculation:** 13 Bytes  × 8
* **Answer:** 104 Bits

#### (c) Multi-byte Characters (Myanmar Script & Emojis)
* **Answer:**
  UTF-8 uses more than one byte for characters that are outside the ASCII range. English letters usually use only 1 byte, but Myanmar characters and emojis require 2, 3, or 4 bytes because Unicode must represent many more characters from different languages and symbol

---