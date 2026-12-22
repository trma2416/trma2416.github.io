# Beyond Prediction Accuracy: What Revisiting My Fantasy Football Model Taught Me About Machine Learning

## Introduction

One of the most interesting challenges in data science is not necessarily building a model that makes accurate predictions. It is understanding why a model produces the results it does, determining whether those results are meaningful, and being able to communicate those findings with confidence.

I initially explored this challenge through a collaborative project focused on fantasy football prediction. The objective was relatively straightforward: develop a machine learning model capable of predicting weekly fantasy football performance and evaluate whether it could outperform the projections provided by ESPN. What began as an academic exercise in predictive modeling eventually became a larger learning experience about experimental design, reproducibility, and the importance of understanding the results behind a model.

Although our original project provided a foundation for exploring these ideas, I was not entirely satisfied with the consistency of our final experiments and presentation. We had comparisons of model performance that included multiple changes between iterations, making it difficult to determine which changes were actually responsible for differences in performance. We also did not have a clear evaluation of whether those differences were statistically significant, which made some of our model selection conclusions difficult to support. I wanted to revisit the work and develop an analysis that I could confidently explain, with a consistent method of comparison that could help provide the "why" behind our results.

This led me to independently revisit the project, refine the modeling process, and establish a more consistent approach to experimentation. The objective was no longer simply to improve prediction accuracy. I wanted to better understand the relationship between the data, the modeling decisions, and the results we were observing.

## 1. Revisiting the Original Problem

Fantasy football provides an interesting environment for predictive modeling because player performance is influenced by a combination of historical statistics, individual usage, opposing teams, and game conditions. While previous performance can provide useful information, predicting future performance requires accounting for factors that change from week to week.

For the original project, I wanted to investigate whether historical player statistics and contextual information could be used to develop a model that improved upon ESPN's weekly fantasy projections.

The project used player-level game data, with each observation representing an individual player's performance in a particular game. We incorporated historical statistics alongside contextual variables such as weather, game location, and stadium characteristics. The intention was to give the model more information than a player's recent fantasy production alone.

Our initial approach involved regression, beginning with a Multiple Linear Regression (MLR) model to establish a baseline. We then explored XGBoost, a gradient-boosting algorithm capable of capturing more complex relationships between features. XGBoost provided an improvement over our initial baseline and became the primary model for our original analysis.

However, the process of developing a model and evaluating its performance is only part of a predictive modeling project. The comparisons used to evaluate that model need to be consistent, and the conclusions need to follow directly from the experiments. This was where I saw an opportunity to improve the original work.

## 2. Establishing a More Consistent Experimental Process

When I revisited the project, my first priority was to establish a more reliable process for evaluating the model. I wanted to ensure that the results from one experiment could be meaningfully compared with the results from another.

One of the most important changes was organizing the data preparation and modeling workflow into a more reproducible pipeline. Rather than relying on disconnected iterations of data preparation and model development, I worked toward separating the extraction, cleaning, feature engineering, and modeling processes. This made it easier to understand how the dataset was constructed and reproduce the same analysis across different experiments.

One of the first major changes I made was removing our season-wide summary statistics data source. Since our predictions were time-ordered, we were using past events to predict future performance. Aggregate season statistics presented a potential source of data leakage because they could contain information from games that had not yet occurred at the time of a prediction. Although we originally thought these statistics would be useful, particularly when working with previous seasons, I also found through our SHAP analysis that the model relied heavily on these features. This gave me another reason to investigate whether the model was learning from information that would realistically be available when making a prediction.

I then wanted to reduce the complexity of the feature set. I used Multiple Linear Regression to examine feature contributions and identify features that provided relatively little value, as well as features that were highly correlated with one another. I removed some of these features to reduce redundancy and make the remaining feature set more interpretable. My goal was to use fewer features while maintaining the information necessary for prediction.

The updated dataset contained 20,854 player-game records across 959 players and three NFL seasons, covering 2024 through 2026. It included historical player statistics, fantasy points, ESPN projections, and contextual game information.

Another important change was introducing a more statistically supported way of evaluating model choices. Instead of simply comparing the MAE and RMSE values between candidate models, I began producing bootstrap confidence intervals for the differences in these metrics. This allowed me to evaluate whether the observed differences in model performance were likely to represent a meaningful improvement or could reasonably be attributed to variation in the test data.

I also used this approach when comparing our model against ESPN's projections. Having a consistent evaluation method gave me a better understanding of how much confidence I could place in the differences we were observing, rather than making model selections based solely on which approach produced a lower error value.

## 3. Exploring Different Modeling Approaches

With a more consistent experimental process in place, I began exploring different approaches to improving the model.

The original project had established XGBoost as a promising alternative to linear regression. I continued using it as the primary algorithm because of its ability to capture nonlinear relationships between player statistics and fantasy performance.

One area I wanted to investigate was whether a single model could effectively predict every player position. Quarterbacks, running backs, wide receivers, tight ends, and kickers contribute to fantasy scoring in different ways. It seemed reasonable that building separate models for each position might allow the algorithm to learn more specific relationships.

I compared a global model, trained across all player positions, with approaches that separated players by position. Although the position-specific models offered a different way to represent player performance, they did not produce a statistically reliable improvement over the global model. This suggested that maintaining a shared model was a reasonable approach for the dataset and evaluation process I was using.

I also explored transforming the prediction target using a logarithmic transformation. The intention was to investigate whether changing the distribution of the target variable could improve the model's ability to predict fantasy performance.

This experiment produced an interesting trade-off. The transformed model improved MAE on the broader test set, but its RMSE did not improve in the same way. This reinforced the importance of evaluating a model using more than one metric. A change that improves average prediction error does not necessarily improve the model's handling of larger mistakes.

Throughout these experiments, I focused on making comparisons as consistent as possible. By changing specific aspects of the modeling process and evaluating the resulting performance against the same standards, I could develop a better understanding of which decisions were actually contributing to changes in the results.

## 4. Comparing the Model Against ESPN

The central question of the project was whether a machine learning model could outperform ESPN's fantasy football projections. After establishing a more consistent evaluation process, I was able to make this comparison with greater confidence.

For the original XGBoost model, the comparison against ESPN was conducted using 3,488 games for which both sets of predictions were available.

| Model | MAE | RMSE |
|---|---:|---:|
| Original XGBoost | 4.340 | 5.893 |
| ESPN Projections | 3.976 | 5.634 |

ESPN performed better on both metrics, producing lower average prediction error and lower overall squared error. Rather than simply reporting this difference, I wanted to understand how consistently it appeared and whether the changes I made to my own model affected that comparison.

The logarithmic transformation provided another interesting result. Across the larger test set of 3,630 games, the transformed model achieved an MAE of 4.043. When restricted to the same 3,488 games used in the ESPN comparison, its MAE was 4.155.

Although this represented an improvement over the original model, ESPN continued to produce more accurate predictions. Comparing the same observations was especially important here because using different test samples can make performance numbers appear more or less favorable simply because the underlying games are different.

I also examined the differences in prediction errors using paired comparisons and bootstrap confidence intervals. These analyses provided a way to evaluate whether the observed performance gap was likely to reflect a meaningful difference rather than random variation in the test sample.

The results indicated that ESPN's lower prediction error was statistically significant overall and across the player positions, with the exception of kickers, where the difference was not statistically significant.

Ultimately, I did not develop a model that consistently outperformed ESPN. However, I had a much clearer understanding of the performance gap, the consistency of the results, and the limitations of the approaches I had tested.

## 5. Understanding Where the Model Struggled

One of the more interesting observations from the project was how the model handled unusually high-scoring performances.

Fantasy football scoring can be particularly difficult to predict when a player has an exceptional game. A wide receiver might have a significantly higher receiving total than their recent averages would suggest, or a running back might produce an unusually large number of touchdowns. These outcomes can have a substantial effect on fantasy scoring, but they are not necessarily easy to anticipate from historical statistics.

The model tended to predict toward more typical player performances. This meant that it could struggle to capture unusually high-scoring games, often underestimating players who significantly exceeded their historical averages.

This highlighted an important distinction between predicting typical performance and predicting exceptional performance. A model can produce reasonable average predictions while still struggling with the games that have the greatest impact on fantasy outcomes.

It also helped me better understand the limitations of the features available to the model. Historical statistics and recent performance provide useful information, but they cannot fully account for every factor that contributes to an individual game.

Recognizing these limitations was an important part of the analysis. Rather than looking exclusively at an overall MAE value, examining individual prediction errors helped provide context for what the model was actually learning and where it was falling short.

## 6. What I Took Away From the Project

Revisiting this project changed how I approach machine learning problems. Initially, I was primarily focused on developing a model that could achieve better predictive accuracy. While that remains an important objective, the process taught me that the quality of an analysis depends on much more than the final performance metric.

The most valuable part of revisiting the project was establishing a process that allowed me to understand and explain my results. Consistent data preparation, clearly defined evaluation metrics, reproducible experiments, and statistically supported comparisons made it much easier to determine what was happening at each stage of model development.

It also reinforced the importance of being willing to accept results that do not support the original objective. ESPN ultimately remained the stronger predictor in my comparisons. That outcome did not make the project unsuccessful. Instead, it gave me an opportunity to better understand the problem, evaluate my assumptions, and identify areas where my approach could improve.

I also developed a greater appreciation for the importance of communicating technical findings. In data science, it is easy to become focused on the process of training models, tuning parameters, and improving metrics. However, those activities are only useful when their results can be interpreted and explained clearly. Being able to demonstrate why one approach performed better than another is just as important as reporting the performance itself.

This project helped me move beyond simply building predictive models and toward thinking more critically about the experiments used to evaluate them. It reinforced the idea that reproducibility and analytical consistency are not just technical requirements; they are essential to developing conclusions that can be trusted.

## Conclusion

What started as a collaborative fantasy football prediction project eventually became an opportunity to independently revisit my work and improve the way I approach data science.

I did not return to the project because I wanted to justify the original findings or force a particular outcome. I returned because I wanted a more consistent understanding of the analysis and results, one that I could confidently communicate and support with reproducible experiments.

Although my model did not surpass ESPN's projections, the process of investigating that result was valuable in its own right. I gained experience refining a data pipeline, structuring time-dependent datasets, evaluating different machine learning approaches, and using statistical comparisons to interpret model performance.

More importantly, I learned that developing a successful data science project is not simply about finding the model with the lowest error. It is about understanding the problem, designing reliable experiments, interpreting the results honestly, and being able to explain the conclusions that follow.

That is the standard I want to carry into future machine learning and data science projects.

---

**Project Reference:** [Fantasy Football Forecasting – GitHub](https://github.com/trma2416/Fantasy-Football-Forecasting)