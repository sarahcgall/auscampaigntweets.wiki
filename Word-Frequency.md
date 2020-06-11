In order to analyse the word frequency of each leader, the data was cleaned and stored in two dataframes, `shorten_words` and `morrison words`. This process included: 

1. Removing all stop words, links, capitalisation and punctuation; 

2. Filtering out 'retweets'; and

3. Lengthening the data into a new variable, `word`, containing each individual word from tweets.


Shorten tweeted a total of 1599 words and on average repeated words twice (*mean = 2.3*) during the campaign. The top ten words account for 17% of total words usage. These words were consistent with the Labor Party's negative messaging, including the *"liberal's cruel cuts to penalty rates, public hospitals, schools, childcare, universities, pensions, the ABC"* and that the liberals were only for the *"top end of town"*. It was also consistent with the Labor Party's positive messaging, including *"a fair go for australia"* and *"labor's fair go action plan"*.

***Shorten's top ten tweet words:***

| **Word**  | **Frequency** |
| ------------- | ------------- |
| labor | 48 |
| live | 43 |
| vote | 30 |
| cuts | 25 |
| labors | 22 |
| liberals | 22 |
| town | 22 |
| fair | 19 |
| change | 18 |
| plan | 18 |


Morrison tweeted a total of 1827 and on average repeated words twice (*mean = 1.9*) during the campaign. The top ten words account for 10% of total words usage. These words were consistent with the Liberal Party's positive messaging of *"building our economy, securing your future"*, *"delivering our plan"*, and *"keeping our economy strong, keeping Australians safe, and keeping Australians together"*.

***Morrison's top ten tweet words:***

| **Word**  | **Frequency** |
| ------------- | ------------- |
| australians | 38 |
| economy | 25 |
| #buildingoureconomy | 21 |
| australia | 20 |
| plan | 19 |
| future | 14 |
| support | 14 |
| home | 13 |
| australian | 12 |
| country | 12 |



The following plot shows the difference in words tweeted by each leader and their frequency.

![WordcloudPlot](https://github.com/sarahcgall/auscampaigntweets/blob/master/figs/WordcloudPlot.png)