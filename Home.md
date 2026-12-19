# cpp-dsa-solutions-leetcode Wiki

Welcome to the **cpp-dsa-solutions-leetcode** wiki!  
Here you can find the project roadmap, current status, coding conventions, and automation notes for C++ Data Structures & Algorithms solutions.

## Author & Contact
- **Name:** Avijeet Paul
- **Email:** avijeetpaul100@gmail.com / avijeetpaul@icloud.com
- **Phone:** +91-9038332435
- **GitHub:** `https://github.com/AvijeetPaulKolkata`

## Project Overview
- **Language:** C++
- **Focus:** LeetCode problem solving, complexity analysis (`TC` / `SC`), and topic-wise progress tracking
- **Repo:** `https://github.com/AvijeetPaulKolkata/cpp-dsa-solutions-leetcode`

## Current Status
- Problem solutions are organized into `####-problem-slug` folders.
- `README.md` progress tables are synced automatically between `<!---LeetCode Topics Start-->` and `<!---LeetCode Topics End-->`.
- Revisit and `TODO` markers are preserved across syncs so manual study notes are not overwritten.

## Conventions
- **Complexity comments:** Include `// TC: ... SC: ...` in the `.cpp` file so metadata extraction stays consistent.
- **Revisit flags:** Add concise notes such as `revisit with two-pointer; TODO: O(1) space` when a problem needs another pass.
- **Topics:** Prefer official tags in the problem's Markdown when available; fallback heuristics handle untagged entries.

## Automation & Workflow
- Tracker updates run via `scripts/update_tracker.py`.
- GitHub Actions supports both `on: push` and `workflow_dispatch` for manual re-syncs.

## Roadmap
- [ ] Expand topic coverage across Strings, Hash Tables, Sliding Window, Trees, Graphs, and DP
- [ ] Add multiple approaches (brute force, better, optimal) where helpful for interview prep
- [ ] Keep revisit queues clear before mock interviews and coding assessments
- [ ] Add dedicated wiki pages for patterns and templates (e.g., Binary Search, Two Pointers, KMP)

## Suggested Wiki Pages
- `Home` — Overview, status, and roadmap
- `Complexity-and-Notes-Guide` — `TC`/`SC` and `revisit` formatting rules
- `Automation-and-Actions` — How `update_tracker.py` and workflows behave
- `Interview-Checklist` — Quick revision list by topic