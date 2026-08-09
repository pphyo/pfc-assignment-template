# 📝 Solution: How Programmers Plan Before They Code

**Student Name:** May Mon Nwe Myo Hla
**Date:** 2026-08-09

---

### Task 1: Concept Questions

#### (a) Definition & Purpose of Pseudocode
* **Answer:**
  > Pseudocode is a simple way to write out the logic of a program using plain human words instead of strict computer rules.It acts as a clear blueprint and a bridge because it lets you plan how a program works step-by-step before you deal with confusing grammar or symbols of a real programming language.

#### (b) Keyword Matching
* **INPUT:** To get data or values from the user.
* **OUTPUT:** To show result or display a message on the screen.
* **SET:** To assign or change the value of a variable.
* **IF / ELSE:** To make decisions based on certain conditions.
* **REPEAT / UNTIL:** To loop a set of instructions multiple times until a condition is met.

---

### Task 2: Coffee-Making Logic Analysis

* **Decision Example:** `IF milk is empty THEN buy new milk ELSE heat the milk`
* **Repetition Example:** `REPEAT STIR coffee UNTIL sugar is fully dissolved`
* **Action Verb Example:** `Pour and Mix`

---

### Task 3: Pseudocode Challenge - Automatic Washing Machine

```pseudo
START 
SET  status = "WASHING" 
INPUT clothes_weight
IF clothes_weight > 10 THEN
    OUTPUT "Too heavy! Please remove some clothes."
ELSE 
    OUTPUT "Start machine..."
    SET water = "Fill water"

    REPEAT 
      STIR clothes
    UNTIL water is full

    SET status = "READY"
    OUTPUT "Washing complete! Please take your clothes."
    SERVE clothes
END 


```