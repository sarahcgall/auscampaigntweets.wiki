## Connecting to Twitter
The tweets and accompanying tweet data from the two timelines, was retrieved using the `rtweet` library. *Note, the `rtweet` library does not permit the downloading of geographic or user information without a Twitter API and therefore these data have not been included in the analysis.*

```
shorten <- get_timeline("@billshortenmp", n = 3200)
morrison <- get_timeline("@ScottMorrisonMP", n = 3200)
```


## Cleaning the Data
The data were then cleaned and stored in three dataframes, `shorten_campaign`, `morrison_campaign` and `leaders_campaign` (a merged dataframe of the aforementioned dataframes), and for analysis. This initial process included:

1. Converting the `created_at` variable, which held the dates and times tweets were collected at, to Australian Eastern Standard Time; 

2. Filtering the 3,200 tweets for only tweets tweeted during the 2019 Australian Federal Election Campaign (between 11 April 2019 and 18 May 2019);

3. Filtering the 90 variables to only include those required for analysis; and

4. Creating new variables.


***Variables included:*** name of the leader (`MP`); the date and time tweeted (`created_at`); the text of the tweet (`text`); the device used to tweet (`source`); the character length of the tweet (`display_text_width`); the type of tweet - original, reply, quote, or retweet (`type`); number of likes (`favorite_count`); number of retweets (`retweet_count`); total number of likes and retweets (`total_count`); hashtags used (`hashtags`); the link used (`urls_expanded_url`); the photo used (`media_expanded_url` & `media_type`); mentions used (`mentions_screen_name`); information about quoted tweets and retweets (`qr_favorite_count`, `qr_retweet_count`, `qr_screen_name` & `qr_followers_count`).