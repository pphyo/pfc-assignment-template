# 📝 Solution: How Thousand Pages Become Ten Steps?

**Student Name:** Kyaw Zaw Lin
**Date:** 2026/08/07

---

### Task 1: Concept Questions

#### (a) Definition of an Algorithm
* **Answer:**
  > Algorithm is a step by step instructions for solving a problem 

#### (b) Importance of Alphabetical Order (Sorted Data)
* **Why sorting is required for Binary Search:** [ only works if the data is arranged ]
* **What happens if data is unsorted:** [ binary search would give incorrect result ]

---

### Task 2: Search Method Comparison

#### (a) Linear Search
* **How it works:** [ Starting from first page check each page until you find the one you're looking for ]
* **Worst-case steps for 1,000 pages:** [ 1000 ] steps

#### (b) Binary Search
* **How it works:** [ Open the middle page of the sorted stack and compare it to what you're looking for ]

---

### Task 3: Step Reduction Calculation

#### (a) Step-by-Step Reduction (Starting with 1,000 pages)
* **Step 1:** 1,000 ÷ 2 = `500` pages remaining
* **Step 2:** 500 ÷ 2 = `[ 250 ]` pages remaining
* **Step 3:** `[ 250 ]` ÷ 2 = `[ 125 ]` pages remaining
* **Step 4:** `[ 125 ]` ÷ 2 = `[ 62 ]` pages remaining
* **Step 5:** `[ 62 ]` ÷ 2 = `[ 31 ]` pages remaining
* **Step 6:** `[ 31 ]` ÷ 2 = `[ 15 ]` pages remaining
* **Step 7:** `[ 15 ]` ÷ 2 = `[ 7 ]` pages remaining
* **Step 8:** `[ 7 ]` ÷ 2 = `[ 6 ]` pages remaining
* **Step 9:** `[ 6 ]` ÷ 2 = `[ 3 ]` pages remaining
* **Step 10:** `[ 3 ]` ÷ 2 = `[ 1 ]` page remaining

#### (b) Total Steps for Binary Search
* **Answer:** `≈` [ 10 ] steps

#### (c) Impact on Large Datasets (Millions of Data)
* **Answer:**
  > [search 1 million of data
      linear search >> 1million steps
      binary search >> 20 steps]

---