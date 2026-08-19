# 📝 Solution: How Thousand Pages Become Ten Steps?

**Student Name:** [Hein Khant Lin]
**Date:** [2026.08.6]

---

### Task 1: Concept Questions

#### (a) Definition of an Algorithm
* **Answer:**
  > In Computer Science, an Algorithm is a set of step-by-step instructions that are followed to solve a problem.

There can be many different algorithms to solve the same problem. Some methods may be slower, while others can be much faster and more efficient.

#### (b) Importance of Alphabetical Order (Sorted Data)
* **Why sorting is required for Binary Search:** 
Binary Search requires data to be arranged in a specific order (such as alphabetical order or numerical order) because it decides whether to search in the left half or the right half based on the comparison result. By knowing the order of the data, it can eliminate half of the unnecessary data in each step and search much faster.
* **What happens if data is unsorted:** 
If the data is not sorted, Binary Search cannot determine which half contains the target item. As a result, it cannot remove half of the data safely, and the search may produce incorrect results. In this case, we must sort the data first or use another method such as Linear Search.

---

### Task 2: Search Method Comparison

#### (a) Linear Search
* **How it works:** 
When searching for a name in a phone book with 1,000 pages, the simplest method is to start from page 1 and check each page one by one until the desired name is found.

This method is called Linear Search.
* **Worst-case steps for 1,000 pages:** [for example, if the name is on the last page or does not exist), we may need to check all 1,000 pages, which can take a lot of time. ] steps

#### (b) Binary Search
* **How it works:** 

A faster method is to open the middle page of the book immediately and compare the name there with the name we are searching for.

If it is not the correct name, we check whether the target name should appear before or after that page based on alphabetical order. Then, we can eliminate the half of the book that is not needed (for example, removing 500 pages).

After that, we open the middle page of the remaining section and repeat the process. Each time, the amount of data we need to search is reduced by half:

1000 → 500 → 250 → 125 → ...

This searching method, where we repeatedly divide the data into two parts and remove half each time, is called Binary Search.

---

### Task 3: Step Reduction Calculation

#### (a) Step-by-Step Reduction (Starting with 1,000 pages)
* **Step 1:** 1,000 ÷ 2 = `500` pages remaining
* **Step 2:** 500 ÷ 2 = `[ 250 ]` pages remaining
* **Step 3:** `[ 250 ]` ÷ 2 = `[ 125 ]` pages remaining
* **Step 4:** `[ 125 ]` ÷ 2 = `[ 63 ]` pages remaining
* **Step 5:** `[ 63]` ÷ 2 = `[ 32 ]` pages remaining
* **Step 6:** `[ 32 ]` ÷ 2 = `[ 16 ]` pages remaining
* **Step 7:** `[ 16 ]` ÷ 2 = `[ 8 ]` pages remaining
* **Step 8:** `[ 8 ]` ÷ 2 = `[4 ]` pages remaining
* **Step 9:** `[ 4  ]` ÷ 2 = `[ 2]` pages remaining
* **Step 10:** `[ 2 ]` ÷ 2 = `[ 1 ]` page remaining

#### (b) Total Steps for Binary Search
* **Answer:** `≈` [ 10] steps

#### (c) Impact on Large Datasets (Millions of Data)
* **Answer:**
  > Algorithm choice becomes very important when the amount of data increases to millions of records. Linear Search checks data one by one, so it may require millions of steps in the worst case.

However, Binary Search reduces the data size by half after every step. This allows it to find information much faster, even when searching through very large datasets.

Therefore, program speed does not only depend on computer hardware. The efficiency of the algorithm used also has a major impact on performance.

---