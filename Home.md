
I have created a python module, which scrapes the google search for agriculture related keywords.

Salient features:

1. search keywords are custom specifiable.
2. picks the top n google search results (customizable again)
3. Recognizes a pdf file, and extracts text from it.
4. recognizes an html file and extracts text from it.


Questions:
 
1. Right now if we look at a classic query (https://www.google.com/search?q=water+availability+tamil+nadu+agriculture) the results in pdf format are mainly government documents. However, some of html documents are from news websites/blogs. Maybe use human intervention and classify based on known familiar websites?
For example the first result for the above query, is from a world bank website. (http://www.worldbank.org/en/news/feature/2014/07/21/tamil-nadu-irrigated-agriculture-modernization-and-water-bodies-restoration-management-project). Data seems reliable.However, the 4th result is just a discussion board (http://www.indiawaterportal.org/questions/need-info-water-availability-buy-land-agriculture-tamil-nadu), which can be ignored?
Will you have any suggestions? Or i can ignore this part and go ahead with identification and gradation.  Will consider this as fine tuning and will do it after I finish a full prototype development cycle.

Thank You,
Mithun