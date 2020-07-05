# cleaning.py
This file contains functions used to change the provided texts by cleaning, normalizing, lemmatizing them. They are mostly used inside other library functions.

### lemmatize
Get a lemma for the given token from the provided lemma dictionary. If the dictionary does not contain the lemma, the provided token is returned instead. 

    :param token: string containing token to lemmatize
    :param lemma_dict: current lemma dictionary of type (word: lemma)
    :return:

### clean
Clean text from unnecessary symbols. It can also lemmatize the text.
The function was mostly used by the original authors, it might not be useful in the current project.

    :param text: string containing text to clean
    :param use_lemmas: if True, text returned text will be lemmatized
    :param is_post: if True, text is cleaned assuming it is a post
    :return: string containing cleaned text

### normalize_date
Makes sure date is in correct format dd/mm/yyyy.\
Posts are timestamped in the forum. The crawler gets these timestamps automatically. They are simple strings at first and are normalized by this function in the *preprocess.py* file in *datautils*. The forum timestamp looks generally like this: <day> <month in the genetive case> <year>. If the post was published today or yesterday, the date string contains the appropriate word. This function takes care of all the cases, mapping the months to numbers and changing the "today" or "yesterday" words into appropriate dates.

    :param raw_date: string containing date to be processed
    :return: string containing normalized date