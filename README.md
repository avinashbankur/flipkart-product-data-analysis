# Flipkart Product Data Analysis

## Overview

This project analyzes Flipkart product data using Python, Pandas, NumPy, Matplotlib, and Seaborn.

The notebook covers data inspection and cleaning, feature engineering, product and category analysis, pricing and discount analysis, brand analysis, rating analysis, and comparison of Flipkart Advantage products with non-Advantage products.

## Objectives

- Understand the structure and quality of the Flipkart product dataset.
- Handle missing and inconsistent values appropriately.
- Validate product identifiers and price fields.
- Create useful analytical features from the original dataset.
- Analyze product categories, brands, prices, discounts, and ratings.
- Examine rating availability and its limitations.
- Compare Flipkart Advantage and non-Advantage products.
- Communicate findings through tables and visualizations.

## Data Cleaning and Preparation

The notebook includes the following steps:

- Inspected the dataset structure, columns, and unique values.
- Evaluated missing values.
- Filled missing brand values with `No Brand`.
- Converted `crawl_timestamp` to datetime.
- Converted `overall_rating` to numeric values.
- Represented `No rating available` as missing values rather than zero.
- Checked product identifiers and treated `uniq_id` as the unique record identifier.
- Checked for suspicious or invalid price values.
- Retained missing price values rather than introducing artificial values.
- Created discount-related features.

## Feature Engineering

The project creates several analytical features, including:

- `discount_amount`
- `discount_percentage`
- `discount_status`
- `top_category`
- `second_category`
- `product_name_length`
- `description_length`
- `image_count`
- `rating_available`

These features support deeper analysis of product pricing, discounts, categories, and customer ratings.

## Analysis Performed

### Product and Category Analysis
- Product counts by top-level category.
- Retail price distributions.
- Discounted price distributions.
- Discount percentage distributions.
- Category-level price comparisons.
- Category-level discount comparisons.

### Brand Analysis
- Top 10 brands by number of products.
- Average retail and discounted prices for major brands.
- Average discount percentage by brand.
- Brand rating analysis with a minimum rated-product threshold.
- Rating availability across brands.
- Price positioning of major brands.

### Rating Analysis
- Percentage of products with an available rating.
- Distribution of product ratings.
- Average ratings by category.
- Comparison of rated and unrated products by price.
- Relationship between discount percentage and rating.
- Discussion of the reliability of rating comparisons when sample sizes are small.

### Flipkart Advantage Analysis

The notebook compares Flipkart Advantage and non-Advantage products using:

- Product count and percentage.
- Average retail price.
- Average discounted price.
- Average discount percentage.
- Rating availability.
- Category coverage.

The notebook's final analysis reports that Flipkart Advantage products represent 3.93% of the dataset, with higher rating availability but lower average discount percentage than non-Advantage products.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
flipkart-product-data-analysis/
├── flipkart_analysis.ipynb
├── data/
│   └── flipkart.csv
├── README.md
└── requirements.txt
```

## How to Run

1. Clone the repository.
2. Install the required Python packages.
3. Place the dataset in the expected `data/` location or update the dataset path in the notebook.
4. Open `flipkart_analysis.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the cells from top to bottom.

Example installation:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## Key Outcome

This project demonstrates a practical end-to-end exploratory data analysis workflow using e-commerce product data. It combines data-quality decisions, feature engineering, descriptive statistics, segmentation, pricing analysis, brand analysis, rating analysis, and business-oriented comparisons.
