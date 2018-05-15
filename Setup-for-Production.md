**last changed for Release 0.4**

To Setup the gamer-profile clone it to your desired directory with [git@github.com:lkochniss/gamer-profile.git](git@github.com:lkochniss/gamer-profile.git) or use the latest [Release](https://github.com/lkochniss/gamer-profile/releases).

I host the application on a root-server without docker-compose, but I use docker-compose to build my assets via webpack and yarn.

To install the project run `composer install`. The next step is up to you to switch the parameter values within the .env with your desired values. To have a working gamer-profile you'll need at least to fill the following
* STEAM_API_KEY
* STEAM_USER_ID
* STEAM_USER_NAME
* DATABASE_URL
* USER_NAME
* USER_PASS
* CSRF_SECURITY_LOGIN_TOKEN
* GA_TRACKING

You'll get an API Key at the [official Steam Page](https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0ahUKEwjEkZzAw97YAhWCy6QKHVF8Dh0QFggoMAA&url=https%3A%2F%2Fsteamcommunity.com%2Fdev%2Fapikey&usg=AOvVaw281oTTbCiOWCk-gtN5C5mM) and the Steam ID can be found via [Steam ID](https://steamid.xyz). You need the Steam64 ID. **As soon as you think about using this project on a public server you have to change all the other parameters as well. **

Next you'll need to setup three cron-jobs to have the project working as expected:
## bin/console steam:create:new 
This will check your whole game list and add new games to the database. It will also add the game's default Steam price and the number of achievements to the overall gamestats. If you have more than 100 entries you'll run into a 'Too Many Requests' Error on setup. So it might be a good idea to run this command till everything is added manually within an hour. Thereafter a cron once a day after midnight is more then enough.

## bin/console steam:update:recent
This command will read through your recently played games (last 14 days) and update their recently played time and their overall played time. If the overall playtime changes, the command will generate a Game Session with the difference. The changes will also be persisted to the overall gamestats. This command can only be triggered once a day before midnight. I suggest 11:50.

## bin/console steam:update:oldest
The update oldest command will update the game information of the 20 least updated games so that the basic information will be updated once in a while. The cron can be executed as often as wanted, because it won't generate a Game Session. I run it once a night at 11:30.