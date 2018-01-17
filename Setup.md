To Setup the gamer-profile clone it to your desired directory with git@github.com:lkochniss/gamer-profile.git

Next you need composer, make and either docker with docker-composer or at least php, node and yarn installed locally. I use composer outside of composer, which is kind of a bad behavior I need to work on but I install my docker-compose as a dependency through composer - so I sticked to using it outside of docker.

To install the project run `make install`. This will execute a composer install, ensure, that the docker-compose is on project root build the docker images and copy the .env.dist file as .env

The next step is up to you to switch the parameter values within the .env with your desired values. To have a working gamer-profile you'll need at least to fill the following
* STEAM_API_KEY
* STEAM_USER_ID

You'll get an API Key at the [official Steam Page](https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0ahUKEwjEkZzAw97YAhWCy6QKHVF8Dh0QFggoMAA&url=https%3A%2F%2Fsteamcommunity.com%2Fdev%2Fapikey&usg=AOvVaw281oTTbCiOWCk-gtN5C5mM) and the Steam ID can be found via [Steam ID](https://steamid.xyz). You need the Steam64 ID.

As soon as you think about using this project on a public server you have to change all the other parameters as well. 