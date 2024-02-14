## Creating a forum using docker
* `curl -sSL https://raw.githubusercontent.com/bitnami/containers/main/bitnami/discourse/docker-compose.yml > docker-compose.yml`
* `nano docker-compose.yml`
  * services: -> postgresql: -> environment:
    * `- POSTGRESQL_PASSWORD=hunter2`
  * services: -> discourse: -> environment:
    * `- DISCOURSE_DATABASE_PASSWORD=hunter2`
    * `- DISCOURSE_HOST=docker01-eitan`
  * services: -> sidekiq: -> environment:
    * `- DISCOURSE_DATABASE_PASSWORD=hunter2`
    * `- DISCOURSE_HOST=docker01-eitan`
  * save and exit
* `docker compose up -d`