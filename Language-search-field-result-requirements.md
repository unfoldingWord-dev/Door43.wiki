For searching for languages, such as in the language form at the top of the left sidebar of door43.org or on the https://door43.org/obs-upload page, the language results returned to the client should be as followed based on the inputted text:

    if length of input string is <= 3:
        return languages that have a language_code or country_code that "starts with" 
        the entered string
    else:
        return languages where the entered string is found within language_code, 
        language_name, language_region_name