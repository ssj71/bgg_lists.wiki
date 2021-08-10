Welcome to the bgg_lists wiki!

Loosely I'm trying to come up with creative, measurable metrics for ranking board games using data on BGG.

This wiki is really just a brain storm dump.

https://boardgamegeek.com/xmlapi2/thing?id=68448&stats=1

vs

https://www.boardgamegeek.com/xmlapi/boardgame/68448?stats=1

I started with a stoutness index, trying to rank games by the "depth" divided by the length, looking for short games that are very replayable and deep. I used the weight data on bgg minus one, divided by the median length span on the game's page. It was ok. I feel ok with the results, but it was a pretty niche group that took interest. Game length seemed a bit innacurate (usually changes by # players) and weight doesn't really show depth but also is proportional to the length, complexity, and number of pages in the rulebook. Additionally there's a bias by game genre (TCGs, abstracts, wargames all "weigh" a bit more).

Currently the BGG rankings are based on the idea of "if lots of people are rating a game highly, it should be top." This is showing lots of "hot" games like Gloomhaven and Nemesis. People are condemning this as "the cult of new," arguing that people are chasing the latest fad and overrating games based on hype but not adjusting ratings a year later when they are no longer playing it and the thrill is gone.

There is a major discussion on Martin's [geeklist](https://boardgamegeek.com/geeklist/269207/alternative-top-100-based-popularity-over-time) where he displayed the top 100 games that have been the most played (by unique players) for the most years. This highlights evergreens such as Catan and Carcasonne, however I think it is a bit like saying McDonalds has sold the most burgers so they are the best. Some people love a big Mac and they are demonstrably good enough (for the price) that people are still buying them, but in my humble opinion we can find a better burger. Additionally this method takes a full year to update results and even then will move too slowly to reflect the current state of gaming. I believe the industry is more dynamic than that. Perhaps with a 5-10 year window it would be a bit more introspective to finding "current classics", but his intent was to showcase the classics and he has accomplished it well.

SO....
I'm coming up with some hybrid system.

I have many things to think through. Are games consumable? YES MOST ARE. Or are better described as a depreciation item where it gets played less and less. [This image](https://boardgamegeek.com/image/5242868/qwertymartin) indicates that even the "evergreens" like Carcassonne have some drop in their ranking by that method. Some things have major drops and some re-surge often due to availability. Even still if a game is the most fun you've ever had on the first 5 plays and then rather mediocre after is it worth getting?

 * Availability - fewer playing if nobody can find it
 * Play Time - fillers are played more and likely by more people
 * Age - people want to try new games even if they like an older one
 * Legacy - these games are intentionally only meant to be played a limited number of times
 * Reporting - data only represents the self-reporting population

data available:
 * unique players
 * total plays
 * copies owned
 * play time
 * rank of most played

Games could be getting played often but not most often, where in a year it gets more plays but any given month it wouldn't appear (e.g. we play the latest hottest game but when we have extra time we always play X). How much churn is there in our play habits? How long does a hot game last?

7th continent seems like a textbook case of one that was really hot, rose to the top 10, and is now falling pretty far relatively quickly (compared to 7 wonders which has been clinging in the top50 since 2012 or so). However looking at the plays for the month relative to copies owned 3.1% of 7th Continent games were played this month versus 2.6% of owned copies of 7 wonders getting played. A similarly "fallen" game, Mechs vs. Minions was played 2.1%, Catan  rings in at 1.1%, Carcassonne at 2.2%, Apples to Apples has 0.3%, Splendor 4.9%, Azul 8.9%, Gloomhaven 12.1%, and Wingspan holds 25.1%!
This would be an interesting list for sure.

Questions:
 * I haven't yet answered how things on Martin's list would change if you did it monthly rather than annually, though I have the data.
 * How much churn is there in our play habits?
 * How long does a hot game last?
 * are there games that are super fun but only for a limited number of plays?
 * what are the best games? Most fun?
 * Is BGG just the cult of new or are we actually getting better games?
 * what are the top shelf to table ratio games
 * are we seeing shifts in the hobby, or just the people on BGG?

I was thinking I'd like to see which games are being *re*played the most, but game length makes that a bit poor and I don't trust the time data on bgg very well. I could grab the play records over some period and calculate some average playtime.

The churn seems pretty high, especially at the top. I think a kickstarter gets delivered, the game launches to 2nd or 3rd most played for the month, then drops off precipitously after the 2nd month. That keeps the number of unique players high even if averaged over 6 months, but then it has to compete with the KS that delivered the months before and after.

I'm liking the "how many of these owned copies are getting played" idea, but it will be limited to once a month I think as I don't think I can access history of copies owned. I could probably piecemeal it from the dates on the ownership entries plus the previously owned, but that sounds a little shaky. I'd like to highlight older games that are still being played frequently, but I'm not sure the best way to do that without just making it a popularity list again. Just dividing unique users over 6 months by current number of copies owned just seems to highlight the hyped games that get a ton of plays at conventions or just after KS delivery. This is where it makes sense to just flat out ban games less than a year old...

I might have better success by fully scraping the players and figuring out which ones own that game and only counting those? Or should I go the other way and scrape the owners and figure out which ones have played more recently? Either way sounds slow and not that much more accurate.

Its very interesting to look at the overlap between Martin's and BGGs top 100 lists. There is probably 50% or more overlap (though radically different order) yet to fully encompass Martin's list you have to extend the BGG rankings to the top 4500 (thanks to apples to apples). Removing that as an outlier you still need 1200. There isn't a high correlation between the most played and top rated lists, but the top 100 are nearly all in the 500 most played (by unique user).

https://boardgamegeek.com/geeklist/272430/most-played-games-all-time-april-2020-version has some good discussion on assigning a point system. The results are pretty good!

## List Ideas:
 * BGG Groupthink - do game average ratings change?
 * biggest losers - (games that have fallen furthest in rank since 2016), want to know dates, ranks, #ratings, should look at how it fell relative to the others in the list at the time of its peak (so don't count new games overtaking it as falling)
 * climbers of the month/year - sliding 30 day window
 * Underrated (the ones we missed) - Highest ( ( avg rating - geek rating ) * number of ratings
    * times nratings is probably going to overpower it, but it would be nice to factor that in, mebbe *log10(nratings)
    * that didn't work, produced games with low avg rating and even lower beysian instead  try (avg rating) / (geek rating) 
    * nrating could be factored in as a ratio to the most rated game
    * would be nice to come up with a "potential" score and maybe a "how much a difference a single review can do" score
 * top 100 by avg rating - meh, you can do that on the browse/advanced search
 * top 50 longest in the top 500 most played (need to play with top N to see where a good sweet spot is) - game popularity half-life
 * 50 highest table/shelf ratio games (out of top 1500?)
    * tried this but unique players heavily favors new games
    * decided to go with it but take unique players over 1 year and remove anything newer than 2 years old (most KS deliver within that window). It still favors the newest games, but a lot of older games still show up.
* games with the largest stable user base, number of unique players who played it in 2 6mo windows in a row, then divide by number owned.
    * played with that but brand new games typically are played most 2 months in a row so each game would spike when the 2 months straddle the 2 periods. There is no way to eliminate just the players that only played for those 2 months (you will eliminate players who play every month, the state is not observable).
 * Want to Play Again? (The Most Replayed Games)
 * Top 100 Churn by Year (Quantified)
    * number of new games entering top 100 that year (which is equal to the number lost)
    * number of games that ONLY appeared in top 100 that year
    * avg time in top 100 of games in the top 100 that year (in months?)
    * median time in top 100
    * probably limited to top 50 due to data availability, would need to parse these https://www.boardgamegeek.com/geeklist/30543/bgg-top-50-statistics-meta-list
 * What to Play? See below

### top games by weight

As pointed out by https://boardgamegeek.com/geeklist/273530/top-games-weight-category game ratings are biased by weight. I could find the top games per weight class. Grabbing weight classes from wikipedia's article on boxing classes:
* Flyweight [1.0-1.5)
* Featherweight [1.5-2.0)
* Welterweight [2.0-2.5)
* Middleweight [2.5-3.0)
* Light-Heavyweight [3.0-3.5)
* Cruiserweight [3.5-4.0)
* Heavyweight [4.0-4.5)
* Super-Heavyweight [4.5-5.0]

## What to Play?
A matrix of top games (by bgg rank) based on number of players and play time
Divide number of players by min and max playtime and provide top 5 for 1,2,3,4,5,6 players for game in:
* 20 min
* 30 min
* 45 min
* 60 min
* 90 min

or less. More than that sounds like you can pretty much play whatever.
Done. TOTAL DUD.

