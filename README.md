## **Mental Health and Work Analysis**

This project investigates the intersection of mental health and workplace experiences by analyzing survey data. It explores how mental health conditions relate to various work aspects and demographics.

### **Key Goals:**

- **Analyze demographics** like age, gender, and country.
- **Explore relationships** between mental health and work factors like benefits, discussions with employers, and work environment.
- **Clean and impute** missing/ambiguous data for robust analysis.
- **Generate insights** through visualizations, correlation analysis, and hypothesis testing.

### **Data and Tools:**

- **Data Source:** SQLite database containing survey responses categorized by:
  - **Answer:** responses
  - **Question:** question text
  - **Survey:** metadata (Download instructions in "Installation and Setup")
- **Programming Language:** Python (with libraries like requests and sqlite3)

### **Project Structure:**

Refer to separate files for detailed explanations of each section:
- **Installation and Setup**
- **Data Exploration**
- **Data Cleaning**
- **Exploratory Data Analysis (EDA)**
- **Statistical Analysis**
- **Key Findings**
- **Visualizations**
- **Conclusion**

### **Data Exploration Highlights:**

- **Initial exploration** focuses on understanding the database structure (tables and their attributes).
- **Data cleaning** involves categorizing demographics (age, gender) and handling missing/ambiguous entries.

### **Key Findings:**

- **Age distribution:** Highest concentration in the 31-35 age group.
- **Gender distribution:** "Unknown" category most frequent, followed by females.
- **Correlation between mental health and work:** Strong correlation observed between mental health conditions and discussing them at work.
- **Work environment:** Supportive environments facilitate open discussions about mental health.

### **Visualizations (separate files):**

- **Bar charts** depicting age and gender distributions.
- **Visualization of top correlations** between mental health and work-related aspects.
- **Prevalence of mental health conditions** with confidence intervals.

### **Statistical Analysis:**

- **Hypothesis testing (chi-square test):** Aimed to determine the significance of observed correlations. Inconclusive results due to potential lack of data variability.
- **Confidence intervals** calculated for prevalence rates of mental health conditions to assess estimate accuracy.

### **Conclusion:**

The project revealed a significant link between mental health and workplace dynamics. Demographics provide context, while correlations highlight the need for better mental health support in the workplace. Further exploration with potentially additional data is recommended due to inconclusive statistical tests.
