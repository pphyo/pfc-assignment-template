# 📝 Solution: How Thousand Pages Become Ten Steps?

**Student Name:** Zay Moe Yan
**Date:** 2026-08-05

---

### Task 1: Concept Questions

#### (a) Definition of an Algorithm
* **Answer:**
  > An algorithm is a set of clear, step-by-step instructions designed to solve a specific problem or accomplish a task.

#### (b) Importance of Alphabetical Order (Sorted Data)
* **Why sorting is required for Binary Search:** Binary search needs sorted data because it works by splitting the dataset in half at each step. It compares our target value to the middle item: if the target is smaller, it searches the left half, and if it is larger, it searches the right half. This method only works when the list is ordered, because the middle value tells the algorithm exactly which side holds the target.
* **What happens if data is unsorted:** If the dataset is unsorted, binary search can throw away the half that actually contains our target. For example, if we are looking for the number 50 and it happens to sit near the beginning of an unsorted list, checking a middle element like 25 will make the algorithm assume 50 is on the right side. It will then discard the left half, permanently losing the target and failing the search.

---

### Task 2: Search Method Comparison

#### (a) Linear Search
* **How it works:** Linear search works by checking each page sequentially, starting from the very first page and moving one by one until the target name is found. In the worst-case scenario, where the target name is on the very last page or not in the phonebook at all. It will take 1,000 steps to examine every single page.
* **Worst-case steps for 1,000 pages:** 1000 steps

#### (b) Binary Search
* **How it works:** Binary search requires an alphabetically sorted phonebook and works by opening directly to the middle page to compare the target name with the middle name. If the target comes earlier alphabetically, the algorithm discards the entire right half; if it comes later, it discards the left half. By immediately excluding the half that cannot contain the name, it cuts the remaining search space in half at every step until the target is found.

---

### Task 3: Step Reduction Calculation

#### (a) Step-by-Step Reduction (Starting with 1,000 pages)
* **Step 1:** 1,000 ÷ 2 = `500` pages remaining
* **Step 2:** 500 ÷ 2 = `250` pages remaining
* **Step 3:** `250` ÷ 2 = `125` pages remaining
* **Step 4:** `125` ÷ 2 = `63` pages remaining
* **Step 5:** `63` ÷ 2 = `32` pages remaining
* **Step 6:** `32` ÷ 2 = `16` pages remaining
* **Step 7:** `16` ÷ 2 = `8` pages remaining
* **Step 8:** `8` ÷ 2 = `4` pages remaining
* **Step 9:** `4` ÷ 2 = `2` pages remaining
* **Step 10:** `2` ÷ 2 = `1` page remaining

#### (b) Total Steps for Binary Search
* **Answer:** `≈` 10 steps

#### (c) Impact on Large Datasets (Millions of Data)
* **Answer:**
  > When working with just a few hundred records, even a slow algorithm feels fast because modern computers are so quick. However, when dealing with millions of records, an inefficient algorithm takes far too much time and memory (high time and space complexity). Even powerful hardware cannot make up for a bad algorithm, which leads to slow performance and a frustrating user experience. Therefore, choosing a good algorithm is essential to keep systems fast at a large scale.

---