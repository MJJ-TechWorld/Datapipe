# 📦 DataPipe : Daily Sales Data Pipeline

**Four stores. Four formats. One clean Excel file.**

Every morning, sales arrive from Pune, Nagpur, Mumbai and Nashik in different shapes. Two send CSV files and two send data through an API. This project collects all of it with **one command**, cleans it, and keeps a single workbook where **the same order is never counted twice**.

```bash
python main.py
```

---

## ✨ Features

- 🧹 **Cleans messy data**: mixed date formats, extra spaces, `TEA` vs `tea`, negative quantities, impossible dates
- 🚫 **Keeps bad rows, never deletes them**: each one goes to the `Rejected` sheet with its reason
- 🔁 **Safe to rerun**: orders already in `Sales` are skipped, so running twice changes nothing
- 🧯 **Keeps going when a source fails**: one store down does not stop the others, and the run is marked `PARTIAL`
- 📊 **Summary and history**: revenue by store and by product, plus one log line for every run

---

## 🔄 How it works

The program runs four steps in order.

1. **📥 Extract**: reads `data/pune.csv` and `data/nagpur.csv`, and calls the Mumbai and Nashik APIs
2. **🧹 Transform**: cleans every row and sets aside the bad ones with a reason
3. **💾 Load**: adds new orders to `Sales` and writes bad rows to `Rejected`
4. **📈 Report**: rebuilds `Summary` and adds one line to `Run_History`

> [!NOTE]
> Duplicate checks look at the Excel file itself, not only the current run. That is why a second run adds nothing new.

---

## 🗂️ Project structure

```
Daily_Sales_Data_Pipeline/
├── main.py            # runs all four steps in order
├── sources.py         # output file name, API timeout, store list, column names
├── extract.py         # reads CSV files and calls the APIs
├── transform.py       # cleans and checks each row
├── load.py            # writes the Sales and Rejected sheets
├── report.py          # writes the Summary and Run_History sheets
├── requirements.txt   # requests, openpyxl
├── .gitignore         # keeps datapipe_output.xlsx out of Git
├── data/
│   ├── pune.csv
│   └── nagpur.csv
└── datapipe_output.xlsx   # created on the first run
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

## ▶️ Running it

> [!IMPORTANT]
> Run `main.py` from **inside the project folder**. The CSV paths are relative to it, so running from anywhere else marks the CSV stores as failed.

```bash
python main.py
```

A normal run prints:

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

> [!WARNING]
> If `datapipe_output.xlsx` is open in Excel, the file can't be saved. Close it and run the program again.

---

## 📚 The Excel workbook

| Sheet | What it holds |
| --- | --- |
| **Sales** | Every clean order, with `amount` = qty × price |
| **Rejected** | Every bad row, with the reason it was rejected |
| **Summary** | Total revenue, then revenue by store and by product, highest first |
| **Run_History** | One line per run: time, status, rows read, loaded, rejected, skipped, failed sources |

---

## 🧪 Expected results

Run in this order, starting with no `datapipe_output.xlsx`:

| Run | What changes first | Status | Read | Loaded | Rejected | Skipped | Failed sources |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **1** | Nothing | ✅ SUCCESS | 18 | 10 | 8 | 0 | None |
| **2** | Nothing | ✅ SUCCESS | 18 | 0 | 8 | 10 | None |
| **3** | Add `PUN-1006,2026-11-02,Oil,1,165` to `data/pune.csv` | ✅ SUCCESS | 19 | 1 | 8 | 10 | None |
| **4** | Rename `data/nagpur.csv` to `nagpur_old.csv` | ⚠️ PARTIAL | 14 | 0 | 6 | 8 | Nagpur |

After run 4, the Summary total revenue is **2165**. Rename `nagpur_old.csv` back to `nagpur.csv` when you're done.

---

## 🖼️ Screenshots

- 🛒 **Sales**: all clean orders after run 4
   <img width="1365" height="697" alt="sales" src="https://github.com/user-attachments/assets/a3ee0e1b-2b96-4da7-9aef-cb9363895931" />


- ❌ **Rejected**: all 8 bad rows with their reasons
   <img width="1366" height="698" alt="rejected" src="https://github.com/user-attachments/assets/fb127bb5-468b-4d0b-9fae-65b6089489a3" />


- 💰 **Summary**: total revenue and both breakdown tables
   <img width="1366" height="699" alt="summary" src="https://github.com/user-attachments/assets/27d1027f-9baf-4a0c-83a9-87c8075e698b" />


- 🕒 **Run_History**: one line for each run
   <img width="1366" height="694" alt="run_history" src="https://github.com/user-attachments/assets/a2bec9d6-854a-4a3a-9903-0a3ba9eb2b1d" />


---

🔹 **👨‍💻 Author**
MJJ-TechWorld

## 🛠️ Built with

**Python 3** · **requests** · **openpyxl**

---
