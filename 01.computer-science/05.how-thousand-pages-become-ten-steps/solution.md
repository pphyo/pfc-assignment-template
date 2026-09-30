# 📝 Solution: How Thousand Pages Become Ten Steps?

**Student Name:**  Bhone Myat Paing
**Date:** 2026-8-9

---

### Task 1: Concept Questions

#### (a) Definition of an Algorithm
* **Answer:**
  > problem solving 

#### (b) Importance of Alphabetical Order (Sorted Data)
* **Why sorting is required for Binary Search:** 
can decide which side half to search
* **What happens if data is unsorted:** 
if data unsorted ,binary search cannot be work correctly
---

### Task 2: Search Method Comparison

#### (a) Linear Search
* **How it works:**linear search checks the page one by one until the answer 
* **Worst-case steps for 1,000 pages:**1000 steps

#### (b) Binary Search
* **How it works:** binary search can check the middle page and remove half of page if there is no answer,and keep going until found answer

---

### Task 3: Step Reduction Calculation

#### (a) Step-by-Step Reduction (Starting with 1,000 pages)
* **Step 1:** 1,000 ÷ 2 = `500` pages remaining
* **Step 2:** 500 ÷ 2 = `250` pages remaining
* **Step 3:** `250` ÷ 2 = `125` pages remaining
* **Step 4:** `125` ÷ 2 = `62` pages remaining
* **Step 5:** `62` ÷ 2 = `31` pages remaining
* **Step 6:** `31` ÷ 2 = `15` pages remaining
* **Step 7:** `15` ÷ 2 = `7` pages remaining
* **Step 8:** `7` ÷ 2 = `3` pages remaining
* **Step 9:** `3` ÷ 2 = `1` pages remaining
* **Step 10:** `1` ÷ 2 = `1` page remaining

#### (b) Total Steps for Binary Search
* **Answer:** `≈` 10 steps

#### (c) Impact on Large Datasets (Millions of Data)
* **Answer:**
  > bcoz with millkion of records , a bad algorithm can take more time but a good algorithm can find the answer faster and save our time

---