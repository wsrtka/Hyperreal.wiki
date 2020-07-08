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

# ngrams.py
This file contains all functions needed for the creation of ngrams in this project.

### build_ngrams
Build ngrams from tokens.\
Creates a list of ngram tuples. The function basically turns the provided text into ngrams of required length by iterating through the text and appending words to the current ngram. The text should be lemmatized, but this is not a requirement.\
This function is used only in the following *ngram_dict* function. It is mostly used in other functions in the library, but can also be a standalone function.

    :param tokens: string to build ngrams from
    :param length: int length of created ngrams
    :return: string list of ngrams in tokens

### ngram_dict
Create a dictionary with ngrams and their number of occurences within given docs.\
The function creates two lists: one containing ngrams and one containing ngrams' df. They differ in that to the first one all ngrams are appended and to the other only sets of these ngrams. In the end, two Counter dictionaries are returned corresponding to both lists. The first one contains the ngrams and the total number of their occurences and the second the number of documents in the documents (posts).

    :param docs: list of strings containing texts to analise
    :param length: int length of ngrams to create
    :return: dictionary of ngrams and their total number of occurrences and dictionary of ngrams and number of docs in which they occurred

### distinctive_ngrams
Find the most distinctive ngrams when comparing them to another ngram dictionary using a specified metric.\
This function has no usage in the project and was added directly from the original one.

    :param ngrams: dictionary of ngrams and their total number of occurences
    :param base_ngrams: dictionary of ngrams and their total number of occurences
    :param metric: function comparing two ngram counts
    :return: list of tuples containing ngram and the result of their comparison

### ngrams_describing_drug
Get ngrams that are most associated with given drugs.\
The function makes use of the ngram term frequency dictionary described in the *ngram_dict* function above, using posts containing the drug name as input, and creates a list of ngram, score tuples. The score can either be the term frequency od the tfidf.\
It is also possible to filter out the ngrams containing forbidden words or numbers.\
This function is used directly in the *stats* module.

    :param drug_names: list of strings containing drug names (i.e. drug name and it's alternatives)
    :param posts: list of strings to search for drug names
    :param doc_freq: dictionary containing ngrams and the number of docs in which they appeared
    :param sp_tokens: list of strings with forbidden words, leave None to not apply forbidden_filter
    :param filter_numeric: boolean, True if numbers are to be filtered from ngrams
    :param length: int length of created ngrams
    :param top: int number of top matches to return
    :param metric: string name of metric to use when scoring ngrams
    :return: list of tuples with ngrams and their score

# stats.py
This file contains term metrics functions.

### get_word_freq
Get the frequencies of words in filename.\
This function loads the word frequency from the provided file.\
**The function is not used in the project and there is no data regarding the file.**

    :param filename: string containing the file name
    :param split_char: string containing column separation symbol
    :return: dictionary of type (word: frequency)

### get_tf_idf
Compute the product of term frequency and inverse data frequency.\
This function computes the above term according to the formula: log((1 + docs_count) / (1 + docs_terms[term])) + 1.\
The function is used in the *ngrams_describing_drug* function in *ngrams.py*.

    :param docs_count: int with the number of docs
    :param term: string for which we compute the tf-idf
    :param terms_freq: dictionary (str: int) with term frequencies
    :param docs_terms: dictionary (str: int) with number of documents containing term
    :return: float with the tf-idf

# tagging.py
This file contains functions incorporating functionalities from the flair library into the project. Please note that these functionalities are not available for the time being and will probably be added in the future.

### tagged_sentence
Tags drug names used in sentences.

    :param sentences: list of strings containing text to tag
    :param drug_names: list of strings containing drug names
    :return: list of strings containing tagged sentences, int number of tags added

### build_corpus
No function description available.

# utils.py
This file contains most of the utilities used to analyze the text provided by the forum crawler.

### tokenize
Split text into tokens. By default, the text is split by spacebars.\
The function is used in the *ngram_dict* function in *ngrams.py*.

    :param text: string text to split
    :return: list of strings created by splitting text by empty spaces

### get_lemma_dict
Get lemma dict from given file.\
This function reads the lemma dicts from the given file, similar to the *get_word_freq* function in *stats.py*. If a word repeats itself, a new lemma is choosen for it based on the frequency of it's appearence. If the current lemma is more popular, it is assigned to the word, otherwise the new lemma is assigned to the word.\
The function is not used anywhere in the project and the file from which to read the lemma dictionary is not specified.

    :param filename: string containing file name
    :param split_char: string containing column separation symbol
    :return: dictionary of type (word: lemma)

### get_narkopedia_map
Read data from narkopedia and create a dictionary with drug names and alternative names.\
This function iterates through the current narkopedia dataframe and for every drug cleans it's alternative name and adds it into the dictionary.\
The function is used directly in one of the interface elements.

    :param narkopedia: dataframe containing narkopedia data, must include "other-forms", "generic-names" and "other-names" columns
    :return: dictionary containing drug names and respective alternative names

### word_in_context
Create a tuple with a word's context. The context is defined as a fixed number of words surrounding the analyzed word in the text from the left and the right.\
The function is used in both *get_keywords_contexts* and *words_matching_context* below.

    :param word_index: int index of word in text
    :param text: list of strings in which to search for context
    :param width: int radius of context
    :return: WordInContext tuple with left, right contexts and the word

### get_keywords_contexts
Get contexts of key words.\
This function takes in a text and then tokenizes and lemmatizes it. Afterwards WordInContext tuples are created using the function *word_in_context* above.\
The function is not used in this project.

    :param lemma_dict: current lemma dictionary of type (word: lemma)
    :param text: string containing the text to analise
    :param width: int radius of context
    :param keywords: list of strings containing keywords for which we need contexts
    :return: list of WordInContext tuple

### compare_context
Compare contexts of two WordInContext tuples. The contexts' words don't have to be in the same order, as the function compares sets of words extracted from the contexts.\
This function is used in *words_matching_context* below.

    :param a: WordInContext tuple
    :param b: WordInContext tuple
    :return: True if contexts match

### words_matching_context
Find words which match given contexts.\
For a given list of WordInContext tuples this function builds and compares WordInContext tuples build from the input text. If a word in the text has the same context as any word in the input list, it is appended to a list and returned.\
This function is used in *get_new_names* below to find potential new drug names.

    :param text: string containing text to analise
    :param contexts: list of WordInContext tuples to compare contexts to, must be same width as width param
    :param width: int width of contexts
    :param lemma_dict: current lemma dictionary of type (word: lemma)
    :return: list of strings containing words which match any of the given contexts

### get_new_names
Get a list of new potential names for keywords (i.e. drug names for drugs).\
This function finds a list of new potential names based on contexts of the input keywords. It can also be used for finding synonyms in general.\
The function is not used in this project.

    :param texts: list of string lists containing texts to analise
    :param contexts: list of WordInContext tuples to compare contexts to, must be same width as width param
    :param keywords: list of strings containing words we are looking for alternatives for
    :param width: int width of contexts
    :param lemma_dict: current lemma dictionary of type (word: lemma)
    :return:

### clear_tags
Clear text of tags created by crawler using the re library.\
This is a function used in the original project and has no real use anymore. It was kept because it may be of use if adapted to the current version.

    :param text: string containing text to clear of rags
    :return: string of cleared text

### find_phrase
Print the text with highlighted phrase occurrences.\
This is a function used in the original project and has no real use anymore. It was kept because it may be of use if adapted to the current version.

    :param column: the column containing texts to analise
    :param phrase: string with phrase to highlight
    :param df: dataframe containing texts in which to search for phrase occurrences
    :param limit: int number limiting the amount of posts to analise
    :return: print the text with highlighted phrase

### get_other_form_dict
Get a dictionary with other names for a drug and alternative forms of the drug name.\
This function is redundant (with *get_narkopedia_map*) and will be removed in the future.

    :param drugs: dataframe containing drug data (narkopedia)
    :return: dictionary (string: {string, string}) of drug name and alternative name forms and names

### search
Find docs containing matching query.\
This function makes use of the TextSearch library to find a given string, contained in the input list, in the given texts.
The function is used in *ngrams_describing_drug* in *ngrams.py*.

    :param query: list of strings a doc has to contain to be returned
    :param docs: list of strings (docs) to be searched
    :return: list containing docs with query

### find_drug_forums
Find forums with names containing names of drugs.\
This function finds the forums about a drug. The forums are named after the drugs they are about, so this is a good way of finding the forums needed for detailed analysis. It uses a couple of predicates connected with the *or* operator to find the relevant forums.\
The function is currently not used in the project.

    :param drugs_name: list of strings containing drugs name
    :param forums: dataframe with forum data, including forum names
    :return: dataframe of forum infos with looked-for names

### get_sentences
Get sentences from posts.\
This functions takes the posts and preprocesses them using the nlp library. During this preprocess sentences are created, which are themselves cleaned using gensim and appended to the result list.\
The function is used directly in the interface.

    :param posts: dataframe with posts data
    :param content_col: string containing content column name
    :return: array of strings containing sentences

### term_filter
Checks if given terms are valid using predicate.\
This function creates a list of terms that do not fulfill the predicate (lambda function) passed as the argument and compares it to an empty list. \
The function is used in *ngrams_describing_drug* in *ngrams.py*.

    :param terms: list of string terms to check
    :param predicate: function representing condition a term has to fulfill in order to be valid
    :return: True if all of the terms fulfill condition

# word2vec.py

### load_model_from_file
Load a word2vec model from file.\
This function is useing the gensim library to load a word2vec model from the specified file. The file can be found [here](https://fasttext.cc/docs/en/pretrained-vectors.html).\
The function is crucial in using the word2vec model and should obviously be used first when loading one.

    :param filename: string containing file name with model
    :return: model of keyed vectors

### finetuned_model
Creates a drug model based on the model provided, saves it to file.\
This function creates a new word2vec model and improves it. It should be used before using the model for detection of new drug names and symptoms.

    :param model: base model on top of which to build the new one
    :param sentences: list of string sentences to build the vocabulary of the new model with
    :param vector_file: string name of file containing vectors to intersect
    :param save_format: string format of vectors for saving
    :param save_file: string file name for saving
    :param size: int parameter for new model creation
    :param min_count: int parameter for new model creation
    :return: new drug model

### find_new_drug_names
Find new potential drug names based on current drug names and word2vec model.\
This function finds new drug names using the word2vec model and appends the words it found most probable to be drug names to the result list. It also filters the words by checking if they are already known drug names, if they are whitelisted and if they end in a "bad vowel", which could indicate a case other than nominative. Words which are too short are also filtered out.\
This function is directly used in the interface.

    :param drug_names: list of current analysed drug names
    :param model: current word2vec model
    :param top: similar matching parameter
    :return: array of strings containing potential new drug names

### find_similar_words
Find words similar to the given word.\
This function uses a queue of word and level number tuples to determine the most similar words to the given one. Depending on the *max_depth* parameter, it can return a list of synonyms of the n-th order, where n is the *max_depth*. The returned list does not contain duplicates.\
The function is used inside of the *find_symptoms* function below.

    :param word: string word to search for similarities for
    :param model: trained word2vec model
    :param per_level: int with how many words to analise per similar found
    :param max_depth: int depth of similarities tree
    :return: list of strings containing words similar to input word

### find_symptoms
Finds similar symptoms to the ones provided.\
This function find similar symptoms using the *find_similar_words* function above. If the new symptoms are the same as the symptoms provided, they are discarded and returned only in the first return list.\
The function is used directly in the interface.

    :param symptoms: list of string symptoms
    :param model: trained word2vec model for finding similarities
    :param synonyms: dictionary of synonyms
    :param per_level: int with how many words to analise per similar found
    :param max_depth: int depth of similarities tree
    :return: list of string similar symptoms

### create_symptom_dict
Create a dictionary of symptom synonyms.\
This function uses a synonym dictionary to find the lemma of a given symptom and then uses the lemma to find all words connected to this lemma.\
The function is not used in this project and will be improved in the future.

    :param symptoms: list of string symptoms
    :param synonyms: dictionary of synonyms
    :return: new dictionary of symptom synonyms