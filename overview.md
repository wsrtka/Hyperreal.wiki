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
Get an object to plot the total posts count per forum.\

Caution: this function takes a lot of time to execute.

    :param forum_name_col: string name of column containing forum name
    :param df: dataframe containing data
    :return: object ready to plot the totals posts count