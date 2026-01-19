# Netflix vs Amazon Prime Content Analysis

Exploratory Data Analysis (EDA) comparing the content libraries of two streaming giants: Netflix and Amazon Prime Video. This project dives into content strategies, catalogue composition, and audience targeting.

## 📊 Key Findings

- **Content Strategy:** Netflix maintains a balanced library (69.6% Movies, 30.4% TV Shows), while Amazon Prime is heavily movie-focused (80.8% Movies).
- **Global Dominance:** The **United States** is the primary content producer for both platforms.
- **Data Quality:** Amazon Prime's dataset has significant gaps, with **93% of titles missing country data**, compared to only 9.4% missing in Netflix's data.
- **Library Size:** Amazon Prime boasts a larger total number of titles, but relies heavily on older back-catalog content.
- **Content Era:** Netflix focuses aggressively on "New Releases" (last 5 years), whereas Amazon Prime serves as a repository for "Classic" and "Modern" era films.

## 🛠️ Tools Used

- **Python 3.x**
- **Pandas** - Data manipulation and cleaning
- **Matplotlib & Seaborn** - Static visualizations
- **NumPy** - Numerical operations
- **Jupyter Notebook** - Interactive analysis environment

## 📁 Project Structure

```
netflix-amazon_prime-analysis/
├── data/               # Raw CSV datasets
├── notebooks/          # Jupyter notebooks for step-by-step analysis
├── visualizations/     # Generated charts and graphs (organized by topic)
├── requirement.txt     # Python dependencies
└── README.md           # Project documentation
```

## 🔍 Analysis Roadmap

The analysis is broken down into three focused notebooks:

**1. Count-Based Analysis** (`notebooks/1_count_based_analysis.ipynb`)
- Movies vs TV Shows distribution
- Total catalog size comparison
- Top 10 content-producing countries
- Top genres and categories
- Content rating distribution

**2. Time-Based Analysis** (`notebooks/2_time_based_analysis.ipynb`)
- Content added per year (Growth trends)
- Release year distribution (Old vs New content)
- Peak years for content generation

**3. Comparative Deep Dive** (`notebooks/3_comparison_analysis.ipynb`)
- International vs Domestic (USA) content ratios
- Head-to-head genre preferences (e.g., Who has more Comedy?)
- Content Age / Era analysis (Classics vs New Releases)
- Target Audience comparison (Kids vs Teens vs Adults)

## 📈 Visualizations

All generated charts are saved in the `visualizations/` folder. Key charts include:
- `visualizations/1_count_based_analysis/1_movies_vs_tvshows.png`
- `visualizations/2_time_based_analysis/1_growth_trend.png`
- `visualizations/3_comparison_analysis/3_content_era_comparison.png`

## 💡 Insights & Observations

- **Amazon's Metadata Issue:** The massive amount of missing country data for Amazon Prime suggests a need for better data collection or cleaning pipelines for that specific dataset.
- **Niche vs Mass Appeal:** Netflix's genre distribution appears more curated for mass appeal (Drama/Comedy), while Amazon's massive library likely contains many niche, independent, or older titles that inflate the "Movie" count.
- **The "Freshness" Factor:** Netflix is clearly positioning itself as the home for "current" pop culture, given its skew towards content released in the last 5 years.

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd netflix-amazon_prime-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirement.txt
   ```

3. **Run the notebooks**
   Start Jupyter Lab or Notebook:
   ```bash
   jupyter notebook
   ```
   Open the `notebooks/` folder and explore the analysis files in order.

## 📝 What I Learned

- **Data Cleaning:** Handling significant missing values (NaNs) in categorical data like 'Country' and 'Rating'.
- **Feature Engineering:** Creating new features like `content_age` and `era` to simplify complex time data for better visualization.
- **Categorization:** Mapping hundreds of messy genre tags into simplified categories (e.g., "Drama", "Comedy") for effective head-to-head comparison.
- **Visualization Strategy:** Designing charts that directly answer specific business questions rather than just plotting data for the sake of it.
