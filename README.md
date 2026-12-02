# CS 122, Fall 2026 Project
### Team: Ashley Roman and Ashley Dai
### Project Name: Piece by Piece — An Analysis of Chess 

## HOW TO RUN
* You should already have python downloaded on your system, and a virtual environment created.
* Run <code>pip install -r requirements.txt</code> in your terminal to download the required packages.
* Run <code>cd gui</code> in your terminal to move into the gui folder.
* Run <code>flask run</code> to open the web app in a localhost tab!

## Project Description
This project will investigate the relationship between different statistics in chess games — like that between the opening player, the moves they make, the total number of turns, victory status, and more. With this, we aim analyze how game variables can positively or negatively influence game outcomes. For example, is there a significant comparison between players who make the first move, and win in a mate? We plan to achieve this by first processing the data into the most relevant statistics, then by using data analysis and visualization methods to identify patterns between the variables, all done collaborately via GitHub. At the end, this data will be available to see and interact with on a web-hosted Python interface.

## Project Outline
* Set up GitHub repository
* Download dataset of online chess games from Kaggle
* Perform data preprocessing and cleaning
* Analyze variable relationships using Python
* Display findings on Python interface, emphasizing readability and easy navigation
* Deploy site publicly

## Interface Plan
* Interactive Pie Chart: Toggle between White and Black to view their overall win rates.
* Interactive Bar Chart: Toggle between White and Black to compare win rates across opening moves, with a dropdown menu to select an opening move.

## Run the interface
From the project root, install the interface dependency with `python -m pip install -r requirements.txt`, then run `python -m flask --app gui.app run` and open the local address displayed by Flask. The analysis page reads `data/games.csv` for its tables and displays the saved plot outputs from `notebooks/data_analysis.ipynb`. Use "Explore the data" to open the separate page with first, last, and random row previews. With JavaScript enabled, the previews update without reloading the page. Charts, conclusions, and statistical test results are not recalculated by the interface: rerun and save the notebook to update its plots and results after changing the data, and update the page's written interpretations as needed. If a plot is missing, run and save its notebook cell.

## Data Collection and Storage Plan (Ashley Roman)
We will use this .csv dataset of Lichess chess games from Kaggle: https://www.kaggle.com/datasets/datasnaek/chess/data. 

We plan to first clean the data by handling missing numerical values (replacing them with the mean or median value in their column). The dataset also has a column of opening moves, however one move can have multiple variations (i.e. "Sicilian Defense: Dragon Variation"  vs "Sicilian Defense: Bowdler Attack"). So, we will simplify these variations into their umbrella term.

After preprocessing, the data will be stored into a .csv file, and uploaded to GitHub so that both of us can access and make modifications to the file.

## Data Analysis and Visualization Plan (Ashley Dai)
* Most/Least popular opening moves (Top 10)
  * Frequency Bar Chart
* Is there statistically significant evidence that the proportion of White wins is higher than the proportion of Black wins (excluding draws)? 
  * Statistical Test: One Sample Proportion Z-Test
  * Pie Chart showing white/black overall winrate
* Which opening moves have highest/lowest win rates for white and black?
  * Bar Chart
* Does the average game length differ between the top 10 most popular opening moves?
  * Statistical Test: One Way ANOVA Test
  * Visualization: Box Plots

## Future Work
If we were to continue our research, there are multiple aspects to expand upon, including:

Game comparisons across player ratings, time controls, and rated vs. casual play.
Study of draws and more specific opening variations, including those grouped into "Other".
Use of confidence intervals and follow-up comparisons between openings, to identify which groups differ.
Examination of independent samples from other platforms (i.e. Chess.com).
