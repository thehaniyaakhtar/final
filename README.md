## **SpaceX Falcon 9 Launch Success Prediction & Data Analysis**

### **Project Overview**

This project analyzes SpaceX Falcon 9 and Falcon Heavy launch data to predict the success of the first-stage landing. Predicting the landing outcome is crucial because successful landings enable rocket reusability, significantly reducing launch costs. The project also provides insights into launch site performance, payload mass, booster versions, orbit types, and other mission-related parameters.

### **Objectives**

1. Collect and preprocess SpaceX launch data from the SpaceX API and Wikipedia.
2. Clean, transform, and analyze launch data for trends in booster versions, payload mass, and launch outcomes.
3. Explore relationships between launch parameters using visualizations (scatter plots, line charts, and bar charts).
4. Build classification models (Logistic Regression, SVM, Decision Tree, KNN) to predict first-stage landing success.
5. Compare model performance using cross-validation and test set accuracy.
6. Develop an interactive dashboard for visual exploration of launch statistics.

### **Data Sources**

* **SpaceX API:** Real-time launch and mission data.
* **Wikipedia:** Historical Falcon 9 and Falcon Heavy launch tables.

### **Technologies & Tools**

* **Languages:** Python 3.x
* **Libraries:** pandas, numpy, matplotlib, seaborn, plotly, dash, sklearn, requests, BeautifulSoup
* **Visualization:** Matplotlib, Seaborn, Plotly, Dash
* **Database/SQL:** SQLite for querying structured launch data

### **Key Features**

* **Data Cleaning:** Handles missing values and inconsistent payload and booster data.
* **Visualization:**

  * Scatter plots and line charts for launch success trends.
  * Pie charts for advertising expenditure and booster landing outcomes.
  * Bubble plots for seasonality analysis on automobile sales (if included as part of your multi-project dashboard).
* **Machine Learning:**

  * Models trained to predict first-stage landing success.
  * Performance comparison of Logistic Regression, SVM, Decision Tree, and KNN.
  * Confusion matrix visualization for model evaluation.
* **Interactive Dashboard:**

  * Explore yearly and recession-period launch statistics.
  * Filter by year, launch site, and booster version.


### **Conclusion**

This project demonstrates how historical launch data can be leveraged to predict rocket landing outcomes, optimize launch costs, and provide insights for decision-making in aerospace operations.
