# 🏨 Hotel Booking Demand: Data Cleaning & Exploratory Data Analysis

## 📌 Project Overview
An end-to-end data cleaning and exploratory data analysis (EDA) project examining over **119,000 booking records** across a **City Hotel** (Lisbon) and a **Resort Hotel** (Algarve) in Portugal. The goal is to uncover cancellation drivers, seasonal pricing patterns, and customer booking behaviors to support hotel revenue management decisions.

* **Dataset Source:** [Hotel Booking Demand on Kaggle]([https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand]) *(excluded from repository due to file size; download `hotel_bookings.csv` directly from Kaggle to run locally)*
* **Tools Used:** Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`), Jupyter Notebook

---

## 🧹 Data Cleaning & Preprocessing
* **Handled Missing Values:** Dropped `company` (94% missing), imputed missing `agent` IDs with `-1`, filled missing `country` entries with `'unknown'`, and removed 4 rows missing `num_children`.
* **Data Types & Feature Engineering:** Converted `reservation_status_date` to `datetime`, cast `num_children` to integer, created `total_guests` and `total_nights` columns, and binned `lead_time` into actionable booking windows (`0–7 Days` to `1+ Year`).
* **Removed Anomalies & Duplicates:** Filtered out 180 invalid bookings with `0` total guests, removed extreme `adr` price outliers (`-6.38` and `5400`), and dropped ~31,987 exact duplicate rows—resulting in a clean dataset of **87,217 unique records**.

---

## 📊 Key Findings & Visuals

### 1. City Hotels Face Higher Cancellation Risk
* **City Hotels** account for the majority of total bookings and experience a **30.1% cancellation rate**, compared to **23.5%** at **Resort Hotels**.

![Booking & Cancellation Counts](images/countplot.png)

### 2. Strong Summer Surge & Pricing Crossover
* Completed guest arrivals peak in **July and August** and hit their lowest point between **November and January**.
* While City Hotels charge higher nightly rates throughout most of the year (**~€85–€128**), Resort Hotel prices surge in late summer, peaking at **~€183 in August** (nearly 4x its January low of **~€49**).

![Monthly ADR Trend](images/lineplot.png)

### 3. Early Bookings Carry Significantly Higher Cancellation Risk
* Overall cancellation rates climb steadily from **8.4%** for last-minute bookings (`0–7 Days`) to **40.8%** for bookings made over a year in advance (`1+ Year`), with City Hotel cancellations surpassing **50%** in the `1+ Year` window.

![Cancellation Rate by Lead Time](images/barplot.png)

### 4. Online Travel Agencies Drive Volume—and Cancellations
* **Online TAs** generate the largest booking volume (~51,600) but suffer a **35.4% cancellation rate**, whereas **Direct** (**14.7%**) and **Corporate** (**12.1%**) bookings are more than twice as reliable.

### 5. Resort Guests Stay Longer Than City Travelers
* Overall completed stays average **3.48 nights** (median **3 nights**), with Resort Hotel guests staying longer on average (**4.20 nights**, middle 50% spanning **2–7 nights**) than City Hotel guests (**2.98 nights**, spanning **2–4 nights**).

![Length of Stay Distribution](images/boxplot.png)

---

## 💡 Business Recommendations
1. **Enforce Deposits for Long Lead Times:** Introduce partial or non-refundable deposits for reservations made more than 3 months in advance—especially at City Hotels, where cancellations exceed 50% at 1+ year lead times.
2. **Incentivize Direct Bookings:** Offer direct-booking perks (such as complimentary breakfast or room upgrades) to shift guests away from high-cancellation Online TAs (**35.4%**) toward reliable Direct bookings (**14.7%**).
3. **Optimize Seasonal Pricing & Stay Bundles:** Capitalize on Resort Hotel peak summer demand (**July–August**) with 5–7 night vacation packages, while running targeted promotions from **November to February** to boost winter occupancy.

---

## 📁 Repository Structure
```text
hotel-booking-eda/
├── images/                        # Exported high-resolution charts
├── notebooks/
│   └── hotel_booking.ipynb        # Complete data cleaning & EDA notebook
├── .gitignore                     # Ignores local CSV, .venv, and checkpoints
├── requirements.txt               # Python dependencies
└── README.md                      # Project documentation
```

---

## 🚀 How to Run Locally
1. Clone this repository:
   ```bash
   git clone [https://github.com](https://github.com/AMAN-PANDEY003/hotel-booking-eda)
   ```
2. Download `hotel_bookings.csv` from [Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) and place it in your working directory.
3. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
4. Open `notebooks/hotel_booking.ipynb` and run all cells.
