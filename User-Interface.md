## UI Areas of Importance

My application's User Interface (UI) is designed to quickly give a balance of general and specific information. At the top of the application, the user can find a few useful bits of general information about the Summoner name the user has entered that is always visible, such as the Summoner Name, Summoner Rank and League Points (LP). This data is always refreshed on startup, and soon will be able to be refreshed at any time.

Below the Summoner Info area the application has a tab view that currently serves two functions: to view the user's information and to compare Summoners. The compare tab is not yet functional. Inside the tab labelled "Solo Queue", the user is presented with their match history of games played in the most recent active season. For each match, the app displays information such as champion played, lane, kill score, KDA, Kill participation percentage, gold per minute, ward score, and creep score (cs) per minute. Some of these areas aren't yet functional. In the future, these statistics will be either red or green to indicate whether they are better or worse than the player's average. 

Eventually, the user will see more information to the right of the match history. This area will contain averages of the user's performance in similar areas that are displayed in the match history.

Known issues (to be fixed in future updates):
* The app takes a very long time to load the first time (around 45 seconds). This is because we are pulling match details from Riot's API for every match in the user's match history. This information is stored during this process, so that when the user reopens the app, the UI should respond much faster (around 6 seconds).
* While the app is starting, the match history gets built in the same thread as the rest of the UI, and as a result the app won't show until it is finished loading the match history.

![App UI](http://i.imgur.com/gRgqnCW.png)