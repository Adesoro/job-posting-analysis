
This project analyzes job posting HTML files to extract relevant skills, filter job postings based on a target skill profile, and cluster the identified skills into common themes.


## Project Workflow

The notebook is divided into three main phases:
1.  **Data Loading and Parsing:** Loads 1,458 HTML job postings, parses them using BeautifulSoup, and stores the titles and body text in a Pandas DataFrame.
2.  **Job Relevance Filtering:** Ranks the job postings by relevance to a predefined skill profile (defined in `resume.txt` and `table_of_contents.txt`) using TF-IDF vectorization and Cosine Similarity.
3.  **Skill Clustering and Analysis:** Extracts all skill-related bullet points from the top 60 most relevant jobs, clusters them into 15 groups using K-Means, and visualizes each cluster as a Word Cloud to identify key skill themes.



## Key Dependencies

The project relies on the following Python libraries:

* glob
* pandas
* bs4 (BeautifulSoup)
* sklearn (TfidfVectorizer, TruncatedSVD, MiniBatchKMeans, KMeans, normalize)
* matplotlib
* wordcloud
* IPython

