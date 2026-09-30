# 📝 Solution: How Numbers Become Letters?

**Student Name:** [Hein Khant Lin]
**Date:** [6.08.2026]

---

### Task 1: Concept Questions

#### (a) How Computers Display Characters
* **Answer:**
  When a user presses a key on a keyboard, the computer converts that character into a number code using a character encoding system such as ASCII or Unicode. The number is then converted into binary data (0s and 1s) and stored in memory. When the computer needs to display the character, it reads the binary code, converts it back into the correct character code, and shows the corresponding symbol on the screen.

#### (b) ASCII vs. Unicode
* ASCII is an older character encoding system that supports only 128 characters, mainly English letters, numbers, and symbols. Unicode is a modern global standard that supports millions of characters, including languages from around the world, mathematical symbols, and emojis.
* **Why Unicode was created:** 
Unicode was created because ASCII could not represent many languages such as Myanmar, Chinese, and Arabic. A universal system was needed so computers could store and display text from different languages correctly.

---

### Task 2: ASCII & Character Encoding

#### (a) ASCII Limitations
* **Bits per character in ASCII:** 7 Bits
* **Maximum unique characters in ASCII:** 128 characters

#### (b) Encoding the word "CAT"
* **'C':** Decimal = `[67 ]` | 8-bit Binary = `[ 01000011]`
* **'A':** Decimal = `[ 65]` | 8-bit Binary = `[ 01000001 ]`
* **'T':** Decimal = `[84 ]` | 8-bit Binary = `[ 01010100]`

---

### Task 3: Text Storage & Byte Calculation

#### (a) Memory in Bytes for `"Hello, World!"`
* **Answer:** [ 13  ] Bytes

#### (b) Total Bits
* **Calculation:** [ 13 Bytes ] × [8 bits]
* **Answer:** [ 104 ] Bits

#### (c) Multi-byte Characters (Myanmar Script & Emojis)
* **Answer:**
  UTF-8 uses multiple bytes for Unicode characters outside the ASCII range because different languages and symbols require more code space than the original ASCII system provides. ASCII characters use only 1 byte, but characters such as Myanmar letters, Chinese characters, and emojis need 2–4 bytes to represent their unique Unicode code points. This allows UTF-8 to support many languages while still remaining compatible with ASCII.

---