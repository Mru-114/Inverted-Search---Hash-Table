🔍 Inverted Search (C Project)

📌 Overview

This project implements an Inverted Search system in C that indexes words from multiple files and enables efficient searching of those words across the files.



⚙️ Features
* Create inverted index from input files
* Search word across multiple files
* Display file names and word occurrences
* Efficient lookup using data structures



🧠 Working
1. Read input files
2. Extract and store words
3. Build inverted index (word → file mapping)
4. Search keyword
5. Display matching files and counts



💻 Requirements

* GCC Compiler
* C Programming


▶️ How to Run
1. Compile:

   ```bash
   gcc *.c -o inverted_search
   ```
2. Run:

   ```bash
   ./inverted_search file1.txt file2.txt
   ```
3. Enter word to search and view results



📊 Example

```bash
Search: hello
Found in:
file1.txt → 3 times
file2.txt → 1 time
```



🚀 Future Scope
* Case-insensitive search
* Support for large datasets
* Add GUI for better usability



👤 Author

Mrunal
