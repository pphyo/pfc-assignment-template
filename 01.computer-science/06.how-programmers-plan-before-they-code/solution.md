# 📝 Solution: How Programmers Plan Before They Code
**Student Name:** [Hein Khant Lin]
**Date:** [2026.08.6]

---

### Task 1: Concept Questions

#### (a) Definition & Purpose of Pseudocode
* **Answer:**
  > Pseudocode is a simple, human-readable way of describing the logic of a program without using the exact syntax of a programming language. It serves as a blueprint or bridge between an idea and actual code, allowing programmers to focus on solving the problem step by step before converting it into languages such as Python, Java, or C++.

#### (b) Keyword Matching
* **INPUT:** [ Function # Receive data from the user. ]
* **OUTPUT:** [ Function # Display a message or result. ]
* **SET:** [ Function # Assign or update a value. ]
* **IF / ELSE:** [ Function # Make decisions based on a condition. ]
* **REPEAT / UNTIL:** [ Function # Repeat actions until a condition is true. ]

---

### Task 2: Coffee-Making Logic Analysis

* **Decision Example:** 
`[ IF answer = "Yes" THEN
    Add sugar
ELSE
    Output "No sugar will be added."
ENDIF ]`
* **Repetition Example:** 
`[ REPEAT
    Stir coffee
UNTIL coffee is fully dissolved ]`
* **Action Verb Example:** 
`[ Take cup
Add coffee
Pour hot water
Add sugar
Stir coffee ]`

---

### Task 3: Pseudocode Challenge - Automatic Washing Machine

```pseudo
[Start

Set Status = "Washing"

Output "Put clothes into the washing machine."
Output "Select washing mode."
Input Mode

Output "Add detergent."
Close the door

Fill water
Wash clothes

REPEAT
    Spin the drum
UNTIL Washing is complete

Drain water
Rinse clothes

REPEAT
    Spin the drum
UNTIL Rinsing is complete

Spin clothes to remove water

Set Status = "Finished"

Output "Washing completed."
Output Status

End]
```