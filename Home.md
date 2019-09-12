Welcome to the epldecoder wiki!

As noted in the README, this project is a companion to the English Premiership Fantasy Football game & app. See here: https://www.premierleague.com/

* Most Fantasy Football game players play the game via the Javascript web-browser app.
* Some, (not many) use a mobile app to play the game. (It's not a friction-less experience).
* There are a few unofficial mobile apps from various developers, and 1 official one from EPL Premiership league themselves.

As of today (11 Setp, 2019), the EPL Fantasy Football game has 6,500,000 players globally. This is up from 5,800,00 players last season. 

This platform (epldecoder) augments game decision play & does some basic things for the game player experience...
* Its a Python3 application & platform
* It directly accesses (via the unofficial/unpublished EPL API) the core underlying JSON dataset that the webapp and mobile app uses.
* The underlying gameplay dataset is decoded on-the-fly in realtime and pumped into different datastore engines that the code can manipulate and compute on, in realtime.
* It output's interesting Data science style DataFrame tables.
* Behind the scenes, the Data science code leverages industry standard Pandas & Numpy modules, which makes it highly flexible to augment the core data set with lots of additional & useful computed data (on-the-fly) that is missing in the overall game-play experience.

For example. A **Deep Squad Analytical Heat Map**
![Deep Team Heat Map](https://github.com/orville-wright/epldecoderwiki/blob/master/heatmap_analytics_1.png)
This is a Data science table that does full analytics of all the players in **your team**. Those players are then cross-referenced against **all** the players in **every team** within some other league.

* Here, I'm showing my teams 15 players (player ID's are the top column labels), compared to the top 50 teams in the **Antarctica country** league). This type of analysis is complex and not available in any game apps. From this tables, I could very easily plot-out a beautiful visual Heat map graphic. Note: Mohamed Salah (ID# 191), **in my team** is the most shared player across all teams 50 teams. He's appears in 34 other teams.


~Orville.