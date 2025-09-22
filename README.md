# Data-Cleaning

First I loaded the dataset from the CSV file to begin the cleaning process. My initial steps were to check for any missing values and remove all duplicate rows to ensure data integrity.

Next, I standardized the column names to a cleaner format, like `date_added` and `release_year`. I then converted the `date_added` column to a proper datetime format for easier analysis. After that, I handled the missing text data in the director, cast, country, and rating columns.

Once all the cleaning was done, I saved the final, polished dataset as `netflix_titles_cleaned.csv`. To wrap up, I printed a summary of my work, detailing the number of duplicates removed, the status of missing values, and the final shape of the cleaned data."
