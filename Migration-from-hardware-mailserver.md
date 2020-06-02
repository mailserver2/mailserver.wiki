You need to edit `docker-compose.yml` and `.env`.

## docker-compose.yml

You have to change your docker-compose.yml and replace `hardware` with `mailserver2`.

For example change:

`image: hardware/mailserver:${MAILSERVER_DOCKER_TAG}`

to:

`image: mailserver2/mailserver:${MAILSERVER_DOCKER_TAG}`

## .env

There is only a `latest` tag for now. Change `MAILSERVER_DOCKER_TAG` to `latest`

## After you migrate you can't go back