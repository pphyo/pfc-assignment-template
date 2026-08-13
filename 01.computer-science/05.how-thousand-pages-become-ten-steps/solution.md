# 📝 Solution: How Thousand Pages Become Ten Steps?

**Student Name:** [Hein Htet San]
**Date:** [2026/08/13]

---

### Task 1: Concept Questions

#### (a) Definition of an Algorithm
* **Answer:**
  > Algorithm is a set of finite, well-defined steps or instructions designed to solve a problem or perform a computation. It can also be defined as a procedure for solving a mathematical or computational problem in a finite number of steps, often involving repetitive or recursive operations.

#### (b) Importance of Alphabetical Order (Sorted Data)
* **Why sorting is required for Binary Search:** It's save much time for while handling big amount of data.
* **What happens if data is unsorted:** Process can be delay.

---

### Task 2: Search Method Comparison

#### (a) Linear Search
* **How it works:** It's search one after another.
* **Worst-case steps for 1,000 pages:** 1000 steps

#### (b) Binary Search
* **How it works:** It's reduces unnecessary process by sorting all and give certain data when it's found.

---

### Task 3: Step Reduction Calculation

#### (a) Step-by-Step Reduction (Starting with 1,000 pages)
* **Step 1:** 1,000 ÷ 2 = `500` pages remaining
* **Step 2:** 500 ÷ 2 = `250` pages remaining
* **Step 3:** 250 ÷ 2 = `125` pages remaining
* **Step 4:** 125 ÷ 2 = `62.5` pages remaining
* **Step 5:** 62.5 ÷ 2 = `31.25` pages remaining
* **Step 6:** 31.25 ÷ 2 = `15.625` pages remaining
* **Step 7:** 15.625 ÷ 2 = `7.8125` pages remaining
* **Step 8:** 7.8125 ÷ 2 = `3.90625` pages remaining
* **Step 9:** 3.90625 ÷ 2 = `1.953125` pages remaining
* **Step 10:** 1.953125 ÷ 2 = `0.9765625` page remaining

#### (b) Total Steps for Binary Search
* **Answer:** `≈` 10 steps

#### (c) Impact on Large Datasets (Millions of Data)
* **Answer:**
  > Algorithm choice matters as data grows to millions because execution time and memory use scale differently. An efficient algorithm finishes tasks in seconds, while a poor choice causes extreme delays or crashes the computer.

---