Class: IE6400 Foundations Data Analytics Engneering
Project: Project 3
This is a project exploring Keyword Co-occurrence Networks in Scientific Publications
Student: Ka Won Cho (
Submission: 2026.04.05
Project Overview:
To perform keyword network analysis to discover patterns in academic research keywords.
Abstract:
By analyzing which keywords frequently appear together, we can uncover relationships between concepts, identify central themes, and understand how different topics connect. This technique is used in academic research mapping, content strategy, and knowledge discovery.
Learning objectives:
•    Transform keyword data into a network structure using adjacency matrix
•    Build and analyze weighted networks
•    Calculate network metrics (degree and strength)
•    Identify the most important keywords and keyword pairs
•    Visualize network properties
Dataset
real keyword data to build a co-occurrence network where keywords are connected based on how often they appear together in the same article. This dataset contains keywords from academic articles. Each row represents one article with its title and up to 12 keywords. Some cells may be empty (NaN values)
Tasks
Task 1: Import the dataset for use in your notebook. Load the CSV file into a pandas dataframe and display the first few rows. Remember that the rows represent different articles.
Task 2: Extract the keyword data from your dataframe from Task 1. Note that you do not need to do extensive cleaning hear – only converting to lowercase is fine. There is no need to remove hyphens and special characters etc. You also do not need the article title here. Now create a co-occurrence matrix where:
•    Rows and columns represent unique keywords
•    Cell values show how many times two keywords appeared together in the same article
•    The matrix should be symmetric
Please note that the co-occurrence may not be treated as uni-directional. As an example, this means that the pairs (‘a’,’cat’) and (‘cat’, ‘a’) should be counted as two occurrences of the words ‘a’ and ‘cat.’
Hint: For each article, find all keyword pairs and increment their co-occurrence count.
Task 3:  Read the adjacency matrix and convert It into a weighted network. Then use networkX to create a graph object from your adjacency matrix. Print the number of nodes and edges. There is no need to visualize the graph.
Task 4: Calculate and store two metrics for each keyword:
Degree: Number of unique keywords it connects to
Strength: Sum of all connection weights
Task 5: Show the top 10 Nodes by degree and top 10 nodes by strength. Display two ranked lists showing the most important keywords by each metric.
Task 6: Show the top 10 node pairs by weight. Identify and display the 10 keyword pairs that co-occur most frequently.
Task 7: Plot strength on y-axis and degree on x-axis. Create a scatter plot showing the relationship between degree (x-axis) and strength (y-axis). Label your axes and add a title.

