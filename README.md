# Protein-to-Carb Ratio and Recipe Ratings

This project explores the relationship between recipe health (measured by protein-to-carb ratio) and average user ratings.  

Specifically, we investigate whether a recipe’s protein-to-carbohydrate ratio, which we use as a simple proxy for “health,” is associated with its average user rating.

Using a large dataset of recipes and user interactions, we combine nutritional information with rating data to explore trends, test hypotheses, and build predictive models for average recipe ratings.

## **Data**

The analysis uses the Recipes & Ratings dataset, which contains tens of thousands of recipes along with user-submitted ratings and detailed nutritional information.

Each recipe includes: nutritional values (stored as a list), preparation data, and multiple user ratings.

Individual user ratings were aggregated to compute an average rating per recipe, which serves as the primary outcome variable throughout the analysis.

## **Data Cleaning and Feature Engineering**

Several preprocessing steps were applied before analysis:

Ratings of 0 were treated as missing, since they do not represent valid user feedback.

Average recipe ratings were computed by aggregating user ratings for each recipe.

Nutritional information stored as strings was parsed into numeric values.

Protein, carbohydrate, and fat values were extracted.

A new feature, protein-to-carbohydrate ratio, was created to capture nutritional balance.

These steps produced a cleaned dataset suitable for exploratory analysis, hypothesis testing, and modeling.

## **Exploratory Data Analysis**
**Distribution of Average Recipe Ratings**

The distribution of average recipe ratings is concentrated toward higher values, with many recipes receiving ratings close to the upper end of the scale. This suggests that users tend to rate recipes positively overall, which is important to keep in mind when interpreting later results.

<iframe src="assets/avg_rating_distribution.html" width="800" height="600" frameborder="0" ></iframe>

**Protein-to-Carbohydrate Ratio vs Average Rating**

To directly address the research question, we examine the relationship between protein-to-carbohydrate ratio and average recipe rating. This scatter plot shows substantial variability in ratings across the range of ratios, suggesting that while nutritional balance may play a role, it is not the only factor influencing user ratings.

<iframe src="assets/protein_to_carb_vs_rating.html" width="800" height="600" frameborder="0" ></iframe>

## **Hypothesis Testing**

To formally assess whether ratings differ between recipes with higher and lower protein-to-carbohydrate ratios, we conducted a permutation test.

Null hypothesis: The distribution of average ratings is the same for high-protein and low-protein recipes.

Alternative hypothesis: The distributions of average ratings differ between the two groups.

Using the Kolmogorov–Smirnov statistic as the test statistic, the permutation test produced a p-value effectively equal to zero. This provides strong evidence against the null hypothesis, suggesting that rating distributions differ between recipes with higher and lower protein-to-carbohydrate ratios.

## **Prediction Task**

In addition to exploratory analysis, we framed a regression problem to predict a recipe’s average rating using nutritional features.

Target variable: Average recipe rating

Evaluation metrics: Mean Squared Error (MSE) and Root Mean Squared Error (RMSE)

## **Baseline Model**

As a baseline, we trained a Random Forest regression model using only two numeric features: protein content and carbohydrate content.

This model achieved:

MSE ≈ 0.41

RMSE ≈ 0.64

The baseline provides a reference point for evaluating improvements from additional feature engineering.

## **Final Model**

The final model expanded on the baseline by including engineered nutritional features: protein, carbohydrates, fat, protein-to-carbohydrate ratio.

A Random Forest Regressor was trained using a pipeline and hyperparameters were tuned with cross-validation. The final model achieved a modest improvement over the baseline, indicating that engineered nutritional features provide additional predictive signal, though ratings remain difficult to predict precisely.

## **Fairness Analysis**

To evaluate model fairness, we compared predictive performance across groups defined by preparation time (short vs long). Model performance was measured using RMSE on the test set for each group.

The results showed a small difference in RMSE between the two groups, indicating that the model performs slightly better for one preparation-time group than the other. This suggests that model errors are not perfectly uniform across groups, though the disparity is relatively small.

## **Conclusion**

This project demonstrates that nutritional composition, particularly protein-to-carbohydrate ratio, is associated with differences in recipe ratings. While nutritional features alone cannot fully explain user preferences, they provide useful insight into rating behavior.

The analysis highlights the importance of combining exploratory analysis, hypothesis testing, predictive modeling, and fairness evaluation when studying real-world datasets.
