Downsides of using the central bot instance:
- you give your API key to us
- it may go down unexpectedly
- in case of a backwards-incompatible change, the bot will break for you until you upgrade your website

Only self-host if you know what you're doing, we only provide limited support for self-hosting.

## Stateless mode (recommended)
Does not require a database, only allows one website and one Discord server. This is the easiest to set up and recommended for everyone hosting a bot for their website.

### Using docker (recommended)
1. Download the [example stateless docker-compose file](https://raw.githubusercontent.com/NamelessMC/Nameless-Link/master/docker-compose.prod-stateless.yaml) and save it as `docker-compose.yaml` (right click the link -> save as)
2. Fill in the required settings and read the comments about making the bot accessible outside of the container
3. Start in foreground using `docker-compose up`. If it works, start in background using `docker-compose up -d`.

### Manually

1. Install Java 11 or higher (e.g. `apt install openjdk-11-jre-headless`)
2. Download the bot jar file [here](https://ci.derkad.es/job/Nameless%20Link/) or compile it yourself by cloning the repository and running `mvn package shade:shade`
3. Set [environment variables](https://github.com/NamelessMC/Nameless-Link/wiki/Environment-variables) then start the bot using `java -jar yourfile.jar`

## Database mode
This is what we use to host the central bot.

### Using docker
1. Download the [example postgres docker-compose file](https://raw.githubusercontent.com/NamelessMC/Nameless-Link/master/docker-compose.prod-postgres.yaml) and save it as `docker-compose.yaml` (right click the link -> save as)
2. Fill in the required settings and read the comments about making the bot accessible outside of the container
3. Start in foreground using `docker-compose up`. If it works, start in background using `docker-compose up -d`.

There is no systemd service file or example start script available at this time.