# 📦 DataPipe: Daily Sales Data Pipeline

**One command** collects daily sales from four stores, cleans up the messy parts, and adds only the **new orders** to one Excel file.

This is my project for the PythonGuruKool Data Engineering certificate. It started from a simple problem: every morning someone copies sales from four different sources into Excel by hand, and the numbers are never quite right.

---

## 🧾 What it does

Pune and Nagpur send **CSV files**. Mumbai and Nashik send their data through **APIs**. DataPipe handles all four in three steps, then writes a short report.

| Stage | What happens |
| --- | --- |
| **Extract** | Reads the CSV files and calls the store APIs |
| **Transform** | Cleans every row (dates, product names, quantities, prices). Bad rows are set aside with a reason |
| **Load** | Adds new orders to the `Sales` sheet and skips any `order_id` already there |
| **Report** | Rebuilds the `Summary` sheet and adds one line to `Run_History` |

### Problems it handles

- **Dates** in three formats (`2026-11-01`, `01/11/2026`, `01-11-2026`) become one format
- **Product names** like ` sugar `, `TEA` and `tea` become `Sugar` and `Tea`
- **Bad values** such as negative quantities, zero prices, impossible dates like `31-02-2026` and missing IDs are rejected
- **Duplicates** inside one file are rejected, and orders already in Excel are skipped on the next run
- **A missing or unreachable source** does not stop the run. That store is marked as `FAILED` and the status becomes `PARTIAL`

---

## 🗂️ Project structure

```
Daily_Sales_Data_Pipeline/
├── main.py              # runs all four steps in order
├── sources.py           # settings and the list of stores
├── extract.py           # reads CSV files and calls the APIs
├── transform.py         # cleans and checks each row
├── load.py              # writes the Sales and Rejected sheets
├── report.py            # writes the Summary and Run_History sheets
├── requirements.txt     # requests and openpyxl
├── data/
│   ├── pune.csv
│   └── nagpur.csv
└── datapipe_output.xlsx # created on the first run
```

---

## 📊 The Excel file

| Sheet | What it holds |
| --- | --- |
| **`Sales`** | Every clean order, with a calculated `amount` |
| **`Rejected`** | Every bad row, with the reason it was rejected |
| **`Summary`** | Total revenue, then revenue by store and by product, highest first |
| **`Run_History`** | One line for each time the program has run |

---

## ⚙️ Setup

You need **Python 3** and the two packages in `requirements.txt`.

Download or clone this repository, then open the project folder in a terminal:

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

---

## ▶️ Run it

Run the command from **inside the project folder**, because the CSV paths are relative to it.

```bash
python main.py
```

A normal run looks like this:

```
Step 1/4: Extracting data
Pune: 7 rows read
Nagpur: 5 rows read
Mumbai: 3 rows read
Nashik: 3 rows read
Step 2/4: Cleaning data
Step 3/4: Loading into Excel
Step 4/4: Writing report
==================================================
 DATAPIPE RUN REPORT
 Status         : SUCCESS
 Rows read      : 18
 Loaded         : 10
 Rejected       : 8
 Skipped        : 0
 Failed sources : None
==================================================
```

> [!NOTE]
> Mumbai and Nashik come from the live store APIs, so the first run needs an internet connection.

**Running it again is safe.** Orders already in the `Sales` sheet are skipped, so nothing gets counted twice.

> [!WARNING]
> If `datapipe_output.xlsx` is open in Excel, the program **cannot save**. It asks you to close the file and run it again.

---

## 🧪 Checking the results

I ran the project four times in a row to check the behaviour. Start with no `datapipe_output.xlsx`, and run `python main.py` after each step:

| Run | Change before this run | Status | Rows read | Loaded | Rejected | Skipped | Failed sources |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **1** | None | **SUCCESS** | 18 | 10 | 8 | 0 | None |
| **2** | None | **SUCCESS** | 18 | 0 | 8 | 10 | None |
| **3** | Add `PUN-1006,2026-11-02,Oil,1,165` to the end of `data/pune.csv` | **SUCCESS** | 19 | 1 | 8 | 10 | None |
| **4** | Rename `data/nagpur.csv` to `data/nagpur_old.csv` | **PARTIAL** | 14 | 0 | 6 | 8 | Nagpur |

After Run 4, the `Summary` sheet shows a total revenue of **2165**. Rename `nagpur_old.csv` back to `nagpur.csv` when you're done.

---

## 🖼️ Screenshots

**Sales** (`Sales` sheet, after Run 4)

![Sales sheet](screenshots/sales.png)

**Rejected** (`Rejected` sheet, after Run 4)

![Rejected sheet](screenshots/rejected.png)

**Summary** (`Summary` sheet, after Run 4)

![Summary sheet](screenshots/summary.png)

**Run_History** (`Run_History` sheet, after Run 4)

![Run_History sheet](screenshots/run_history.png)

---

## 🛠️ Built with

- **Python 3**
- [requests](https://pypi.org/project/requests/) for calling the store APIs
- [openpyxl](https://pypi.org/project/openpyxl/) for reading and writing Excel files
