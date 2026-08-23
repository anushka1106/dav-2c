# Data Processing with Pandas

This project demonstrates how to read, clean, and save data from multiple sources using **Pandas**.

## 📌 Features
- Read data from:
  - CSV file (`data.csv`)
  - Excel file (`data1.xlsx`, Sheet1)
  - Online CSV (GitHub-hosted dataset)
- Handle missing values:
  - Forward fill (`ffill`) for text data
  - Backward fill (`bfill`) for Excel data
  - Drop rows with missing values in web data
- Save processed data into:
  - `processed_text.csv`
  - `processed_excel.xlsx`

## 🚀 Usage
1. Clone this repository or copy the script.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
