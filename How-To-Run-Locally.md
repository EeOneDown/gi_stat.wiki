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
* navigate to `127.0.0.1:8000/tg_bot/enable`
* optional, navigate to `127.0.0.1:8000/admin`
* optional, stop  
  ```bash
  docker-compose down
  ```

# tests & coverage
* to run Django tests
  ```bash
  python manage.py test
  ```
* to run code coverage
  ```bash
  [coverage erase]
  coverage run manage.py test
  coverage [report|html]
  ```