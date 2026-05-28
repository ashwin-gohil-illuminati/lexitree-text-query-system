# 🌳 LexiTree - Text Query System

![C++](https://img.shields.io/badge/C++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Memory Management](https://img.shields.io/badge/Memory-Custom_Dynamic_Allocation-orange?style=for-the-badge)
![Data Structure](https://img.shields.io/badge/Data_Structure-N--ary_Tree-brightgreen?style=for-the-badge)
![Algorithm](https://img.shields.io/badge/Algorithm-Bitwise_Shift--Or-blueviolet?style=for-the-badge)

> A custom-built C++ search engine utilizing an N-ary tree indexing algorithm for rapid data retrieval. Features custom dynamic memory allocation, disk serialization for persistent caching, and bitwise pattern matching to achieve extremely low-latency queries across large text datasets.

---

## 💾 Core Data Generation & Storage Workflow

The foundational layer of the project focuses on efficient data ingestion, categorization, and disk-level sharding to prevent memory exhaustion and keep searches fast.

* **📥 Ingestion & Deduplication:** The system reads raw text inputs and immediately applies a lexicographical (alphabetical) sort. Redundant entries are filtered out while the data is still in memory. This ensures that the data hitting the disk is clean, sorted, and highly optimized.
* **🗂️ Horizontal Sharding:** Instead of dumping all the text into one massive, single file, the system intelligently splits the data into specific chunks based on alphabetical starting letters. This means if a user searches for a word starting with "A," the system only loads the "A" text files, drastically reducing the search space before the query even begins.

---

## ⚙️ The Indexing Engine & Query Workflow

The `QueryResolver` class is where the core logic lives. It transforms those sharded text files into a highly searchable memory structure, bypassing the need for slow, line-by-line text scanning.

* **🌲 N-ary Tree Construction:** When a search is initiated, the system does not just read strings. It builds a specialized N-ary index tree in memory. This tree maps the hierarchical relationships of the characters (e.g., 'c' connects to 'a', which connects to 't'), allowing the system to traverse a path to the result rather than scanning a list.
* **💽 Disk Serialization & Caching:** Building index trees takes computing power. To avoid the overhead of rebuilding these trees every time the program runs, the populated N-ary trees and their structural data are serialized directly to binary files on the disk. On subsequent runs, the system detects these cached binary structures and loads the ready-made trees straight into memory.
* **🛠️ Custom Dynamic Memory Allocation:** Managing memory efficiently is a critical component of this project. Because the index trees vary wildly in size, relying on static arrays would lead to either wasted RAM or buffer overflows. This project utilizes custom dynamic memory wrappers (`dynarr_alloc`, `dynarr_resize`, `dynarr_free`) to allocate the exact byte lengths needed on the heap, ensuring strict memory control and program stability.
* **⚡ Bitwise Search Execution:** To find exact string matches inside the loaded memory chunks, the system employs a bit-parallel search algorithm. Instead of comparing strings character by character, it translates the search pattern into binary masks and uses the CPU's native bitwise shifts to find matches instantly.

---

## 🚀 The "Jump" Indexing Engine

The standout feature of this search engine is its highly aggressive, custom traversal algorithm. Standard search mechanisms usually face a hard trade-off: use a linear search and sacrifice CPU speed, or build a massive, fully populated Trie and sacrifice massive amounts of RAM for empty nodes.

This project bypasses that trade-off by utilizing a **Sparse-to-Dense Memory Mapping** technique combined with **Localized Row Offsets**. This will become clearer as you read on. The result is the ability to drill down into a massive dataset and locate specific words in near O(1) time (meaning the lookup time remains constant regardless of the dataset's size), with an incredibly small memory footprint.

Here is how the traversal mechanism achieves this speed, using the query `_trapezie` (words starting with "trapezie") as an example.

### 1️⃣ The Fixed Roots (1st and 2nd Letters)
When the data is loaded into the heap, it is lexicographically sorted. The 1st and 2nd letters of the sorted words form the hard-coded base of the memory tree. When the query `_trapezie` is initiated, the engine instantly isolates the search space to the **[t][r]** node. The rest of the dictionary is entirely ignored.

### 2️⃣ The Sparse-to-Dense Translation (3rd Letter)
Within the **[t][r]** node, the engine needs to find the 3rd letter (**'a'**). A naive approach would allocate 26 memory pointers for every possible 3rd letter (a-z). However, because there are no words starting with "trb", "trc", or "trd", allocating 26 slots would waste heap memory. But words starting with "tra", "tre", and "tri" *do* exist. 

Instead, the engine dynamically allocates exact memory only for the letters that exist. To maintain instant lookup speed without a 26-slot array, the engine uses a **Translation Array**.
The absolute alphabet indices ('a'=0, 'e'=4, 'i'=8) are mapped to a compressed, dense memory index ('a'=0, 'e'=1, 'i'=2) since only those prefixes exist. When the engine reads the **'a'** in `_trapezie`, it checks the translation array, immediately calculates the precise memory offset, and jumps directly to the start of the "tra" block.

### 3️⃣ Localized Row Offsets (4th Letter)
Once inside the "tra" block, the engine reads the 4th letter (**'p'**). Instead of looping through "trace", "track", and "trade" to find "trap", the engine references a dynamically generated offset map.

During initialization, the engine recorded the exact row boundaries of the memory block for every 4th letter. It knows exactly which row the words containing "p" as the 4th letter start on, and which row they end on. The engine applies this offset and lands the memory pointer perfectly on the very first row of the "trap" cluster.

### 4️⃣ The Micro-Iteration Execution
Through pure memory offsets—and zero search loops—the engine has narrowed a massive dictionary down to a micro-cluster of just a few related words (e.g., *trap*, *trapeze*, *trapezie*, *trapper*).

Only at this absolute deepest layer does the engine finally iterate. It checks the first row (*trap*), moves to the second (*trapeze*), and hits the match on the third row (*trapezie*). By mathematically calculating the landing pad using index translation rather than string comparison, the engine reduces search times from thousands of iterations down to three.

## 🧠 Lexical Tree in the Heap

> **Architecture Visualization:** The diagram below illustrates how the lexicographically sorted data is structured within the heap, demonstrating the fixed roots and the dynamic sparse-to-dense memory mapping of the N-ary tree.
<img width="781" height="523" alt="lexitree" src="https://github.com/user-attachments/assets/b1e2be4b-9c9c-4930-9fbe-6f6ec14e828b" />

## 📊 Output

### Data representation in the system

> **System Data View:** The snapshot below displays how the data is internally represented and structured within the system before a query is executed.

<img width="322" height="206" alt="datarep" src="https://github.com/user-attachments/assets/7c77148c-6733-4ffa-9019-198e952d56bf" />


### The result bypassing several iterations

> **Query Execution:** This snapshot highlights the jump indexing in action, showing the console output where the engine bypasses standard iterations to land directly on the target word cluster.

<img width="252" height="80" alt="lexioutput" src="https://github.com/user-attachments/assets/7bec79e8-d910-4508-b699-2c1135c02c3a" />
