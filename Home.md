# cpp-dsa-solutions-leetcode

Welcome to the wiki for **cpp-dsa-solutions-leetcode**—a structured, automated repository documenting my C++ Data Structures & Algorithms practice and technical interview preparation.

## Author
- **Name:** Avijeet Paul
- **GitHub:** [AvijeetPaulKolkata](https://github.com/AvijeetPaulKolkata)
- **Repository:** [cpp-dsa-solutions-leetcode](https://github.com/AvijeetPaulKolkata/cpp-dsa-solutions-leetcode)
- **Email:** avijeetpaul100@gmail.com


---

## About This Work
This repository is more than a collection of accepted submissions—it is a **self-maintaining study log** built to make revision fast, consistent, and hands-off:

- **Problem Organization:** Every LeetCode problem lives in its own `####-problem-slug` directory containing the C++ solution (`.cpp`) and the problem description (`README.md`).
- **Automated Progress Tracking:** Instead of manually editing Markdown tables after every submission, a custom Python script (`scripts/update_tracker.py`) dynamically scans the repository and updates the topic-wise tables inside `README.md` between the `<!---LeetCode Topics Start-->` and `<!---LeetCode Topics End-->` markers.
- **Dynamic Metadata Extraction:** The script automatically parses:
  - **Difficulty** (`Easy`, `Medium`, `Hard`) and **Topics** from each folder's Markdown file.
  - **Time & Space Complexity (`TC` / `SC`)** directly from inline comments in the `.cpp` file (e.g., `// TC: O(n^2) SC: O(n)`).
  - **Fallback Topic Inference:** When official tags are missing, keyword-based rules infer likely topics from the C++ code (e.g., `unordered_map` → `Hash Table`, `std::string` → `String`) so problems don't stay stuck in `Uncategorized`.
- **Safe Revisit & TODO Preservation:** A dedicated merge step (`merge_notes`) preserves manual study flags like `*(revisit with two-pointer; TODO: O(1) space)*` across future syncs so revision reminders are never accidentally overwritten.
- **CI/CD Automation:** Powered by GitHub Actions with both `on: push` and `workflow_dispatch` triggers, keeping the repository tracker in sync automatically on every push or via a manual one-click run.

---

## Current Focus & Roadmap
- Building strong fundamentals across **Strings, Hash Tables, Arrays, and Two Pointers** in C++.
- Documenting clear **Time & Space Complexity** trade-offs for every solution (including optimal vs. brute-force notes where relevant).
- Expanding into **Sliding Window, Binary Search, Stacks/Queues, Linked Lists, Trees, Graphs, and Dynamic Programming**.
- Keeping `revisit` and `TODO` queues clean for mock interviews and technical assessments.

---

## How to Run the Tracker Locally
From the repository root:

```bash
python scripts/update_tracker.py