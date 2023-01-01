# local docker deploy
* install docker
* install ngrok and run
  ```bash
  ngrok http 8000 [--subdomain=<subdomain>]
  ```
* create `.env` file from `.env_example`
* [build and] run
  ```bash
  docker-compose up [--build] -d
  ```
* optional, modify `wait.sh` to recreate initial data
* create Django Admin user
  ```bash
  docker exec -it gi-stat-app /bin/sh
  python manage.py createsuperuser
  ```
* stop  
  ```bash
  docker-compose down
  ```
