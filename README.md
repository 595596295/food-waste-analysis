# GreenHand

## Topic: 

## Target - Recommendation model and system
We have identified the top ten foods that are most commonly wasted. Based on this ranking of wasted foods, we aim to analyze the first dataset (groceries category) to understand customer purchasing habits: identifying which foods are bought more frequently. This analysis will enable us to provide recommendations for combinations of six food groups.

Additionally, considering the second dataset (cholesterol content), we will make recommendations for six food group combinations that align with dietary requirements and limitations.

The technical goal of this project is to employ algorithms for predictive modeling. Our system will leverage these insights to make tailored food combination recommendations, ensuring both health compliance and a reduction in food waste.

## Stage 1 - Feature Engineering - Week 4
Description: Since we have two datasets, one is about nutritional information in different food, the other is about items customer purchase at a grocery store. We've employed some algorithms to investigate what kind of food groups are most popular. Next we want to research on nutritional profiles of these prevalent food groups. But the names of food in each dataset is different, further complicated by the presence of subcategories, such as whole milk versus UHT milk. To bridge this gap, we are going to do Feature Engineering to create, which will involve the creation, selection, and transformation of features specifically related to food names, aiming to establish a coherent linkage between the two datasets. This process is crucial for enhancing our understanding of the relationship between consumer preferences and nutritional values

Task 1: Feature Extraction and Matching: Extract key features, such as food categories, dexcriptions, etc  
Task 2: Data Transformation and Integration: Transform extracted features into a unified format, and merge the two datasets into a comprehensive dataset  
Task 3: Validation: Validate and test the integrated dataset.

## Stage 2 - Potential Machine Learning Algorithms - Week 5-6
Description: do some resarch on different algorithms and find out which can be applied to our dataset

Task 1: Clustering Customers Based on Buying Habits:   
① K-Means Clustering: To segment customers into groups based on their purchase patterns.   
② Hierarchical Clustering: To find a hierarchy of clusters for analyzing purchasing patterns at multiple scales.    

Task 2: For Nutritional Analysis:  
① Principal Component Analysis (PCA): To reduce the dimensionality of the nutrition dataset, highlighting the most important nutritional factors.  
② Regression Models: To predict nutritional values of the frequent itemsets or to find correlations between certain nutritional components and buying patterns.  

Task 3:   
similarity: 皮尔逊相似度  

## Stage 3 - Building a Recommendation Systems - Week 7
Description: do some resarch on different algorithms and find out which can be applied to our dataset

Task 1: Choose Machine Learning Algorithms  
① Content-Based Recommendation: Use the nutritional features of foods to recommend items with similar nutritional profiles.  
② Hybrid Recommendation Systems: Combine collaborative and content-based recommendations to enhance accuracy and relevance of the recommendations.  

Task 2: Building the Recommendation System  
① Train the model: Train your model using the chosen algorithm on a training set.  
② Cross-validation: Evaluate your model's performance and adjust parameters to improve the quality of recommendations.  
③ Iterate the model: Continuously optimize the model based on user feedback and system performance.  

 
## Stage 4 - Exploration - after Week 7  
Description: to be confirmed  

Task 1: User Interface Design: Provide a user-friendly interface to display the recommendations.  
Task 2: Power BI：connect to the data sources stored in AWS, making it possible to visualize analysis results, such as purchase patterns and nutritional analyses in charts and graphs.  
Task 3: AWS: to process data, train models, and deploy the recommendation system  

