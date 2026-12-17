# Data Acquisition & Preprocessing (数据采集与预处理)

> **A Practical Python & Jupyter Notebook Course Repository for Data Acquisition and Preprocessing**  
> Companion repository for *Python Data Preprocessing (Micro-course Edition)* (*《Python数据预处理（微课版）》*, by Wang Jing, Posts & Telecom Press)

---

## 📚 Overview

This repository provides hands-on teaching notebooks and real-world case studies for the *Data Acquisition & Preprocessing* course. Powered by **Python** and **Jupyter Notebook**, it walks learners through the full data pipeline—from web scraping and multi-source I/O (Excel, CSV, JSON, MySQL) to data cleaning, transformation, merging, and visualization.

### Key Highlights
* **Tool-Driven Workflow**: Built on mainstream Python data and scraping libraries including `requests`, `lxml`, `pandas`, `numpy`, `sqlalchemy`, `jieba`, `wordcloud`, `matplotlib`, `seaborn`, and `prettytable`.
* **Real-World Scenarios**: Features live web data from Maoyan Movies, Douban Top 250, Classical Chinese Poetry, and JD.com product reviews, alongside structured business datasets (job postings, sales, weather, and music records).
* **End-to-End Pipeline**: Connects raw HTTP/JSONP requests → structured parsing & cleaning → relational merging → console table formatting (`PrettyTable`) and high-resolution visualizations (histograms, KDE plots, and 900 DPI word clouds).

---

## 📂 Repository Structure

```text
Data-Preprocessing/
├── 第二章 - pandas入门.ipynb                       # Series & DataFrame creation, indexing, sorting, filtering
├── 第三章 - 数据获取.ipynb                         # Reading/writing XLSX, CSV, TXT, JSON, and MySQL databases
├── 第四章 - 数据合并.ipynb                         # concat (horizontal/vertical), merge (joins), combine_first
├── 第五章 - 数据清洗.ipynb                         # Missing values, duplicates, outlier detection (Hist + KDE)
├── 第六章 - 数据变换.ipynb                         # Type casting, string extraction, formatting, mapping & apply
├── 期中考试.ipynb                                  # Midterm lab: end-to-end student grade processing & CSV export
├── 案例1：电影、名言数据爬取.ipynb                 # Case Study 1: Maoyan, Douban & Classical Poetry scraping
├── 案例2：京东评论爬取+评论词云图生成.ipynb        # Case Study 2: JD.com JSONP scraping, jieba & 900 DPI word cloud
└── data/                                          # Sample datasets & generated outputs (CSV / PNG)
```

---

## 🚀 Core Real-World Case Studies

### 1️⃣ Box Office & Movie Scraping (Maoyan Top 10 / Top 100)
* **Scenario**: Automatically collecting movie titles, cast lists, release dates, and ratings from Maoyan's Top 100 board.
* **Key Techniques**: Custom HTTP headers with `requests.get()` + XPath extraction via `lxml.etree.HTML()` + polite crawling using randomized delays (`time.sleep(random.uniform(1, 3))`).
* **Deliverables**: Multi-page pagination, prefix stripping (`主演：`, `上映时间：`), and structured export to `maoyan_top100.csv`.
* **📎 Notebook**: [案例1：电影、名言数据爬取.ipynb](./案例1：电影、名言数据爬取.ipynb)

---

### 2️⃣ Multi-Field Movie Extraction (Douban Top 250)
* **Scenario**: Scraping rich metadata across all 10 pages of Douban's Top 250 movies for downstream analysis and cross-platform merging.
* **Key Techniques**: Dynamic pagination (`start=0..225`) + XPath parsing + regular expression extraction (`re.search()`) for directors and actors + batch whitespace normalization.
* **Deliverables**: Cleanly parsed fields (title, director, cast, year, country, genre, rating, vote count, and quote) exported to `douban_top250.csv`.
* **📎 Notebook**: [案例1：电影、名言数据爬取.ipynb](./案例1：电影、名言数据爬取.ipynb)

---

### 3️⃣ Classical Poetry Scraping & Matrix Formatting (`PrettyTable`)
* **Scenario**: Collecting thematic classical Chinese quotes (e.g., Spring Festival poems) and rendering publication-grade console tables.
* **Key Techniques**: XPath extraction + NumPy array indexing & stacking (`np.arange()`, `np.stack()`, `np.transpose()`) + `PrettyTable` grid formatting.
* **Sample Output**:
```text
+------+--------------------------------------------------+----------------------------------+
| 序号 |                       名言                       |               出处               |
+------+--------------------------------------------------+----------------------------------+
|  1   |         爆竹声中一岁除，春风送暖入屠苏。         |          王安石《元日》          |
|  2   |             愿得长如此，年年物候新。             |        卢照邻《元日述怀》        |
+------+--------------------------------------------------+----------------------------------+
```
* **📎 Notebook**: [案例1：电影、名言数据爬取.ipynb](./案例1：电影、名言数据爬取.ipynb)

---

### 4️⃣ E-Commerce Review Mining & Word Cloud (JD.com)
* **Scenario**: Harvesting 1,000 customer reviews from a trending JD.com smartphone listing for text mining and visual sentiment overview.
* **Key Techniques**: JSONP callback stripping & `json.loads()` parsing + Chinese word segmentation (`jieba.cut()`) + word frequency counting (`collections.Counter`).
* **Deliverables**: Structured review archive (`jd_comments.csv`) and a high-resolution **900 DPI** Chinese word cloud rendered with `wordcloud` and `matplotlib`.
* **📎 Notebook**: [案例2：京东评论爬取+评论词云图生成.ipynb](./案例2：京东评论爬取+评论词云图生成.ipynb)

---

## 📖 Curriculum Modules Overview

| Module | Topics Covered | Practical Exercises |
| :--- | :--- | :--- |
| **Pandas Fundamentals** | `Series` & `DataFrame` creation, attributes, `loc`/`iloc`, CRUD, sorting, filtering | Student gradebook management |
| **Multi-Source Data I/O** | `read_excel`, `read_csv`, `read_table`, `read_json`, MySQL via `SQLAlchemy` & `PyMySQL` | Multi-format export & SQL table CRUD |
| **Data Merging** | Horizontal/vertical `concat`, SQL-style `merge` (`left`/`right`/`inner`/`outer`), `combine_first` | Brand sales, student records & NetEase Music datasets |
| **Data Cleaning** | `dropna`/`fillna`, `duplicated`/`drop_duplicates`, range filtering, histogram + KDE outlier plots | Online job postings & movie rating cleaning |
| **Data Transformation** | `astype`, `to_numeric`, `round`, percentage & thousand-separator formatting, `replace`, `apply` | Sales growth formatting, BMI, score & weather grading |
| **Midterm Lab** | End-to-end `Series` → `DataFrame` workflow, indexing, aggregation, sorting & CSV verification | Class midterm score processing |

---

## 🛠️ Environment Setup

### Install Dependencies
```bash
pip install requests lxml pandas numpy openpyxl xlrd pymysql sqlalchemy jieba wordcloud matplotlib seaborn prettytable
```

### How to Run
* **Run Locally**:
  ```bash
  jupyter notebook
  ```
  Then open any `.ipynb` file from the Jupyter dashboard.
* **Run Online (Recommended)**:
  Upload the `.ipynb` files directly to **Google Colab** or **Kaggle** for zero-setup execution.

> **Tip**: Before running the I/O and preprocessing notebooks locally, update the sample file paths (e.g., `./data/...`) and your local MySQL credentials where applicable.

---

## 🎓 Learning Path & Pedagogical Advantages

### Recommended Learning Path
1. **Foundations**: Start with *Pandas Fundamentals* and *Data I/O* to get comfortable with tabular structures and file/database pipelines.
2. **Core Preprocessing**: Progress through *Data Merging → Data Cleaning → Data Transformation* to master real-world dirty data handling.
3. **Applied Scraping & NLP**: Run *Case Studies 1 & 2* to practice HTTP status codes, XPath selectors, polite rate-limiting (`time.sleep`), and custom Chinese stopword filtering.

### Comparison with Traditional Instruction

| Dimension | Traditional Approach | This Repository's Approach |
| :--- | :--- | :--- |
| **Data Acquisition** | Static toy spreadsheets with no collection context | Live web scraping (`requests` + `lxml`/JSONP) and MySQL integration |
| **Cleaning & Merging** | Manual spreadsheet edits prone to human error | Reproducible, scriptable Pandas pipelines for missing values, duplicates, and multi-table joins |
| **Text Mining & Visuals** | Plain-text console dumps with limited interpretability | Automated Chinese tokenization (`jieba`), distribution/KDE plots, and 900 DPI word clouds |

---

## 🤝 Contributing

Contributions from educators, students, and developers are warmly welcome! Feel free to submit a pull request or open an issue with new preprocessing cases (e.g., Bilibili danmaku cleaning, social media trend analysis) or improvements.

## 📄 License

This project is open-sourced for educational purposes. Feel free to use and adapt it with attribution.
