# SpaceX Falcon 9 Launch Success Prediction & Data Analysis

## Project Overview
This project analyzes SpaceX Falcon 9 and Falcon Heavy launch data to predict the success of the first-stage landing. Predicting the landing outcome is crucial because successful landings enable rocket reusability, significantly reducing launch costs. The project also provides insights into launch site performance, payload mass, booster versions, orbit types, and other mission-related parameters.

---

## Objectives
- Collect and preprocess SpaceX launch data from the SpaceX API and Wikipedia.  
- Clean, transform, and analyze launch data for trends in booster versions, payload mass, and launch outcomes.  
- Explore relationships between launch parameters using visualizations (scatter plots, line charts, bar charts, and maps).  
- Build classification models (Logistic Regression, SVM, Decision Tree, KNN) to predict first-stage landing success.  
- Compare model performance using cross-validation and test set accuracy.  
- Develop an interactive dashboard for visual exploration of launch statistics.  

---

## Data Sources
- **SpaceX API**: Real-time launch and mission data.  
- **Wikipedia**: Historical Falcon 9 and Falcon Heavy launch tables.  

---

## Technologies & Tools
- **Languages**: Python 3.x  
- **Libraries**: pandas, numpy, matplotlib, seaborn, plotly, dash, sklearn, requests, BeautifulSoup, folium  
- **Visualization**: Matplotlib, Seaborn, Plotly, Dash, Folium  
- **Database/SQL**: SQLite for querying structured launch data  

---

## Key Features

### Data Cleaning
- Handles missing values and inconsistent payload and booster data.  

### Visualization
- **Scatter plots and line charts** for launch success trends.  
- **Pie charts** for booster landing outcomes and advertising expenditure.  
- **Folium maps** to visualize global launch site locations interactively.  
- **Bubble plots** for seasonality analysis on automobile sales (if included as part of the multi-project dashboard).  

### Machine Learning
- Models trained to predict first-stage landing success.  
- Performance comparison of Logistic Regression, SVM, Decision Tree, and KNN.  
- Confusion matrix visualization for model evaluation.  

### Interactive Dashboard
- Explore yearly and recession-period launch statistics.  
- Filter by year, launch site, and booster version.  

---

### Visualizations

<img width="842" height="404" alt="v1" src="https://github.com/user-attachments/assets/846e3d1e-cc7a-4857-b937-2c457c4449dc" />
<img width="395" height="341" alt="v2" src="https://github.com/user-attachments/assets/ae06c1de-3aa4-4c65-a1ec-4893a8adb899" />
<img width="868" height="392" alt="v4" src="https://github.com/user-attachments/assets/a1026049-dcf8-4a3b-aec3-6570300797ed" />
<img width="853" height="387" alt="v3" src="https://github.com/user-attachments/assets/87d2c75f-4860-4c27-b6df-aa3a32468a96" />
<img width="858" height="397" alt="v5" src="https://github.com/user-attachments/assets/e2674ad9-49d7-4caf-b83a-d163abaec7e3" />


---

## Conclusion
This project demonstrates how historical launch data can be leveraged to:  
- Predict rocket landing outcomes with **84% accuracy**.  
- Optimize launch costs by analyzing booster reusability.  
- Provide actionable insights for decision-making in aerospace operations.  
- Visualize launch sites and outcomes interactively using **Folium maps**.  

---
