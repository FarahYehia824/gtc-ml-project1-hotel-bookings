# Hotel Bookings – Data Cleaning & Preprocessing

This project is part of **GTC ML Project 1** and focuses on preparing the **Hotel Bookings Dataset** for modeling.  
At this stage, the notebook covers **data cleaning, preprocessing, feature engineering, encoding categorical variables, and splitting the data into training and testing sets**.



## Project Overview
The dataset contains hotel booking information such as customer details, booking dates, number of guests, length of stay, and cancellation status.  
The main target variable is:

- **`is_canceled`** → indicates whether a booking was canceled (`1`) or not (`0`).

In this phase, the focus is on preparing the dataset for machine learning by handling missing values, creating new features, encoding categorical variables, and splitting the data.


## Steps Performed
1. **Data Cleaning**
   - Handled missing values.
   - Removed unnecessary/redundant columns.

2. **Feature Engineering**
   - Created new features such as `total_guests`, `total_nights`, `is_family`, `stay_duration_category`, `season`, etc.

3. **Encoding Categorical Variables**
   - Applied **Label Encoding** for `arrival_date_month`.
   - Applied **One-Hot Encoding** for other categorical variables.

4. **Train-Test Split**
   - Features (`X`) → all columns except `is_canceled`.  
   - Target (`y`) → `is_canceled`.  
   - Used an 80/20 split with stratification to keep class balance.



## Files in this Repository
- `hotel_bookings_analysis.ipynb` → Jupyter Notebook with all steps.  
- `hotel_bookings.csv` → The dataset.  
- `README.md` → Project description (this file).  



## Next Steps
The next phase will involve building and evaluating different machine learning models on this preprocessed dataset.
