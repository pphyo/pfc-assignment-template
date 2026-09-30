# 📝 Solution: How Numbers Become Letters?

**Student Name:** [Your Name / e.g., Kyaw Kyaw]
**Date:** [2026-08-03]

---

### Task 1: Concept Questions

#### (a) How Computers Display Characters

- **Answer:**
  > [When a user presses a key on the keyboard, the computer converts that key into a number code using a character encoding system such as ASCII or Unicode.
  >
  > > The number code is stored and processed as binary (0s and 1s) inside the computer.
  > > When displaying the character, the computer uses the encoding system to convert the number code back into a visual symbol (letter, number, or emoji) and shows it on the screen.]

#### (b) ASCII vs. Unicode

- **Main Difference:** [ ASCII is an older character encoding system that represents mainly English letters, numbers, and symbols using 7 bits.
  Unicode is a modern encoding standard that supports characters from almost all languages around the world, including Myanmar characters, Chinese characters, and emojis.]
- **Why Unicode was created:** [ Unicode was created because ASCII could not represent enough characters for different languages. A global standard was needed to store and display text from many writing systems using one encoding system. ]

---

### Task 2: ASCII & Character Encoding

#### (a) ASCII Limitations

- **Bits per character in ASCII:** [ 7] Bits
- **Maximum unique characters in ASCII:** [128 ] characters

#### (b) Encoding the word "CAT"

- **'C':** Decimal = `[ 67 ]` | 8-bit Binary = `[ 01000011 ]`
- **'A':** Decimal = `[ 65 ]` | 8-bit Binary = `[ 01000001 ]`
- **'T':** Decimal = `[ 84 ]` | 8-bit Binary = `[ 01010100 ]`

---

### Task 3: Text Storage & Byte Calculation

#### (a) Memory in Bytes for `"Hello, World!"`

- **Answer:** [ 13 ] Bytes

#### (b) Total Bits

- **Calculation:** [ 13 Bytes ] × [ 8 ]
- **Answer:** [ 104 ] Bits

#### (c) Multi-byte Characters (Myanmar Script & Emojis)

- **Answer:**

  > [UTF-8 uses multiple bytes for Unicode characters that are outside the ASCII range because there are many more characters than the 128 characters supported by ASCII.

  ASCII characters use only 1 byte in UTF-8, but characters such as Myanmar letters and emojis require 2, 3, or 4 bytes to store their larger Unicode code points.

  his allows UTF-8 to support languages from around the world while still keeping English text storage efficient.]

---
