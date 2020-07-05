# preprocess.py
Contains functions that are used for cleaning up the raw data provided by the crawler.

### data_pre
Preprocess data merged from topics and posts. Data must have date and content columns.  
The function converts the date column of the provided dataframe into datetime format, drops all rows without forum post content and fills all the left blanks with a string of the user's choice (default spacebar).  
This function should be used only after the threads and posts data was preprocessed and merged.

    :param fill: string containing character to fill missing data with  
    :param content_col: string containing content column name  
    :param date_col: string containing date column name  
    :param name: string containing name of file to save data to  
    :param save: boolean, True if data is to be saved to file  
    :param data: dataframe containing merged data  
    :return: dataframe containing preprocessed data  

### threads_pre
Preprocess threads for further analysis. Dataframe should have thread_id, forum_id column.  
This function drops all rows without data, converts the id column into strings and strips the thread ids of a redundant '-' character that sometimes occurs in the beginning of a thread id. At the end it drops duplicate threads (by their ids).  
The function should be used right after getting the relevant data from the crawler. It can be used simultanously with the *posts_pre* function below.  

    :param forum_id_col: string containing forum_id column name
    :param thread_id_col: string containing thread_id column name
    :param columns: array of strings containing dataframe column names
    :param threads: dataframe containing thread data to preprocess
    :param save: boolean, True if data is to be saved to file
    :param name: string containing name of file to save data to
    :return: dataframe containing preprocessed thread data

### posts_pre
Preprocess posts data for further analysis. Posts should have date column.  
This function drops post rows without a date, then normalizes it and converts it into the datetime format. The normalization is done by the *normalize_date* function from **[update this]**.  
The function should be used right after getting the relevant data from the crawler. It can be used simultaneously with the *threads_pre* function above.

    :param posts: dataframe containing posts data
    :param save: boolean, True if processed data is to be saved to file
    :param name: string containing name of file to save data to
    :param date_col: string containing name of date column
    :return: dataframe containing preprocessed posts data

### get_data
Merge posts and threads data.  
This function only merges the posts and threads dataframes preprocessed by their respective preprocessing functions mentioned above.  
The function should be used before the *data_pre* function, as it provides the dataframe required by the *data_pre* function.

    :param posts: dataframe containing posts data
    :param threads: dataframe containing threads data
    :param key: string containing common key for both dataframes
    :param method: string containing pd.merge how directive
    :param save: boolean, True if data is to be saved to file
    :param name: string containing name of file to save to
    :return: dataframe containing merged data

# utils.py
This file contains some more or less useful functions that load and save files using standard pandas library functions and the pickle library. It was mostly included because of it's use in the original project and it might be removed or changed in the future.

### dump
Opens the provided file for binary writing and dumps it into the provided object using the pickle library.

### load
Opens the provided file for binary reading and loads it, then returns it.

### get_data
Wrapper for the pandas *read_csv* function, reads the provided csv file.

### get_narkopedia
Wrapper for the pandas *read_json* function, reads narkopedia from the provided json file. 