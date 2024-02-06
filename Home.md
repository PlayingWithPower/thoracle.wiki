# Commands and Usage

## Basic Usage
`/log [@player2] [@player3] [@player4]` - This logs a match with you as the winner.  All arguments required.

`/draw [@player2] [@player3] [@player4]` - This logs a draw.  Can be enabled or disable via config.  Points are configurable (see below).  Counts towards raw points but does _not_ count towards your winrate.

`/profile` - Shows your season and server profile.

`/leaderboard {season}` - Shows the leaderboard for the current season.  Optional `season` argument lets you see past season leaderboards.

## Decks

`/deck use [name]` - Sets your current deck.  Used when logging games.  

`/deck create [name] {deck-list}` - Creates a new deck under your profile.  You can submit an optional URL as the `deck-list`.  Only deck listing sites allowed.

`/deck list` - shows a list of your current decks

`/deck delete [name]` - deletes a deck of the chosen name

`/deck rename [name] [new-name]` - renames a deck.

`/deck set-list [name] [new-deck-list]` - adds or overwrites a deck list link for a given deck. 

`/deck stats {name}` - Gives stats about a deck.  If the name argument isn't supplied, it will give stats about your currently selected deck. 

## Seasons

`/season start {name}` - starts a new season.  Name argument optional.  

`/season info {name}` - get information about a season.  If no argument given, current season is used.  

`/season end` - ends the current season. 

## Matches

`/match accept [match]` - Accepts a match with a given match ID. Sets it from pending to approved.

`/match pending` - lists pending matches in the current season.

`/match delete [match]` - Deletes a match with a given ID from the season. 

`/match disputed` - Lists disputed matches in the current season. 

`/match list` - Lists all matches you've played in.

## Configuration

`/config minimum-games [amount]` - Number of games required to be seen on the leaderboard.

`/config points-gained [amount]` - Amount of points awarded when someone wins a match.  

`/config points-lost [amount]` - Amount of points deducted when someone loses a match.

`/config enable-draws [enabled True|False]` - Enables or disables draw functionality on your server.

`/config points-per-draw [amount]` - Amount of points given per draw.  Given to all players in the logged game.

`/config deck-limit [amount]` - Maximum decks a player can have on their server profile.

`/config dispute-role [role] [unset True|False]` - Roles that will be added to disputed threads.  Set the `unset` value to True to remove the role from being notified.  