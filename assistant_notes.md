# Assistant Notes: Exploring Airbnb market trends

Date: 2025-10-08

This document collects all assistant-generated content so far: the full use-case problem, the concise assignment questions, and the current todo list.

---

## 1) Use-case problem (detailed)

Background
Airbnb listings in a mid-sized city have been growing rapidly. Local planners, property managers, and hosts want evidence about price dynamics, demand patterns, and how listing features (room type, location, amenities) affect revenue. You have been given two dataset files from a recent scrape: `airbnb_price.csv` (historical listing prices and attributes) and `airbnb_room_type.xlsx` (room type mappings and additional metadata). Your job is to analyze the market, produce actionable insights, and propose data-driven recommendations.

Objectives
- Explore and describe the short- and medium-term trends in nightly prices and listing availability.
- Identify factors associated with higher prices and occupancy.
- Segment the market (e.g., by room type, neighborhood, and host type) and quantify differences.
- Build a simple predictive model for nightly price (or occupancy proxy) and validate it.
- Deliver a reproducible analysis with clear visualizations and an executive summary.

Dataset assumptions
- `airbnb_price.csv` contains listing-level rows and columns such as: listing_id, date, nightly_price, minimum_nights, availability_30 (or availability_365), number_of_reviews, latitude, longitude, neighborhood, host_id, host_is_superhost (or similar), room_type_id, and other listing attributes.
- `airbnb_room_type.xlsx` maps `room_type_id` to descriptive room_type (e.g., Entire home/apt, Private room, Shared room) and may include additional columns such as typical_capacity or description.
- Dates are in YYYY-MM-DD format, prices are numeric (USD), and missing values may exist.
- If occupancy is not available, use proxies such as booking-inferred occupancy from availability or review frequency.

Tasks (ordered, with suggested deliverables)
1. Data ingest & cleaning (deliverable: cleaned dataset notebook)
   - Load `airbnb_price.csv` and `airbnb_room_type.xlsx`.
   - Merge datasets on `room_type_id`.
   - Standardize column names, convert to proper types (dates, numeric), and handle missing values (document choices).
   - Create derived fields: month, weekday, price_per_guest (if capacity available), log_price, and occupancy_proxy.
2. Exploratory data analysis (deliverable: EDA notebook & key plots)
   - Global price trend: time series of median/mean nightly_price over the dataset period (daily or monthly).
   - Distribution of prices overall and by room type.
   - Heatmap or map of average price by neighborhood (or lat/lon bins).
   - Seasonality: show month-of-year and day-of-week effects on price and availability.
   - Check relationships: price vs. number_of_reviews, price vs. minimum_nights, price vs. host_is_superhost.
3. Market segmentation (deliverable: segmentation report & plots)
   - Compare price and occupancy proxy by room type, neighborhood, and host type.
   - Quantify differences (e.g., percent difference, effect sizes).
   - Create 2–3 representative listing archetypes with expected price ranges.
4. Predictive modeling (deliverable: simple model notebook + performance summary)
   - Build a baseline model to predict nightly_price (regression) using features: room_type, neighborhood (or cluster), host_experience (number_of_reviews), amenities count (if available), minimum_nights, and seasonality features.
   - Suggested models: baseline linear regression (with log-price), regularized regression (Ridge), and a simple tree (RandomForest) for non-linear effects.
   - Train/test split: time-aware split if predicting future prices; otherwise random split with cross-validation.
   - Report metrics: MAE, RMSE, and R^2 (on original and log scale as appropriate). Include feature importance or coefficients.
5. Actionable recommendations & executive summary (deliverable: 1-page summary + slides)
   - Based on findings, recommend pricing strategies (e.g., dynamic pricing windows), target neighborhoods for investment, and host-level improvements (e.g., aiming for superhost).
   - Include limitations and data quality caveats.

Deliverables checklist
- Jupyter notebook(s) with reproducible code and narrative (cleaning, EDA, modeling).
- A folder `figures/` with labeled plots exported as PNGs.
- A one-page executive summary (PDF or markdown).
- Optional: an interactive map or dashboard (e.g., Folium/Plotly) for neighborhood-level exploration.

Evaluation rubric (60 points total)
- Data cleaning & reproducibility (10 points)
  - Proper loading, type conversions, documented assumptions, and reproducible steps (virtual env or requirements).
- Exploratory analysis (15 points)
  - Clear, correct visualizations and coherent interpretation.
- Segmentation & insights (10 points)
  - Meaningful segments and quantified differences with business interpretation.
- Predictive model (15 points)
  - Correct setup, reasonable baseline model, proper evaluation, and clear presentation of performance.
- Presentation & recommendations (10 points)
  - Concise executive summary, actionable recommendations, and notes on limitations.

Extensions / challenge problems (pick 1–2)
- Dynamic pricing simulation: Use historical price and occupancy proxy to propose a simple rule-based or ML-based dynamic pricing policy and simulate revenue uplift.
- Causal question: Estimate the causal effect of being a "superhost" on price using propensity score matching or difference-in-differences (if there is time-based host change data).
- Demand forecasting: Predict occupancy (or bookings) by neighborhood-week using time-series models (Prophet, SARIMA, or XGBoost with lag features).
- Anomaly detection: Identify unusual price drops or outlier listings (possible spam or seasonal promos) and explain them.
- Dashboard: Build a small Streamlit app showing neighborhood filters, price trends, and model-suggested prices.

Assumptions & notes
- If key columns are missing (e.g., occupancy), clearly state the substitute proxy and rationale.
- Neighborhood geocoding: If `neighborhood` is sparse or missing, do clustering on (lat, lon) to create location segments.
- Sensitive info: do not publish host personal data; anonymize host_id in outputs if needed.

---

## 2) Assignment-style questions (concise)

1. Data understanding and cleaning
- Load `airbnb_price.csv` and `airbnb_room_type.xlsx`. Briefly describe each column, its type, and any cleaning required. List at least three data-quality issues you found and how you fixed them.

2. Price summary and trends
- Compute the daily and monthly median nightly price across the dataset. Plot the monthly median price time series and describe any trends or change points you observe.
- Calculate the distribution (histogram and log-histogram) of nightly prices. Report the 5-number summary (min, Q1, median, Q3, max) and the percentage of listings above $200/night.

3. Room type and neighborhood analysis
- Merge room type metadata into the price dataset. For each room type (Entire home, Private room, Shared room):
  - Report median price, median number of reviews, and median availability_30.
  - Plot boxplots of price by room type and interpret the differences.
- For the top 5 neighborhoods by number of listings, report average nightly price and average availability_30.

4. Seasonality and day-of-week effects
- Derive month and day-of-week from the date column. Create plots showing average nightly price by month and by day-of-week. Which months and weekdays have the highest prices?

5. Price drivers and correlations
- Compute the Pearson correlation matrix for numeric features (price, number_of_reviews, minimum_nights, availability_30, etc.). Which variables correlate most with price?
- Fit a simple linear regression predicting log(price) using room_type, minimum_nights, number_of_reviews, and availability_30. Report coefficients and which features are significant.

6. Market segmentation
- Cluster listings by geographic location (latitude/longitude) into 6 clusters (k-means). For each cluster, report median price and predominant room type.
- Create a table comparing median price and availability_30 across the clusters.

7. Predictive modeling (baseline)
- Split the data into training (80%) and testing (20%). Train a Ridge regression (or RandomForest) to predict nightly price. Use features: room_type (one-hot), neighborhood (or cluster), number_of_reviews, minimum_nights, availability_30, and month.
- Report MAE, RMSE, and R^2 on the test set. Include a short interpretation of model performance and potential improvements.

8. Business recommendation
- Based on your analysis, provide 3 specific recommendations for a new host entering the market to maximize occupancy-adjusted revenue (e.g., choose room type, adjust minimum nights, target neighborhoods, suggested price range).

9. Robustness and limitations
- Describe two limitations of your analysis (data-related or methodological) and how they could bias results. Suggest one additional dataset or field that would materially improve the analysis.

Bonus / stretch problems
- Detect outlier listings with unusually low prices relative to neighborhood and room type. Provide a short list of candidate listings and possible explanations.
- Build a simple rule-based dynamic pricing heuristic (e.g., increase price by X% on weekends and high-demand months) and estimate expected revenue uplift over the dataset period using your occupancy proxy.

---

## 3) Current todo list (at time of export)

- [x] Draft use-case problem
- [ ] Add solution skeleton
- [ ] Create grading rubric & extensions
- [ ] Export notes (in-progress -> completed by this file)

---

End of notes.
