# 📝 Solution: How Numbers Become Letters?

**Student Name:** Bhone Myat Paing
**Date:** 2026-8-4

---

### Task 1: Concept Questions

#### (a) How Computers Display Characters
* **Answer:**
  > When Press A,the electric signal to computer -> ASCII  A=65 and 01000001 as binary -> computer use font to display as A on the screen

#### (b) ASCII vs. Unicode
* **Main Difference:** ASVII Has only 128 Characters and not enough to use in global and unicode has 1.1 million to use in global language
* **Why Unicode was created:** For Global

---

### Task 2: ASCII & Character Encoding

#### (a) ASCII Limitations
* **Bits per character in ASCII:** 6/7 Bits
* **Maximum unique characters in ASCII:** 128 characters

#### (b) Encoding the word "CAT"
* **'C':** Decimal = `67` | 8-bit Binary = `01000011`
* **'A':** Decimal = `65` | 8-bit Binary = `010000011`
* **'T':** Decimal = `84` | 8-bit Binary = `01010100`

---

### Task 3: Text Storage & Byte Calculation

#### (a) Memory in Bytes for `"Hello, World!"`
* **Answer:** 13 bite  Bytes

#### (b) Total Bits
* **Calculation:** 13 bytes × 8 (1byte=8bits)
* **Answer:** 104 Bits

#### (c) Multi-byte Characters (Myanmar Script & Emojis)
* **Answer:**
  > ASCII က English စာလုံးတွေအတွက်ကြ 6 bits 7 bits  0-128ထိပဲရှိလို့ 1 byte ပဲနေရာယူပြီး မြန်မာစာအတွက် unicode utf -8 ကကြ 0-128 ASCII ရဲ့အပြင်ဘက်ကမို့ 1 byte မကရှိတာကြောင့် code space နေရာပိုယူနေတာပါ.

---