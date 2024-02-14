## Creating a forum using docker
* `mkdir discourse`
* `cd discourse`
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
* stop any containers already using port 80 with `docker compose down` in other dir
* return to discourse dir
* `docker compose up`
* wait a while and see what happens (precompiling starts 19:42:03.52)