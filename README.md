# Coders of Delhi | Social Network Recommendation System

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![JSON](https://img.shields.io/badge/Data-JSON-555555)
![Dependencies](https://img.shields.io/badge/External%20Libraries-None-brightgreen)

A **pure Python social network analysis and recommendation project** that explores user relationships and page preferences to suggest **People You May Know** and **Pages You Might Like**. The project uses Python's built-in data structures and JSON support—**without Pandas, NumPy, or machine learning libraries**.

## Project Overview

This project uses a fictional social platform called **CodeBook — The Social Media for Coders** to demonstrate the data-processing steps behind simple social recommendations. It begins with loading JSON records, then cleans inconsistent data and builds two recommendation approaches:

- **Friend recommendations:** suggest people connected through mutual friends.
- **Page recommendations:** suggest pages liked by users with overlapping interests.

The implementation is organized as four Jupyter notebooks, each focusing on one stage of the workflow.

## Features

- Load and explore social-network data stored in JSON.
- Display users, friend IDs, liked pages, and page information.
- Clean records with missing names, duplicate friend IDs, inactive users, and duplicate page IDs.
- Recommend potential friends using **friends-of-friends** and mutual-friend counts.
- Recommend pages using a basic **collaborative-filtering** approach based on overlapping liked pages.
- Rank suggestions by their calculated scores.
- Practice Python dictionaries, sets, lists, loops, functions, sorting, and file I/O.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Python 3 | Data processing and recommendation logic |
| Jupyter Notebook | Interactive implementation and examples |
| JSON | Input datasets and cleaned data |
| Python standard library | JSON loading/writing and data manipulation |

**No third-party Python packages are required for the recommendation logic.** A Jupyter environment is needed to open and run the `.ipynb` notebooks.

## Repository Structure

```text
Coders-of-Delhi/
├── README.md
└── Coders of Delhi/
    ├── 01_Welcome to CodeBook/
    │   ├── 01_Introduction.ipynb
    │   └── codebook_data.json
    ├── 02_Cleaning and Structuring the Data/
    │   ├── 02_data_cleaning.ipynb
    │   ├── 1744982058041-data.json
    │   ├── 1744982165888-data2.json
    │   └── 1744982232429-cleaned_data2.json
    ├── 03_Finding People You May Know/
    │   ├── 03_people_you_may_know.ipynb
    │   └── 1744984530632-massive_data.json
    ├── 04_Finding Pages You Might Like/
    │   ├── 04_pages_you_might_like.ipynb
    │   └── 1744984530632-massive_data.json
    └── Coders_of_Delhi.pdf
```

## Project Workflow

### 1. Data Loading and Exploration

The first notebook loads data from JSON and displays user profiles, friendships, liked pages, and available pages. Each user record includes an ID, a name, friend IDs, and liked page IDs.

```json
{
  "id": 1,
  "name": "Amit",
  "friends": [2, 3],
  "liked_pages": [101]
}
```

**Notebook:** [`01_Introduction.ipynb`](Coders%20of%20Delhi/01_Welcome%20to%20CodeBook/01_Introduction.ipynb)

### 2. Data Cleaning and Preprocessing

The second notebook defines `clean_data(data)` to:

1. Remove users whose names are empty or whitespace-only.
2. Remove duplicate entries from each user's friend list.
3. Remove users with neither friends nor liked pages.
4. Deduplicate pages by page ID.

This prepares a more consistent dataset for downstream analysis.

**Notebook:** [`02_data_cleaning.ipynb`](Coders%20of%20Delhi/02_Cleaning%20and%20Structuring%20the%20Data/02_data_cleaning.ipynb)

### 3. People You May Know — Friend Recommendations

The `find_people_you_may_know(user_id, data)` function uses a **friends-of-friends** strategy:

1. Find the target user's direct friends.
2. Explore the friends of those users.
3. Exclude the target user and existing direct friends.
4. Count how often each candidate appears through mutual connections.
5. Rank candidates by mutual-friend count, highest first.

**Example from the project explanation:** Amit and Sara are not directly connected, but both know Priya. Sara is therefore a potential connection for Amit.

```text
People You May Know for User 1: [4]
```

**Notebook:** [`03_people_you_may_know.ipynb`](Coders%20of%20Delhi/03_Finding%20People%20You%20May%20Know/03_people_you_may_know.ipynb)

### 4. Pages You Might Like — Page Recommendations

The `find_pages_you_might_like(user_id, data)` function implements a simple **user-based collaborative-filtering** idea:

1. Represent each user's liked pages as a set.
2. Compare the target user's likes with those of other users.
3. Count the pages liked in common as a similarity score.
4. Accumulate scores for pages the target user has not liked.
5. Sort candidate pages by their accumulated scores.

A higher score indicates greater overlap with the users who liked the suggested page. The notebook returns **`(page_id, score)` tuples**, including zero-score candidates.

**Example saved in the notebook:**

```text
[(103, 2), (105, 1), (107, 1), (104, 0), ...]
```

**Notebook:** [`04_pages_you_might_like.ipynb`](Coders%20of%20Delhi/04_Finding%20Pages%20You%20Might%20Like/04_pages_you_might_like.ipynb)

## Getting Started

### Prerequisites

- Python 3
- Jupyter Notebook, JupyterLab, or an editor that can open `.ipynb` files

### Clone the Repository

```bash
git clone https://github.com/Sankethks27/Coders-of-Delhi.git
cd Coders-of-Delhi
```

### Open the Notebooks

Open the repository in your Jupyter environment and work through the numbered notebooks in order:

1. `01_Introduction.ipynb`
2. `02_data_cleaning.ipynb`
3. `03_people_you_may_know.ipynb`
4. `04_pages_you_might_like.ipynb`

**Important:** Some notebook code cells refer to short local filenames such as `data.json`, `data2.json`, and `massive_data.json`. The repository includes corresponding datasets with different uploaded filenames. Before executing the cells, update the file paths to match the JSON files in each notebook's folder (or make local copies with the expected filenames). The final page-recommendation notebook also contains an extra cell with `)`; skip or remove that cell when running the notebook.

## Dataset

The project uses JSON objects containing:

| Field | Description |
| --- | --- |
| `users` | List of user records |
| `id` | Unique user identifier |
| `name` | User's name |
| `friends` | IDs of connected users |
| `liked_pages` | IDs of pages liked by the user |
| `pages` | List of page IDs and names |

The larger JSON dataset included in the recommendation folders contains **30 users and 27 pages**.

## Key Learnings

- Reading, inspecting, and writing JSON with Python.
- Data cleaning and deduplication using dictionaries and sets.
- Representing social connections and analyzing mutual friends.
- Implementing rule-based recommendation algorithms without external ML packages.
- Computing similarity scores from user interactions.
- Sorting and interpreting ranked recommendations.

## Limitations and Future Improvements

This is a learning-focused, notebook-based implementation rather than a deployed recommendation service. Potential improvements include:

- Standardize dataset filenames and paths across all notebooks.
- Validate references to friends and pages before making recommendations.
- Filter out page recommendations with a score of zero.
- Add unit tests and handle edge cases such as missing IDs or empty interactions.
- Compare different similarity measures, such as Jaccard similarity.
- Add a command-line interface or API for requesting recommendations.

## Author

**[Sankethks27](https://github.com/Sankethks27)**

Project repository: [Coders-of-Delhi](https://github.com/Sankethks27/Coders-of-Delhi)

---

*Built to explore how everyday Python data structures can power social-network recommendations.*

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
