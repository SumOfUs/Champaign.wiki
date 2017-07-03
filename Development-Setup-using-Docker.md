* Install docker (add links to install instructions)
* `cp docker-compose-template.yml docker-compose.yml`
* `docker-compose build`
* `docker-compose run web yarn` #may not be needed if we run yarn after copying app_root
* `docker-compose run web rake db:create db:migrate`
* `docker-compose up`

