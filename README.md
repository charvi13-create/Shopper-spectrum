# Shopper-spectrum

## Customer Segmentation and Product Recommendations in E-Commerce

Shopper Spectrum is a Machine Learning-based e-commerce analytics project that analyzes customer purchasing behaviour to identify meaningful customer segments and provide personalized product recommendations.

The project uses RFM Analysis, K-Means Clustering, and Item-Based Collaborative Filtering to help businesses understand their customers, improve customer retention, and enhance the shopping experience.

---

## Project Objectives

The main objectives of Shopper Spectrum are:

- Analyze customer purchasing patterns using transaction data.
- Segment customers based on Recency, Frequency, and Monetary (RFM) analysis.
- Identify high-value, regular, occasional, and at-risk customers.
- Develop a product recommendation system using collaborative filtering.
- Build an interactive web application using Streamlit.

## Project Modules

### 1. Customer Segmentation

Customer segmentation is performed using RFM analysis.

The three RFM parameters are:

| Parameter | Description |
|---|---|
| Recency | Number of days since the customer's last purchase |
| Frequency | Total number of transactions made by the customer |
| Monetary | Total amount spent by the customer |

**Methodology:**

1. Calculate RFM values for each customer.
2. Standardize the RFM features.
3. Apply K-Means clustering.
4. Determine the optimal number of clusters using the Elbow Method and Silhouette Score.
5. Interpret and label the resulting customer segments.

**Expected Customer Segments:**

- High-Value Customers
- Regular Customers
- Occasional Customers
- At-Risk Customers

### 2. Product Recommendation System

The recommendation module uses Item-Based Collaborative Filtering.

**Methodology:**

1. Create a Customer-Product interaction matrix.
2. Calculate product similarities using Cosine Similarity.
3. Identify products with similar purchasing patterns.
4. Recommend the top five similar products based on the selected product.

## Exploratory Data Analysis (EDA)

The project includes the following analyses:

- Transaction volume by country.
- Top-selling products.
- Purchase trends over time.
- Monetary distribution per transaction and customer.
- RFM distributions.
- Elbow curve for cluster selection.
- Customer cluster profiles.
- Product similarity analysis.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| K-Means | Customer clustering |
| Cosine Similarity | Product recommendations |
| Streamlit | Web application |
| Google Colab | Development environment |

## Project Structure

```text
Shopper-Spectrum/
│
├── dataset/
│   └── online_retail.csv
│
├── notebooks/
│   └── shopper_spectrum.ipynb
│
├── models/
│   ├── customer_model.pkl
│   ├── scaler.pkl
│   └── recommender.pkl
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd Shopper-Spectrum
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the Dataset

Place the Online Retail dataset inside the `dataset/` directory.

### 5. Run the Jupyter Notebook

Open `notebooks/shopper_spectrum.ipynb` in Google Colab or Jupyter Notebook and execute the cells.

### 6. Run the Streamlit Application

```bash
streamlit run app.py
```

## Streamlit Application Features

The application provides two main functionalities:

### Customer Segmentation

- Input Recency in days.
- Input Frequency of purchases.
- Input Monetary value.
- Predict the customer's cluster.
- Display the corresponding customer segment.

### Product Recommendation

- Enter a product name.
- Generate recommendations.
- Display the five most similar products.

## Real-World Business Applications

- Customer segmentation for targeted marketing campaigns.
- Personalized product recommendations.
- Identification of at-risk customers for retention programs.
- Dynamic pricing strategies based on purchasing behaviour.
- Inventory management and stock optimization.

## Project Deliverables

1. Python Notebook containing preprocessing, EDA, RFM analysis, clustering, recommendations, and model evaluation.
2. Streamlit web application integrating both Machine Learning modules.
3. Trained models and supporting files.
4. Project documentation.

## Author

**Charvi Muramalla**

B.Tech – Computer Science and Engineering

## Project Information

**Project Title:** Shopper Spectrum – Customer Segmentation and Product Recommendations in E-Commerce

**Domain:** E-Commerce and Retail Analytics

**Problem Types:** Unsupervised Machine Learning and Collaborative Filtering

**Development Environment:** Google Colab

**Programming Language:** Python
