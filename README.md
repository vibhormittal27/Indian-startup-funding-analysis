# Indian Startup Funding Analysis

## What it does
Analyzes Indian startup ecosystem and predicts funding amount
based on location, sector, funding stage and founding year.

## The journey
- Started with messy real world data — mixed units, string amounts, undisclosed values
- Cleaned and standardized Amount column — removed $ signs, commas, undisclosed entries
- Applied log transformation to handle heavily skewed funding distribution
- Improved R² from negative to 0.66 by engineering meaningful features

## Model
- Random Forest Regressor
- R² Score: 0.66
- RMSE: 1.23 (log scale)
- Features: City, Sector, Funding Stage, Year Founded

## Why R² is not perfect
Startup funding depends heavily on founder network, market timing
and investor relationships — none of which are captured in this dataset.
0.66 using only location, sector and stage data is genuinely strong.

## Example Predictions
predict_funding('Bangalore', 'Healthcare', 'Series A', 2015)
→ Predicted funding: $1,987,514

predict_funding('Mumbai', 'Finance', 'Seed', 2019)
→ Predicted funding: $2,296,249

## Libraries
Pandas, Scikit-learn, Numpy, Matplotlib,Seaborn
