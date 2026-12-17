# DBMS Visualizer

An interactive web app for two of the trickiest DBMS topics: **B+ tree indexing** and **normalization**. It's a single HTML file with no libraries and no build step.

**Live demo:** https://basuwu69.github.io/dbms-visualizer/

## B+ Tree

- Insert keys one at a time or in a batch, and watch leaf splits, internal splits and root growth happen live.
- Choose the order (3 to 6). Changing it rebuilds the same keys so you can compare tree shapes.
- Search animates the root-to-leaf path and explains each comparison.
- Leaves are linked left to right, as in a real database index, for fast range scans.
- A step-by-step log explains every split, plus live stats: keys, height, node count and leaf fill factor.
- Undo, reset, and "add 10 random" for quick experiments.

## Normalization checker

Enter attributes and functional dependencies (`A, B -> C` or `AB -> C`) and get:

- **Candidate keys**, found by pruning attributes that must or cannot be in a key, then testing combinations with attribute closure.
- **Prime attributes** and the **minimal (canonical) cover**.
- The **highest normal form** (1NF, 2NF, 3NF or BCNF), with the exact dependency that breaks the next form.
- **3NF synthesis**, which is lossless and dependency preserving.
- **BCNF decomposition**, which is lossless, using projected dependencies.
- **Attribute closure** of any set you type, with a superkey check.

Five presets cover the classic textbook cases: transitive dependency, partial dependency, the Student–Course–Teacher BCNF example, an already-BCNF table, and R(ABCDE).

## Run locally

Open `index.html` in any browser. Nothing to install.
