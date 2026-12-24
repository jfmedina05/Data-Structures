# Data Structures & Algorithms

### A310: Problem Solving with Data | Indiana University Bloomington

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

A comprehensive collection of programming assignments, laboratory exercises, algorithm implementations, data science applications, and machine learning projects completed for **A310: Problem Solving with Data** at Indiana University Bloomington during Fall 2026.

This repository documents my progression from fundamental data structures and algorithmic reasoning to applied data science, graph-based optimization, and deep learning.

---

## Overview

The coursework emphasizes understanding the underlying implementation, computational efficiency, and practical applications of data structures and algorithms rather than relying exclusively on existing libraries.

Major areas of study include:

- Data structures and abstract data types
- Object-oriented programming
- Recursion and algorithm design
- Searching, sorting, and computational complexity
- Graph algorithms and shortest-path optimization
- Numerical computing and exploratory data analysis
- Supervised and unsupervised machine learning
- Recommendation systems
- Natural language processing
- Neural networks and sequence-to-sequence learning

---

## Repository Structure

```text
Data-Structures/
│
├── Assignment 01/
│   ├── Lab 01/
│   ├── Turtle_Drawing/
│   ├── Warmups 01/
│   └── README.md
│
├── Homework/
│   ├── 02 BST (on paper)/
│   ├── 03 AVL, Heap (on paper)/
│   ├── 04 Implementing Heap/
│   ├── 05 Semester Projects/
│   ├── 06 Three Problems/
│   ├── 07 Midterm Review/
│   ├── 08 Apeltsin 3, 4/
│   ├── 09 Group Comparisons/
│   ├── 10 Binary Classification/
│   ├── 11 Unsupervised Learning/
│   ├── 12 Recommendation Systems/
│   ├── 13 Data Science in Other Languages/
│   └── 14 Numsense!/
│
├── Labs/
│   ├── Lab 02/
│   ├── Lab 03/
│   ├── Lab 04/
│   ├── Lab 05/
│   ├── Lab 06/
│   ├── Lab 07/
│   ├── Lab 08/
│   ├── Lab 09/
│   ├── Lab 10/
│   ├── Lab 11/
│   ├── Lab 12/
│   └── Lab 13/
│
├── Semester Project/
│   ├── Stage 01 - Project Proposal/
│   ├── Stage 02 - Exploratory Data Analysis/
│   └── Stage 03 - Presentation & Defense/
│
├── A310 Final Exam Code/
│   ├── A310_Final_Exam_Shortest_Path.ipynb
│   └── a310_final_exam_shortest_path.py
│
├── .gitignore
└── README.md
```

| Directory | Description |
|---|---|
| [Assignment 01](./Assignment%2001) | Python fundamentals, linked structures, and introductory programming exercises |
| [Homework](./Homework) | Data structures, algorithms, statistical reasoning, and machine learning assignments |
| [Labs](./Labs) | Hands-on laboratory exercises and computational implementations |
| [Semester Project](./Semester%20Project) | English-to-French neural machine translation project |
| [Final Exam Code](./A310%20Final%20Exam%20Code) | Weighted shortest-path optimization using Dijkstra's algorithm |

---

## Featured Projects

### 1. Neural Machine Translation — English to French

[Explore Project](./Semester%20Project)

Developed an English-to-French neural machine translation model using a sequence-to-sequence encoder-decoder architecture with Long Short-Term Memory (LSTM) networks.

The project explores the complete machine learning development lifecycle, including dataset acquisition, exploratory analysis, preprocessing, model development, training, validation, testing, and performance evaluation.

#### Project Architecture

```text
English Input Sentence
         │
         ▼
Text Preprocessing & Tokenization
         │
         ▼
Embedding Layer
         │
         ▼
LSTM Encoder
         │
         ▼
Attention Mechanism
         │
         ▼
LSTM Decoder
         │
         ▼
Softmax Output
         │
         ▼
French Translation
```

#### Dataset

The project uses the English–French sentence-pair dataset from the Tatoeba Project, distributed through ManyThings.

- **Original dataset:** 240,521 sentence pairs
- **Version 1 dataset:** 20,000 sentence pairs
- **Version 2 dataset:** 100,000 sentence pairs
- **Data format:** Parallel English and French text
- **Dataset source:** [ManyThings](https://www.manythings.org/anki/)
- **Original source:** [Tatoeba](https://tatoeba.org/)

#### Project Development Stages

| Stage | Description |
|---|---|
| [Stage 01 — Project Proposal](./Semester%20Project/Stage%2001%20-%20Project%20Proposal) | Problem definition, project selection, and proposed methodology |
| [Stage 02 — Exploratory Data Analysis](./Semester%20Project/Stage%2002%20-%20Exploratory%20Data%20Analysis) | Dataset acquisition, preprocessing, integrity checks, and exploratory analysis |
| [Stage 03 — Presentation & Defense](./Semester%20Project/Stage%2003%20-%20Presentation%20%26%20Defense) | Model implementation, training, evaluation, optimization, and comparative analysis |

#### Model Improvements

The second model iteration introduced several improvements over the original encoder-decoder implementation:

- Expanded dataset from 20,000 to 100,000 sentence pairs
- Improved multilingual text preprocessing
- Preservation of accented characters, apostrophes, and hyphens
- Dataset splitting based on unique English sentences
- Explicit checks for data leakage between dataset partitions
- Separate English and French tokenizers
- Attention-enabled encoder-decoder architecture
- Dropout regularization
- Early stopping and model checkpointing
- Adaptive learning-rate reduction
- Gradient clipping
- BLEU-based translation quality evaluation

#### Model Performance

| Metric | Version 1 | Version 2 |
|---|---:|---:|
| Dataset size | 20,000 | 100,000 |
| Training token accuracy | 68.02% | 88.53% |
| Best validation token accuracy | 41.73% | 69.96% |
| Testing token accuracy | 41.96% | **68.43%** |
| Exact-match accuracy | 0.00% | **16.00%** |

Version 2 achieved a **26.47 percentage-point improvement in testing token accuracy** compared with Version 1.

Additional translation evaluation for Version 2:

| Evaluation Metric | Score |
|---|---:|
| BLEU-1 | 60.51 |
| BLEU-2 | 50.36 |
| BLEU-4 | 34.92 |

Token accuracy measures individual token predictions under teacher forcing, rather than the percentage of completely correct sentence translations. Exact-match accuracy was evaluated on 100 test sentence pairs, while BLEU scores were calculated using a sample of up to 200 unique test inputs.

Because dataset size, preprocessing, architecture, and splitting methodology changed between versions, the results represent an overall model comparison rather than a controlled experiment isolating individual improvements.

#### Technologies

Python, TensorFlow, Keras, Pandas, NumPy, Matplotlib, Scikit-learn, NLTK, and Google Colab.

---

### 2. Weighted Shortest-Path Optimization

[Explore Implementation](./A310%20Final%20Exam%20Code)

Implemented a weighted shortest-path algorithm using **Dijkstra's algorithm** and Python's `heapq` priority queue.

The objective was to identify the minimum-distance path through a two-dimensional grid containing obstacles while accounting for the different costs associated with horizontal, vertical, and diagonal movements.

#### Movement Costs

| Movement | Cost |
|---|---:|
| Horizontal | 1 |
| Vertical | 1 |
| Diagonal | √2 |

Unlike an unweighted approach that minimizes only the number of movements, the corrected implementation minimizes the total physical distance traveled.

#### Implementation Highlights

- Priority queue implementation using `heapq`
- Weighted graph traversal
- Minimum-cost path selection
- Obstacle detection
- Boundary validation
- Distance tracking using dictionaries
- Path reconstruction
- Console-based path visualization
- Automated verification and edge-case testing

#### Performance Comparison

| Metric | Original Algorithm | Weighted Algorithm |
|---|---:|---:|
| Number of movements | 9 | 9 |
| Diagonal movements | 8 | 4 |
| Horizontal movements | 1 | 5 |
| Total distance | 12.3137 | **10.6569** |

The weighted implementation reduces the total travel distance by approximately **13.45%** while maintaining the same number of movements.

#### Computational Complexity

For a grid containing `V` positions:

| Resource | Complexity |
|---|---|
| Time | O(V log V) |
| Space | O(V) |

#### Verification

The implementation includes tests for:

- Obstacle-containing maps
- Single-cell grids
- Horizontal paths
- Diagonal paths
- Blocked starting positions
- Blocked destinations
- Unreachable destinations

#### Source Files

- [Jupyter Notebook](./A310%20Final%20Exam%20Code/A310_Final_Exam_Shortest_Path.ipynb)
- [Python Implementation](./A310%20Final%20Exam%20Code/a310_final_exam_shortest_path.py)

---

## Coursework

### Introductory Programming

[Assignment 01](./Assignment%2001)

The introductory coursework reinforces Python fundamentals while introducing object-oriented programming, linked structures, recursion, and file-driven program execution.

Key concepts include:

- Classes, constructors, and objects
- Linked nodes and object references
- Recursive insertion and traversal
- File handling and instruction parsing
- Python Turtle graphics
- Conditional and sequential execution

---

### Homework Assignments

[Browse Homework](./Homework)

| Assignment | Topic | Primary Concepts |
|---|---|---|
| 02 | [Binary Search Trees](./Homework/02%20BST%20%28on%20paper%29) | Object-oriented programming, insertion, deletion, and tree ordering |
| 03 | [AVL Trees and Heaps](./Homework/03%20AVL%2C%20Heap%20%28on%20paper%29) | Self-balancing trees, rotations, and heap properties |
| 04 | [Implementing a Heap](./Homework/04%20Implementing%20Heap) | Array-based heaps, priority queues, and percolation |
| 05 | [Semester Projects](./Homework/05%20Semester%20Projects) | Applied programming and machine learning project exploration |
| 06 | [Three Problems](./Homework/06%20Three%20Problems) | Computational reasoning and problem decomposition |
| 07 | [Midterm Review](./Homework/07%20Midterm%20Review) | Algorithm analysis, code tracing, and data structures |
| 08 | [Apeltsin Chapters 3 & 4](./Homework/08%20Apeltsin%203%2C%204) | Data science case studies and analytical interpretation |
| 09 | [Group Comparisons](./Homework/09%20Group%20Comparisons) | Statistical reasoning and comparative analysis |
| 10 | [Binary Classification](./Homework/10%20Binary%20Classification) | Supervised learning and classification |
| 11 | [Unsupervised Learning](./Homework/11%20Unsupervised%20Learning) | Unlabeled data exploration and machine learning |
| 12 | [Recommendation Systems](./Homework/12%20Recommendation%20Systems) | Data-driven recommendation techniques |
| 13 | [Data Science in Other Languages](./Homework/13%20Data%20Science%20in%20Other%20Languages) | Alternative programming languages for data science |
| 14 | [NumSense!](./Homework/14%20Numsense%21) | Data science and machine learning concepts |

---

### Laboratory Exercises

[Browse Labs](./Labs)

The laboratory exercises provide hands-on experience implementing algorithms, exploring computational methods, manipulating data, and applying machine learning techniques.

| Laboratory | Area of Study |
|---|---|
| [Lab 01](./Assignment%2001/Lab%2001) | Linked structures and recursion |
| [Lab 02](./Labs/Lab%2002) | Python programming and computational exercises |
| [Lab 03](./Labs/Lab%2003) | Data structures and algorithmic reasoning |
| [Lab 04](./Labs/Lab%2004) | Binary Search Tree implementation |
| [Lab 05](./Labs/Lab%2005) | NumPy and multidimensional arrays |
| [Lab 06](./Labs/Lab%2006) | Applied computational problem solving |
| [Lab 07](./Labs/Lab%2007) | Python programming and data analysis |
| [Lab 08](./Labs/Lab%2008) | Applied data-oriented exercises |
| [Lab 09](./Labs/Lab%2009) | Computational data science exercises |
| [Lab 10](./Labs/Lab%2010) | Applied analytical exercises |
| [Lab 11](./Labs/Lab%2011) | Applied data science and machine learning coursework |
| [Lab 12](./Labs/Lab%2012) | Natural language processing |
| [Lab 13](./Labs/Lab%2013) | Alternative project exploration |

---

## Core Technical Concepts

### Data Structures

| Data Structure | Concepts Practiced |
|---|---|
| Linked Lists | Nodes, references, insertion, and traversal |
| Binary Search Trees | Searching, insertion, deletion, and ordering |
| AVL Trees | Balance factors, tree height, and rotations |
| Binary Heaps | Heap properties, insertion, removal, and percolation |
| Priority Queues | Priority-based processing and minimum-cost selection |
| Graphs | Weighted traversal and shortest-path optimization |
| NumPy Arrays | Multidimensional indexing, slicing, reshaping, and manipulation |

### Algorithms and Software Development

- Recursive algorithm design
- Searching and sorting
- Tree traversal
- Tree balancing
- Heap operations
- Dijkstra's shortest-path algorithm
- Time and space complexity analysis
- Object-oriented programming
- Debugging and code tracing
- Test-case development
- Technical documentation

### Data Science and Machine Learning

- Data acquisition and preprocessing
- Exploratory data analysis
- Statistical reasoning
- Data visualization
- Binary classification
- Unsupervised learning
- Recommendation systems
- Natural language processing
- Neural network development
- LSTM networks
- Attention mechanisms
- Model evaluation and optimization

---

## Algorithm Complexity Reference

| Data Structure | Search | Insertion | Deletion |
|---|---|---|---|
| Linked List | O(n) | O(1)* | O(n) |
| Binary Search Tree | O(h) | O(h) | O(h) |
| AVL Tree | O(log n) | O(log n) | O(log n) |
| Binary Heap | O(n) | O(log n) | O(log n)** |

\* Linked-list insertion is O(1) when the required insertion position or node reference is already known.

\** Binary heap deletion refers to removing the root or deleting an element at a known index. Locating an arbitrary element may require O(n) time.

For a Binary Search Tree, `h` represents the height of the tree. A balanced tree has a height of O(log n), while a highly skewed tree may have a height of O(n).

These comparisons demonstrate how the selection of an appropriate data structure directly affects algorithm performance and scalability.

---

## Technologies & Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Numerical Computing | NumPy |
| Data Analysis | Pandas |
| Data Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow, Keras |
| Natural Language Processing | NLTK |
| Development Environments | Jupyter Notebook, Google Colab, Visual Studio Code |
| Visualization and Learning Tools | Python Tutor, Python Turtle |
| Version Control | Git, GitHub |

---

## Getting Started

### Prerequisites

- Python 3
- Git
- Jupyter Notebook or Google Colab

### Clone the Repository

```bash
git clone https://github.com/jfmedina05/Data-Structures.git
cd Data-Structures
```

### Install Common Dependencies

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow nltk jupyter
```

Individual assignments may require additional dependencies or supporting datasets.

### Run Jupyter Notebooks

```bash
jupyter notebook
```

Navigate to the desired assignment, laboratory exercise, or project notebook.

### Run the Shortest-Path Implementation

```bash
python "A310 Final Exam Code/a310_final_exam_shortest_path.py"
```

### Run the Neural Machine Translation Project

Navigate to the `Semester Project` directory and open the corresponding exploratory analysis or model development notebook.

Google Colab with GPU acceleration is recommended for neural network training. Dataset paths may need to be adjusted depending on the execution environment.

---

## Learning Outcomes

Through this coursework, I strengthened my ability to:

1. Design and implement fundamental and advanced data structures.
2. Translate theoretical algorithms into functional software solutions.
3. Evaluate computational efficiency through time and space complexity.
4. Apply graph algorithms to weighted optimization problems.
5. Process, manipulate, and analyze structured and unstructured data.
6. Develop and evaluate machine learning and deep learning models.
7. Identify model limitations and implement iterative improvements.
8. Verify software behavior through systematic testing.
9. Communicate technical findings through documentation and visualization.
10. Apply computational thinking to real-world engineering problems.

These competencies provide a foundation for continued work in software engineering, artificial intelligence, cloud computing, data science, and intelligent systems engineering.

---

## Academic Information

| | |
|---|---|
| **Course** | A310 — Problem Solving with Data |
| **Institution** | Indiana University Bloomington |
| **School** | Luddy School of Informatics, Computing, and Engineering |
| **Semester** | Fall 2026 |
| **Primary Language** | Python |
| **Status** | Completed |

---

## Author

### Jaiden Medina

**B.S. in Computer Engineering — Spring 2027**  
**Accelerated M.S. in Intelligent Systems Engineering — Spring 2028**  
Indiana University Bloomington

Minors in Mathematics and Intelligent Systems Engineering

> **Mission: Build technology that improves people's lives.**

I am passionate about applying software engineering, intelligent systems, data science, and automation to solve meaningful engineering challenges and develop technology with a positive real-world impact.

[![Portfolio](https://img.shields.io/badge/Portfolio-4285F4?style=flat-square&logo=googlechrome&logoColor=white)](https://www.jaidenmedina.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jaiden-medina/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/jfmedina05)

---

## Acknowledgments & Academic Integrity

This repository documents coursework completed at Indiana University Bloomington and serves as an academic and professional portfolio of my development in data structures, algorithms, data science, and machine learning.

Course-provided materials, external datasets, textbook examples, and referenced implementations remain attributable to their respective authors and institutions.

Students referencing this repository are responsible for complying with their institution's academic integrity policies and any applicable course restrictions.

---

<p align="center">
  Developed by <a href="https://github.com/jfmedina05">Jaiden Medina</a> | Indiana University Bloomington | Fall 2026
</p>
