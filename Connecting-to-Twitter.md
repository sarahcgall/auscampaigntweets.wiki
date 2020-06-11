The tweets and accompanying tweet data from the two timelines, was retrieved using the `rtweet` library. *Note, the `rtweet` library does not permit the downloading of geographic or user information without a Twitter API and therefore these data have not been included in the analysis.*

```
shorten <- get_timeline("@billshortenmp", n = 3200)
morrison <- get_timeline("@ScottMorrisonMP", n = 3200)
```