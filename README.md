<div align="center">

# ⚡ DNS Benchmark

**Python CLI tool for benchmarking public, city-level, and country-level DNS servers using a local SQLite database and real-time latency testing.**

<img width="1000" height="737" alt="{EDA7287F-1136-483E-BF82-563FA90BBFA9}" src="https://github.com/user-attachments/assets/29ee480a-4104-492a-8659-52a307e37b55" />


[![Language: Python](https://img.shields.io/badge/Language-Python%203-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Database: SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

[Overview](#-overview) • [Features](#-features) • [Project Structure](#-project-structure) • [Installation](#-installation) • [Usage](#-usage) • [License](#-license)

</div>

---

## 📖 Overview

**DNS Benchmark** is a cross-platform Python CLI application that detects your current network location (country and city) and benchmarks DNS resolvers stored in a local SQLite database (`data/DNS.db`) against a curated list of websites. It helps you identify the fastest and most reliable DNS servers for your specific region.

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **🌍 Geolocation Detection** | Automatically detects your public IP, country code, and city via API client (`src/api_client.py`) |
| **🗄️ Local DNS Database** | Queries `data/DNS.db` for Top global DNS servers, city-specific resolvers, and country-specific resolvers |
| **⏱️ Real-Time Benchmarking** | Measures resolution latency across multiple target domains using `dnspython` (`src/benchmark.py`) |
| **🖥️ Interactive CLI Menu** | Clean terminal UI (`src/ui.py`) showing available resolver counts per category |

---

## 📂 Project Structure

```text
dnsbenchmark/
├── data/
│   └── DNS.db             # SQLite database of global & regional DNS servers
├── src/
│   ├── api_client.py      # Public IP & geolocation lookup
│   ├── benchmark.py       # DNS resolution timing & comparison engine
│   ├── config.py          # Target websites configuration
│   ├── database.py        # SQLite queries for top, city, and country DNS lists
│   ├── ui.py              # Terminal banners, menus, and formatting
│   └── utils.py           # Shared helper utilities
├── main.py                # Application entry point
├── requirements.txt       # Python dependencies
├── LICENSE                # MIT License
└── README.md              # Project documentation
```

---

## 🛠️ Prerequisites

- **Python 3.8+**
- `pip` package manager

---

## 🚀 Installation & Usage

### 1. Clone the repository
```bash
git clone https://github.com/christopherrissardi/dnsbenchmark.git
cd dnsbenchmark
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the benchmark
```bash
python main.py
```

Select an option from the interactive menu (`TOP DNS`, `City DNS`, or `Country DNS`) to run latency tests and view the fastest resolvers.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

<div align="center">

Made with ☕ by [**Christopher Rissardi**](https://github.com/christopherrissardi)

</div>
