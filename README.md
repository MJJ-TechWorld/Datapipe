<h1 align="center">Daily Sales Data Pipeline</h1>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.x-blue?logo=python&logoColor=white" alt="Python 3">
  <img src="https://img.shields.io/badge/openpyxl-excel-green" alt="openpyxl">
  <img src="https://img.shields.io/badge/requests-api-orange" alt="requests">
</p>

<p align="center">
  <b>Four stores. Four formats. One clean Excel file.</b><br>
  Run one command and get the day's sales, cleaned, deduplicated and summarised.
</p>

---

## ✨ What it does

Two stores send CSV files and two expose APIs. This project pulls all four together and keeps one workbook that **never counts the same order twice**.

| | |
| --- | --- |
| 🧹 **Cleans messy data** | Mixed date formats, stray spaces, `TEA` vs `tea`, negative quantities, impossible dates |
| 🚫 **Rejects bad rows safely** | Nothing is deleted. Every bad row goes to `Rejected` with the reason |
| 🔁 **Safe to rerun** | Orders already in `Sales` are skipped, so running twice changes nothing |
| 🧯 **Keeps going when a source fails** | One store down doesn't stop the others. The run is marked `PARTIAL` |
| 📊 **Summary and history** | Revenue by store and by product, plus a log line for every run |

---

## 🔄 How a run works

```
 Pune CSV ─┐
 Nagpur CSV┼─► Extract ─► Transform ─► Load ─► Report
 Mumbai API┤                │            │        │
 Nashik API┘           bad rows       Sales    Summary
                      separated    Rejected   Run_History
```

1. **Extract**: read the CSV files and call the APIs.
2. **Transform**: clean every row. Bad rows are set aside with a reason.
3. **Load**: add new orders to `Sales`, and write bad rows to `Rejected`.
4. **Report**: rebuild `Summary` and add a line to `Run_History`.

---

## 📁 Project layout

```
Daily_Sales_Data_Pipeline-main/
├── main.py                 # runs the four steps in order
├── sources.py              # store list, output file name, column names
├── extract.py              # reads CSVs and calls the APIs
├── transform.py            # cleans and validates each row
├── load.py                 # writes Sales and Rejected
├── report.py               # writes Summary and Run_History
├── requirements.txt
├── data/
│   ├── pune.csv
│   └── nagpur.csv
└── datapipe_output.xlsx    # created on the first run
```

---

## ⚙️ Setup

You need **Python 3**.

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

---

## ▶️ Run it

> [!IMPORTANT]
> Run the command from **inside the project folder**. The CSV paths are relative, so running from anywhere else marks the CSV stores as failed.

```bash
python main.py
```

<details>
<summary><b>👀 See a normal run's output</b></summary>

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

</details>

> [!TIP]
> If `datapipe_output.xlsx` is open in Excel, Windows won't let the script save. It will tell you to close the file and run again.

---

## 📚 The workbook

| Sheet | What's in it |
| --- | --- |
| **Sales** | Clean orders, with `amount` = qty × price |
| **Rejected** | Bad rows as they arrived, plus the reason |
| **Summary** | Total revenue, then by store and by product, highest first |
| **Run_History** | One line per run: time, status, counts, failed sources |

A few details I cared about:

- **Duplicates are checked against the file itself**, not just the current run. Running twice never doubles the revenue.
- **Rejected rows don't pile up.** The same bad row isn't written again on later runs.
- **Saves are safe.** The workbook is written to a `.tmp` file first and then swapped in, so a crash can't leave a half-written file.

---

## 🧪 Testing

I tested with the sample CSVs in `data/`. The live APIs weren't reachable from my test environment, so the two API stores were tested with responses in the same format.

| Run | Change before run | Status | Read | Loaded | Rejected | Skipped | Failed |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Fresh workbook | ✅ SUCCESS | 18 | 10 | 8 | 0 | None |
| 2 | None | ✅ SUCCESS | 18 | 0 | 8 | 10 | None |
| 3 | Added `PUN-1006` to `pune.csv` | ✅ SUCCESS | 19 | 1 | 8 | 10 | None |
| 4 | Renamed `nagpur.csv` | ⚠️ PARTIAL | 14 | 0 | 6 | 8 | Nagpur |

After run 4, the summary total is **2165**. Rename `nagpur_old.csv` back to `nagpur.csv` afterwards.

---

## 🖼️ Screenshots

**Sales**
![Sales sheet](screenshots/sales.png)

**Rejected**
![Rejected sheet](screenshots/rejected.png)

**Summary**
![Summary sheet](screenshots/summary.png)

**Run_History**
![Run_History sheet](screenshots/run_history.png)

---

## 🛠️ Built with

**Python 3** · **requests** · **openpyxl**
