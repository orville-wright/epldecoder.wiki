Making the decision which games to play & invest in is an important weekly game-play decision.

You need to take in a lot of data. Most people don't do this and basically go by **Gut feel**. That's rudimentary and not very scientific.

There's a basic STATISTICAL model behind deciding which games to play.

Here's some real statistical data...

On average, over the past **131 YEARS**...Premier League teams consistently...
* win around 46.2% of home games
* draw 27.52% of the time
* and the away team are victorious in 26.32% of games

A statistical snapshot of the **2016/17 Premier League season**...
* 607 home goals
* 457 away goals
* 49.2% of games won by the home team
* 28.7% of games won by the away team
* 22.1% of games ended in a draw

On average, **since 1992/93**...
* the home team scores around 1.53 goals
* compared to 1.12 for the away team

Home Advantage is a big factor for all soccer teams. Some teams do exceptionally well at home.
To calculate a home advantage for a team, the following statistical algorithm is applied...
* Home advantage = (home goals scored - goals conceded at home) / number of home games played in the season

Within the EPL Premiership Fantasy Football data model, there is a hidden data field that is not exposed to game players. This is the Game Difficulty factor. This number is proprietary value that is computed by the EPL game logic for every fixture team match-up. It indicates a **level of difficultly** for each game fixture pairing. My code (epldecoder) easily accesses this value and uses it as an additional data-point with Home Advantage, to compute which games are to top games to invest in.


My thesis is that 99.9% of all EPL Fantasy Football game players do not compute this simple factor when making the decision on which fixtures to commit and when...
* Choosing which players to play in your gameweek team
* Deciding which players to transfer IN & OUT
* Deciding which player to Captain and Vice Captain
* Deciding which Goal Keeper to play
* Estimating which teams will win
* Estimating which team will loose
* Estimating which teams will score big

