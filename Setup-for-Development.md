**last changed for Release 0.4**

To Setup the gamer-profile clone it to your desired directory with [git@github.com:lkochniss/gamer-profile.git](git@github.com:lkochniss/gamer-profile.git).

Next you need make and either docker with docker-composer for a containerized environment or at least php, composer, node and yarn installed locally.

To install the project run `make install`. This will execute a composer install, ensure, that the docker-compose is on project root build the docker images and copy the .env.dist file as .env

The next step is up to you to switch the parameter values within the .env with your desired values. To have a working gamer-profile you'll need at least to fill the following
* STEAM_API_KEY
* STEAM_USER_ID
* STEAM_USER_NAME

You'll get an API Key at the [official Steam Page](https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0ahUKEwjEkZzAw97YAhWCy6QKHVF8Dh0QFggoMAA&url=https%3A%2F%2Fsteamcommunity.com%2Fdev%2Fapikey&usg=AOvVaw281oTTbCiOWCk-gtN5C5mM) and the Steam ID can be found via [Steam ID](https://steamid.xyz). You need the Steam64 ID.

After filling the .env file with the required variables you can run `make rebuild-db` to create a database with all tables and some test-fixtures. The profile should now be useable on localhost:8080 and the backend via localhost:8080/admin with default user admin and default password admin. Both can be changed via .env file.