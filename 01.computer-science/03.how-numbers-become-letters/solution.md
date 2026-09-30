# 📝 Solution: How Numbers Become Letters?

**Student Name:** Zay Moe Yan
**Date:** 2026-08-03

---

### Task 1: Concept Questions

#### (a) How Computers Display Characters
* **Answer:**
  > Computers don't understand letters, words or symbols. They only understand numbers, specifically 0s and 1s. To display text, computers use a code table like ASCII where each character is assigned a unique decimal number. When we press 'A' on our keyboard, the computer takes its decimal value 65 and converts it into binary code, a sequence of 0s and 1s. Decimal 65 becomes 01000001 binary stored as 8 bits/1 byte. The binary data is what the computer actually saves in its memory or storage. When the computer needs to display the letter 'A' on the screen, the computer reads the binary bits and converts those bits into decimal value 65. It looks up 65 in the ASCII table, finds that it corresponds to 'A', and displays the letter 'A' on our screen.

#### (b) ASCII vs. Unicode
* **Main Difference:** ASCII codes are stored as either 7-bit or 8-bit binary numbers. Standard ASCII uses a 7-bit binary system that provides 128 possible values for basic English letters, numbers and punctuation. Extended ASCII expands this to an 8-bit binary system, offering 256 possible values to include accented letters and special symbols. Unicode is comprehensive encoding standard, supporting almost all langugages, scripts and emojis, extending beyond ASCII by using more bits per character.
* **Why Unicode was created:** Because ASCII cannot cover all global scripts, Unicode serves a comprehensive modern standard. By using 16 or 32 bits per character, Unicode supports almost all world languages, scripts and emojis, enabling truly global communication in digital text.

---

### Task 2: ASCII & Character Encoding

#### (a) ASCII Limitations
* **Bits per character in ASCII:** 7 Bits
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
* **Calculation:**  13 Bytes  ×  8 
* **Answer:** 104 Bits

#### (c) Multi-byte Characters (Myanmar Script & Emojis)
* **Answer:**
  > In UTF-8, non-English characters often take up more bits per character compared to standard English letters because UTF-8 uses a flexible system ranging from 1 to 4 bytes (8 to 32 bits) depending on what language or symbol is being used, while ASCII uses a fixed 7 or 8 bits per character. UTF-8 is fully backward compatible with standard ASCII. This means the first 128 characters of UTF-8 (numbers 0-127) are identical to standard ASCII. The global Unicode standard has over 140,000 characters, they cannot all fit into 1 byte. Scripts like Myanmar and emojis require more bytes.

---