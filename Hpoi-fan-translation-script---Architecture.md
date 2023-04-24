The code is - for now - one big file. 

## The main function

The userscript work is divided into _sections_ - a group of pages with similar architecture and text to translate. 

There's some leftover code that's yet to be moved to sections. 

The section includes resources like:
* translations (a text to replace), 
* places (selectors to html nodes with text to replace), 
and functions like:
* a condition to run the translation, 
* the main translation function, 
* tests if the translation took place. 

There's some global variables (for _places_ and _translations_) and helper functions to translate various dates and text with dictionaries. 


## Resources


_section.translations_ is a map with a language code as a key and dictionaries as a value. 

The dictionary is a collection of texts that may appear in one place of a web page. 

a dictionary name as a value and a collection of Chinese-English pairs as a value. 

An example: 

```
home_user_section.translations = {
en: {
'home_activity_type_filter': {
'全部': 'All',
'情报': 'Info',
'相册': 'Albums',
'用户': 'Users',
'条目': 'Entries',
},
        },
} ; 
```

_section.places_ is a map with identifiers as a key and selectors to pinpoint the node with text to replace. 

It's nice if the translation dictionary and a place key name are the same. 

Example: 

```
home_user_section.places = {
'home-page-searchbox': '.hpoi-search-text',
'profile_stats': '.user-box-content > .text-center > .row > div',
'profile_desc': '.user-box-content-detail > small',
'home_activity_type_filter': 'div.user-home div.action-type ul.action-type-nav > li > a',
} ; 
```

## Section methods 


_isToTranslate_ indicates if the section applies to a loaded web page. Usually checking an URL is enough. Sometimes it needs some node check, like if the user is logged in and see features reserved for registered users. 

_doTranslate_ is the base method to translate text. 

_doTranslateTest_ checks if all text found in *places* got translated. 
