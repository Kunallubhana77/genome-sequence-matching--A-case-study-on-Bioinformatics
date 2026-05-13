# 🧬 Genome Pattern Searcher

A high-performance C++ implementation for efficient pattern matching in genomic sequences using **Suffix Arrays** and **Binary Search**.

---

## 🌟 Overview

The **Genome Pattern Searcher** is designed to process genomic data and provide fast search capabilities. By constructing a suffix array of the target genome, the tool enables logarithmic-time searches for any sub-pattern, making it ideal for biological sequence analysis.

## ✨ Features

- **🚀 Suffix Array Construction**: Efficiently generates all suffixes of a given genome sequence.
- **🔍 Binary Search Optimization**: Finds pattern occurrences in $O(m \log n)$ time (where $n$ is genome length and $m$ is pattern length).
- **📊 Frequency Analysis**: Reports the total number of times a pattern appears in the sequence.
- **✅ User-Friendly Interface**: Simple CLI for inputting sequences and viewing results.

## 🛠️ Tech Stack

- **Language**: C++
- **Algorithms**: Suffix Array, Binary Search, Lexicographical Sorting

## 🚀 Getting Started

### Prerequisites
- A C++ compiler (e.g., `g++`, `clang`, or MSVC).

### Installation & Run

1. **Clone the repository**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/dsamini.git
   cd dsamini
   ```

2. **Compile the program**:
   ```bash
   g++ main.cpp -o genome_search
   ```

3. **Execute the tool**:
   ```bash
   ./genome_search
   ```

## 📖 Usage Example

```text
Enter Genome Sequence: BANANA
Enter Pattern to Search: ANA

Pattern found in suffixes: ✅
ANA
ANANA
Frequency: 2
```

## 🧠 How it Works

1.  **Suffix Array**: The program creates all possible suffixes of the input string and sorts them lexicographically.
2.  **Binary Search**: Since the suffixes are sorted, we can use binary search to locate the range of suffixes that start with the target pattern.
3.  **Frequency**: The size of this range gives the frequency of the pattern in the genome.

## 📁 Project Structure

- `main.cpp`: Core implementation of the algorithm.
- `Non Text Magic Design for Presentations.pdf`: Project presentation/documentation.
- `ppt.txt`: Link to the interactive presentation.

## 🔗 Resources

- **Presentation Link**: [View on Canva](https://canva.link/wjhpccu4qrzojbc)

---

### 👤 Author
**Kunal Lubhana**

---
*Developed as part of a Data Structures and Algorithms (DSA) mini-project.*
