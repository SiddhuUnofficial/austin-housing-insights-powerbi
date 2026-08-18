# AUSTINTEL: Real Estate Insights Tool

## 📌 Project Overview
The AUSTINTEL Real Estate Insights Tool is an interactive Power BI dashboard designed to evaluate current housing listings in the Austin, Texas area[cite: 2]. By leveraging property details, geographical data, and local school metrics, this tool empowers users to uncover housing trends, track pricing, and find communities that fit specific preferences. 

## 📊 Dashboard Views
The Power BI report is divided into four primary interactive pages to facilitate a seamless data exploration experience[cite: 2]:

*   **Summary View:** An overview of the 10,342 current properties available in Austin, Texas[cite: 2]. This page tracks high-level metrics, including:
    *   **Median Home Price:** $400,000 (Ranging from $5,500 to $13.5M)[cite: 2].
    *   **Median Living Area:** 2,227 SqFt[cite: 2].
    *   **Median Lot Area:** 7,971 SqFt[cite: 2].
    *   Breakdowns of property counts by home type (e.g., Single Family, Condo, Townhouse) and build year[cite: 2].
*   **Location View:** An interactive map designed to help you find the right properties for your search[cite: 2]. Hover over any property to learn more and filter to discover targeted insights[cite: 2].
*   **School View:** Evaluates Austin properties based on nearby schools, helping families find communities that fit their educational preferences[cite: 2].
*   **Feature View:** Uncovers the latest trends in Austin housing using AI tools to surface what specific home features (e.g., garages, spas, views) are currently driving home prices in the area[cite: 2].

## 🛠️ Data Transformation & Visualization Workflow
To build an optimized and accurate dashboard, the raw data underwent a structured nine-part workflow:
1.  **Data Extraction:** Ingested the raw `austinHousingData.xlsx` dataset into Power Query.
2.  **Data Cleaning:** Addressed missing values, removed duplicates, and corrected inconsistencies in location and pricing fields.
3.  **Data Formatting:** Standardized data types for geographical coordinates (`latitude`, `longitude`) and dates (`latest_saledate`).
4.  **Feature Engineering:** Created calculated columns for deeper analysis, such as categorizing school ratings and bucketing property ages.
5.  **Data Modeling:** Established a robust relational schema connecting property details with distinct dimension tables (e.g., features, school data).
6.  **DAX Implementation:** Developed dynamic measures to calculate Medians, Averages, and pricing differences across various property types.
7.  **Visual Layout:** Structured a clean, scannable UI focusing on user experience and data storytelling.
8.  **Interactivity Setup:** Applied cross-filtering, slicers, and custom tooltips for deep-dive explorations.
9.  **AI Integration:** Utilized Power BI's built-in AI visuals (like the Key Influencers) for the Feature View.

## 🗂️ Dataset Dictionary
The project utilizes the `austinHousingData.xlsx` dataset, which contains comprehensive information on Austin real estate listings. Key data points include:

| Category | Columns |
| :--- | :--- |
| **Location** | `zpid`, `city`, `streetAddress`, `zipcode`, `latitude`, `longitude` |
| **Property Details** | `homeType`, `yearBuilt`, `lotSizeSqFt`, `livingAreaSqFt`, `numOfBathrooms`, `numOfBedrooms`, `numOfStories`, `description`, `homeImage` |
| **Financials** | `latestPrice`, `latestPriceSource`, `numPriceChanges`, `latest_saledate`, `propertyTaxRate` |
| **Features & Amenities** | `hasAssociation`, `hasCooling`, `hasGarage`, `hasHeating`, `hasSpa`, `hasView`, `garageSpaces`, `parkingSpaces`, `numOfAccessibilityFeatures`, `numOfAppliances` |
| **School Data** | `numOfPrimarySchools`, `numOfElementarySchools`, `numOfMiddleSchools`, `numOfHighSchools`, `avgSchoolDistance`, `avgSchoolRating`, `avgSchoolSize`, `MedianStudentsPerTeacher` |

## 🚀 Getting Started
1. Clone this repository to your local machine.
2. Ensure you have [Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed.
3. Open the `.pbix` file to interact with the dashboard.
4. If updating the data, replace the `austinHousingData.xlsx` file in the source directory and hit **Refresh** in Power BI.

## 🤝 Acknowledgments
*   Tool Designed by **Sweatpants BI**[cite: 2].
