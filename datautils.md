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