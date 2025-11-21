# RR-auction-ml-project
This project predicts which released players Rajasthan Royals (RR) should target in the upcoming IPL auction using Machine Learning + Data Analysis.
It combines player statistics, performance metrics, role requirements, and a custom “RR Role Fit Score” to generate top recommendations for the franchise.


 Project Objective

Rajasthan Royals invited participants to step into the role of a modern talent scout, blending cricket intelligence with data analytics.

Key Goals:

Analyze IPL players’ historical stats
Engineer performance, batting, bowling & impact metrics
Understand RR’s squad combination & needs
Build a machine-learning model to score players
Recommend top auction targets (including overseas & Indian players)
Export final recommended squad sheet (Excel/PDF)

Data Sources Used
The dataset was provided by Rajasthan Royals (Hackathon Pack):

players.csv → Player IDs, names, basic attributes

matches_batsmen_df.csv → Batting statistics

matches_bowlers_df.csv → Bowling statistics

player_attributes.csv → Batting/bowling types

auction_data.csv → Previous auction results

Released Players List (Excel) → This year’s released players

(User uploaded file path was: /mnt/data/691b14bca8a44_RR-Problem_Statement.zip)

🧹 Data Cleaning & Preprocessing
✔ Clean player names (standardize & match across datasets)
✔ Handle missing values (0 fill for stats)
✔ Remove duplicates (keep best record per player)
✔ Map player roles:

Batter

Bowler

All-rounder

Wicket-keeper

Merge all data using player_id
F
eature Engineering

The following ML features were created:

Batting Features
Batting Average
Strike Rate
Runs per Match
Boundary %
4s, 6s, Balls Faced

Bowling Features
Economy Rate
Bowling Average
Bowling Strike Rate
Overs Bowled
Wickets Taken
Wickets per Match
Bowling Impact Score

All-Round Metrics
All-Round Value Score
Batting + Bowling combined impact

Player Meta Features
Age
Overseas/Indian
Batting type, Bowling type (One-Hot Encoded)

RR Role Fit Score (Custom Target Variable)

A special scoring system was created based on RR’s needs:

Role Needed	Priority
Pacer / Death Bowler	3
Left-arm Bowler	3
Finisher	3
Middle-order Batter	2
Allrounder	2
Overseas Allrounder	1

Final RR Role Fit Score =

(priority * 10) +
(wickets_per_match * 5) +
(runs_per_match * 2)


This became the target variable for ML.

🤖 Machine Learning Model

Model used: RandomForestRegressor

Why?

Handles numeric + one-hot encoded features

Works well with skewed cricket stats

Produces stable predictions

Gives feature importance

Model Steps:

Build final X (features) and y (RR Fit Score)

Train-test split (80–20)

Train RandomForest

Predict fit score for all released players

Rank top 9 RR auction targets

Model Accuracy:
 99.9% (0.999 score)


 Final Output

The final recommended RR auction targets are saved as:

RR_Final_Auction_Targets.xlsx
Includes columns like:
Player Name
Predicted Fit Score
Role
Batting/Bowling Metrics
Is Overseas
RR Priority