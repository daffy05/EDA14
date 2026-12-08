# 🏨 Hotel Bookings — Cancellation, Arrival Trends, Pricing & Lead Time Analysis

## 📌 Project Overview

This project focuses on data cleaning, feature engineering, and exploratory data analysis using the **Hotel Bookings Dataset** (`hotel_bookings.csv`).

The main objective is to understand cancellation behavior across hotel types, market segments, and booking lead times, analyze monthly hotel arrival trends, study Average Daily Rate (ADR) fluctuations, and identify outliers.

## 📂 Dataset Summary

- **Dataset:** `hotel_bookings.csv`
- **Notebook:** `task14.ipynb`

### 🔑 Key Columns

| Feature | Description |
|---|---|
| `hotel` | Hotel type |
| `is_canceled` | Booking cancellation indicator (1 = Canceled, 0 = Not Canceled) |
| `lead_time` | Number of days between booking and arrival |
| `adr` | Average Daily Rate |
| `market_segment` | Market segment the booking came from |
| `arrival_date_year` | Arrival year |
| `arrival_date_month` | Arrival month |
| `arrival_date_day_of_month` | Arrival day |
| `stays_in_week_nights` | Number of week nights booked |
| `stays_in_weekend_nights` | Number of weekend nights booked |
| `adults` | Number of adults |
| `children` | Number of children |
| `babies` | Number of babies |
| `country` | Guest country |
| `agent` | Booking agent ID |
| `company` | Company ID |

## 🛠️ Data Cleaning & Feature Engineering

The following operations were performed in `task14.ipynb`:

### 1. Data Inspection

- Displayed the first few rows using `head()`.
- Checked dataset dimensions using `shape`.
- Examined data types using `info()`.
- Generated summary statistics using `describe()`.

### 2. Missing Value Handling

Handled missing values in the following columns:

| Column | Replacement Value |
|---|---|
| `country` | `Unknown` |
| `agent` | `Unknown` |
| `company` | `Unknown` |
| `children` | `0` |

### 3. Total Stay (`total_stay`)

Created a new column by adding the number of week nights and weekend nights.

**Formula:**

`total_stay = stays_in_week_nights + stays_in_weekend_nights`

### 4. Total Guests (`total_guests`)

Created a new column to calculate the total number of guests in each booking.

**Formula:**

`total_guests = adults + children + babies`

### 5. Arrival Date Features

Created a new `arrival_date` column by combining the year, month name, and day columns.

Extracted two additional features:

- `arrival_year`
- `arrival_month`

### 6. Booking Status Label (`booking_status`)

Created a categorical booking status column by mapping `is_canceled` values.

| is_canceled | booking_status |
|---|---|
| 0 | Not Cancelled |
| 1 | Cancelled |

### 7. Lead Time Categories (`lead_time_category`)

Categorized booking lead time into six groups:

- `0-7 Days`
- `8-30 Days`
- `31-90 Days`
- `91-180 Days`
- `181-365 Days`
- `Above 365 Days`

## 🔎 Outlier Detection

Used the **Interquartile Range (IQR) method** to detect outliers.

A reusable function named `detect_outliers(data, column)` was created.

### IQR Method

| Step | Formula |
|---|---|
| Q1 | First Quartile (25th percentile) |
| Q3 | Third Quartile (75th percentile) |
| IQR | Q3 − Q1 |
| Lower Bound | Q1 − 1.5 × IQR |
| Upper Bound | Q3 + 1.5 × IQR |

**Outlier Condition:**

- Values below the lower bound.
- Values above the upper bound.

### Columns Used

1. **`lead_time`** – Identifies unusual booking lead times.
2. **`adr`** – Identifies unusual average daily rates.

The function displays Q1, Q3, IQR, lower bound, upper bound, and the total number of outliers.

## 📊 Visualizations & Key Insights

The following visualizations were created using Matplotlib and Seaborn.

### 1. Cancellation Rate by Hotel Type

<img width="1189" height="590" alt="download" src="https://github.com/user-attachments/assets/fec9a11b-a167-41ea-9e04-01c4e4fbe77b" />


### 2. Cancellation Rates Across Market Segments and Hotel Types

<img width="1389" height="590" alt="download" src="https://github.com/user-attachments/assets/ed2e7cbb-5dcd-4a11-82cf-20e963cc31f3" />


### 3. Monthly Hotel Arrival Trends

<img width="1389" height="590" alt="download" src="https://github.com/user-attachments/assets/44fa972c-2b5f-4ca4-b487-d6396a53b85d" />


### 4. Monthly Average Daily Rate (ADR) Fluctuations

<img width="1389" height="590" alt="download" src="https://github.com/user-attachments/assets/0545673e-f272-4ba3-9a6c-aafb9d7072b7" />


### 5. Monthly Arrivals by Hotel Type

<img width="989" height="590" alt="download" src="https://github.com/user-attachments/assets/7bbf47f1-f6e4-4249-a475-b85ca8842f86" />


### 6. Lead Time: Cancelled vs Non-Cancelled

<img width="1089" height="490" alt="download" src="https://github.com/user-attachments/assets/5b8c776a-23d9-42ed-8530-78996ea31be3" />


Also generated a summary table containing:

- Count
- Mean
- Median
- Minimum
- Maximum

### 7. Cancellation Rate by Booking Lead Time

A bar chart showing the cancellation percentage for each lead time category.

## 🚀 How to Run the Notebook

1. Clone this repository or download the project files.
2. Open `task14.ipynb` using Google Colab or Jupyter Notebook.
3. Upload `hotel_bookings.csv` to the working directory.
4. Install the required libraries if they are not already installed:

```bash
pip install pandas numpy matplotlib seaborn
```

5. Run all notebook cells in order.
6. View the data cleaning results, feature engineering, analysis summaries, and visualizations.

## 📁 Project Files

| File Name | Description |
|---|---|
| `task14.ipynb` | Jupyter Notebook containing data cleaning, feature engineering, exploratory analysis, and visualizations |
| `hotel_bookings.csv` | Original hotel bookings dataset |

## 🧰 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## ✅ Conclusion

This project demonstrates data cleaning, missing value handling, feature engineering, outlier detection, and exploratory data analysis using Python.

The analysis provides insights into hotel booking cancellations, monthly arrival patterns, pricing fluctuations, and the relationship between booking lead time and cancellation behavior.
