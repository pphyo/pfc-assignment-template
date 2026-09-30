# 📝 Solution: How Programmers Plan Before They Code

**Student Name:** Zay Moe Yan
**Date:** 2026-08-10

---

### Task 1: Concept Questions

#### (a) Definition & Purpose of Pseudocode
* **Answer:**
  > Pseudocode is a simple, human-readable outline of a computer program. It is not real code, but a plan written in plain language. Its main purpose is to help programmers work out the step-by-step logic to solve a problem before they start writing actual code in a programming language.

#### (b) Keyword Matching
* **INPUT:** [ Function # 5 ]
* **OUTPUT:** [ Function # 3 ]
* **SET:** [ Function # 4 ]
* **IF / ELSE:** [ Function # 1 ]
* **REPEAT / UNTIL:** [ Function # 2 ]

---

### Task 2: Coffee-Making Logic Analysis

* **Decision Example:** `
IF sugarChoice = "YES" THEN
  ADD sugar
ELSE 
  OUTPUT "No sugar will be added"
END IF
`
* **Repetition Example:** `
REPEAT
  STIR coffee
UNTIL coffee is dissolved
`
* **Action Verb Example:** `
TAKE a cup
ADD coffee
`

---

### Task 3: Pseudocode Challenge - Automatic Washing Machine

```pseudo
START
  SET washStatus = "IDLE"

  INPUT washCycle
  INPUT hotWaterChoice

  IF hotWaterChoice = "YES" THEN
    OUTPUT "Heating water..."
  ELSE
    OUTPUT "Using cold water..."
  END IF

  FILL water
  ADD detergent

  REPEAT
    SPIN drum
  UNTIL watchtimer reahes 0

  DRAIN water
  SET washStatus = "FINISHED"
  OUTPUT "BEEP! Washing completed."
END
```