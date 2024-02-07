# GreenHand

## Topic: 

## Target - Recommendation model and system
We have identified the top ten foods that are most commonly wasted. Based on this ranking of wasted foods, we aim to analyze the first dataset (groceries category) to understand customer purchasing habits: identifying which foods are bought more frequently. This analysis will enable us to provide recommendations for combinations of six food groups.

Additionally, considering the second dataset (cholesterol content), we will make recommendations for five food group combinations that align with dietary requirements and limitations. If there is a requirement to increase the number of food types, we can confirm whether to modify the number of food types through assessment.

The technical goal of this project is to employ algorithms to make recommendations. Our system will leverage these insights to make tailored food combination recommendations, ensuring both health compliance and a reduction in food waste.

## Stage 1 - Feature Engineering - Week 4
Description: Since we have two datasets, one is about nutritional information in different food, the other is about items customer purchase at a grocery store. We've employed some algorithms to investigate what kind of food groups are most popular. Next we want to research on nutritional profiles of these prevalent food groups. But the names of food in each dataset is different, further complicated by the presence of subcategories, such as whole milk versus UHT milk. To bridge this gap, we are going to do Feature Engineering to create, which will involve the creation, selection, and transformation of features specifically related to food names, aiming to establish a coherent linkage between the two datasets. This process is crucial for enhancing our understanding of the relationship between consumer preferences and nutritional values

Task 1: EDA the two data sets, get familiar with the content of the data set and understand the data set.
Task 2: Feature Extraction and Matching: Extract key features, such as food categories, dexcriptions, etc  
Task 3: Data Transformation and Integration: Transform extracted features into a unified format, and merge the two datasets into a comprehensive dataset  
Task 4: Validation: Validate and test the integrated dataset.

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

## Stage 3 - Building a Recommendation Systems - Week 7-9
Description: do some resarch on different algorithms and find out which can be applied to our dataset

Task 1: Choose Machine Learning Algorithms  
① Content-Based Recommendation: Use the nutritional features of foods to recommend items with similar nutritional profiles.  
② Hybrid Recommendation Systems: Combine collaborative and content-based recommendations to enhance accuracy and relevance of the recommendations.  

Task 2: Building the Recommendation System  
① Train the model: Train your model using the chosen algorithm on a training set.  
② Cross-validation: Evaluate your model's performance and adjust parameters to improve the quality of recommendations.  
③ Iterate the model: Continuously optimize the model based on user feedback and system performance.  

 
## Stage 4 - Exploration -  Week 8-9 
Description: Dig deep into the recommendation system to explore whether other factors can affect the recommendation of food combinations.  

Task 1: According to age, gender and disease as groups, the relevant algorithm is used to study the purchasing relationship, and the recommendation is realized according to the group.  
Task 2: Conduct tests to verify the usability of the current recommendation system.  
Task 3: Simple interface for presentation. 

