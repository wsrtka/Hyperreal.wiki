# plotting.py
This file contains a number of functions responsible for plotting the data obtained by the crawler. The pandas and seaborn libraries are used. The functions are ready to use in the interface.

### plot_posts_per_year
Plot the number of posts per year.

    :param data: dataframe containing forum data
    :param date_column: string name of column containing date
    :return:

### plot_author_activity
Plot the user activity using the number of their posts.

    :param data: dataframe containing post data
    :param author_column: string name of author column
    :param post_id_column: string name of post identifier
    :param ascending: boolean, True if you want to get
    :param top: int number of top authors to plot

### plot_total_post_count_per_forum
Plot total post count per forum.\ 
Caution: this function takes a lot of time to execute.

    :param to_plot: object prepared by the get_total_posts() function in hyperreal.overview.stats
    :return:

### plot_forum_popularity
Plot the number of posts per month.

    :param timeframe: data prepared by the get_forum_popularity() function in hyperreal.overview.stats
    :param forum_name: name of forum (also returned by the aforementioned function
    :return:

### plot_drug_correlation
Plot the correlation between interest in tow drugs.

    :param data: dataframe returned by the get_drug_correlation() function in hyperreal.overview.user
    :return:

### plot_user_drug_interest
Plot the interest of a user in drugs.

    :param data: dictionary returned by get_user_drug_posts (or forums) function from hyperreal.overview.user
    :return:

### show_pandas_plot
Plots the pandas dataframe.

    :param plot: plot object returned by any of the functions plotting dataframes
    :return: shows the plot

### save_plot
Save plot into file with specified name.

    :param plot: object returned by plotting functions
    :param filename: string filename to save plot into
    :param lib: type of library involved, pandas or seaborn
    :return: saves the plot to file

# stats.py
This file contains functions for analyzing the forum in general.

### show_count
Print the count of unique values in the specified column.

    :param df: dataframe containing data of interest
    :param label: string label for describing the data
    :param column: string name of the column to describe
    :return: print the amount of unique values in column

### get_posts_per_year
Get an object ready to plot the number of posts per year.\
This function prepares the crawler data for plotting via the *plot_total_post_count_per_forum* function in *plotting.py*.

    :param df: dataframe containing posts
    :return: object ready to plot

### get_most_active_authors
Get the top most active authors ready to plot.\
If a forum name is specified, it returns the most active authors in that forum. This feature is useful when using the *get_drug_correlation* function in *user.py* to include only relevant users.

    :param df: dataframe containing posts with author information
    :param top: int number of top authors to plot
    :param forum: string containing forum name
    :return: object ready to plot

### show_crawled_forums
Show the ids of forums already crawled.\
This function was used in the original project and is not of use anymore.

    :param df: Dataframe containing posts with their forum ids
    :return: print the crawled forum ids in green, uncrawled in red

### get_total_posts
Get a dataframe ready to plot the total posts count per forum. The return dataframe has two columns: the forum name and the post count.\
Caution: this function takes a lot of time to execute.

    :param forum_name_col: string name of column containing forum name
    :param df: dataframe containing data
    :return: object ready to plot the totals posts count

### get_forum_popularity
Get the data needed to plot forum popularity across time.\
This function groups the number of posts on the forum per month. 

    :param forums: dataframe containing forum data prepared by the get_total_posts() function
    :param forum_id: int number with the forum id to plot
    :return: dataframe with the posts count per month, string containing forum name

### show_word_cloud
Shows word cloud of ngrams associated with given drug.\
This function uses *ngrams_descirbing_drug* from *ngrams.py* to generate a grid of WordClouds and display them.

    :param drug: string containing drug name
    :param raw_docs: list of strings containing texts for analysis
    :param narkopedia_map: dictionary of drug names and their alternative forms
    :param doc_freq: dictionary containing ngrams and number of docs in which they appeared
    :param filter_numeric: boolean, True if drug ngrams should not contain numbers
    :param length: int length of ngrams to create
    :param top: int number of top ngrams to use
    :return: print word cloud of ngrams associated with drug

### generate_word_cloud
Shows word cloud of ngrams associated with given drug.\
This function is redundant and will be removed in the future.

    :param drug: string containing drug name
    :param raw_docs: list of strings containing texts for analysis
    :param narkopedia_map: dictionary of drug names and their alternative forms
    :param doc_freq: dictionary containing ngrams and number of docs in which they appeared
    :param filter_numeric: boolean, True if drug ngrams should not contain numbers
    :param length: int length of ngrams to create
    :param top: int number of top ngrams to use
    :return: print word cloud of ngrams associated with drug

# user.py
This file contains function that analyze the users' activity on the forum, their interest in drugs, etc.

### get_user_drugs_posts
Find the number of times user mentioned drug in post.\
This function searches through the crawler data and finds posts written by the user. It then counts the number of posts in which the user mentioned the specific drug.\
The function is used in the *get_drug_correlation* function below but can be also used by itself.

    :param user: string containing user name
    :param posts: dataframe containing posts data
    :param drug_names: string list of drug names
    :param author_col: string name of column containing post author name
    :param content_col: string name of column containing post content
    :return: dictionary of drug names and their number of mentions by the specified user

### get_user_drugs_forums
Find the number of times a user posted in drug forum.\
This function is similar to the *get_user_drug_posts* function above, but it only takes the forums which are about the specified drug and counts the number of posts made by the user in it.\
The function is used in the *get_drug_correlation* function below but can be also used by itself.

    :param user: string containing user name
    :param forums: dataframe containing merged posts and forum data
    :param drug_names: string list of drug names
    :param author_col: string name of column containing post author name
    :param forum_name_col: string name of column containing post content
    :return: dictionary of drug names and number of times a user posted in their forums

### get_drug_correlation
Get the correlation of interest in two drugs based on either drug forum activity or drug mentions in posts.\
This function uses either *get_user_drugs_posts* or *get_user_drugs_forums*, depending on the input parameter, to see if there is any correlation between the interest in one drug and the interest in another. It does so by iterating through the users and counting the number of their posts about both drugs and creating a dataframe with two columns: the user's interest score for one drug and a corresponding score for the second drug. This dataframe is returned together with it's correlation.\
The function is a standalone function and only needs to be supplied with the crawler data.\
Caution: this function takes a lot of time to process. It is better to first find users that are appropriate for the analysis (e.g. users active in the drug forums) and supply them to this funtion in a list. 

    :param drug1: string containing drug name
    :param drug2: string containing drug name
    :param forums: dataframe containing merged posts and forums data
    :param users: list of strings containing usernames to analise
    :param author_col: string containing name of column with author name
    :param based_on: method of interest computing, get interest based either on drug mentions or forum activity
    :param step: int number specifying how often the function should write it's progress
    :return: int correlation of drug interest