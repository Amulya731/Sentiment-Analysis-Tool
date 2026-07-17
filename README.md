# Sentiment-Analysis-Tool
This Python script is a basic machine learning program designed to perform sentiment analysis on movie reviews and titles. It categorizes text into three distinct sentiments: Positive, Negative, or Neutral. 

Here is a breakdown of how the code works:

1.Text Vectorization : 
Because machine learning models cannot process raw text, the script uses TfidfVectorizer from the Scikit-Learn library to convert the text into numerical vectors.  During this step, the code also converts all text to lowercase and removes common English "stopwords" (like "the," "is," and "and") to focus on the most meaningful words.

2. Interactive User Loop : 
Finally, the script enters an interactive while loop, prompting the user to type in a movie name or review.  
It takes the user's input, vectorizes it, and outputs the model's predicted sentiment. 
This loop continues indefinitely until the user types "exit" to terminate the program

3. Code Inside Dataset Creation : 
The script manually creates a mock dataset using a dictionary containing various examples of positive, negative, and neutral reviews, as well as specific movie titles (e.g., "Harry Potter" as positive, "ABC" as negative).  
This dictionary is then converted into a structured Pandas DataFrame for easier manipulation.

4. Data Splitting : 
The data is divided into two separate sets using train_test_split.  It designates 80% of the data to train the model and reserves 20% to test its accuracy later.  
