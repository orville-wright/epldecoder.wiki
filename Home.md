Welcome to the epldecoder wiki!

As noted in the README, this project is a companion to the English Premiership Fantasy Football game & app.

Most Fantasy Football game players will play the game via the web-browser Javascript app.
Not many people use the mobile apps. There are a few unofficial mobile apps from various developers, and 1 official one from EPL Premiership league themselves.

As of today (11 Setp, 2019), the EPL Fantasy Football game has 6,500,000 players globally.

This platform (epldecoder) does some basic things...
* Its a Python3 application
* It directly accesses (via the unofficial/unpublished EPL API) the core underlying JSON dataset that the webapp and mobile app uses.
* The underlying dataset is decoded on-the-fly and pumped into different data engines that the code can manipulate in realtime
* It output's interesting data in Data science style DataFrame & tables.
* Behind the scenes, the Data science leverages industry standard Pandas & Numpy code, which makes it highly flexible to  augment the core data set with lots of additional & useful computed data (on-the-fly) that is missing in the overall game experience.

For example. below is a **Deep Squad Heat Map**

Its a Data science style table that does full analytics of all the players in **your team**, cross-referenced against **all **the players in **every team** in a specific league (I'm showing the Antarctica country league). - Complex stuff.sec
![Deep Squad Heat Map](https://photos.google.com/photo/AF1QipMdtlCEGFQWrBw5Rp8U4xUSGF6XDJgHCo5VmrXt)


~Orville.