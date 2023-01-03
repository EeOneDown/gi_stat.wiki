# [Django Deploy](https://help.pythonanywhere.com/pages/DeployExistingDjangoProject/)

* clone repo
  ```bash
  git clone https://github.com/EeOneDown/gi_stat.git
  ```
* create venv
  ```bash
  mkvirtualenv --python=/usr/bin/python3.9 <env-name>
  workon <env-name>
  pip install -r requirements.txt
  ```
* create manual web app 
* create db (mysql)
* set ut8 charset
  ```SQL
  ALTER DATABASE <db-name> CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
  ```
* create `.env` file from `.env_example`
* run migrations and initial data
  ```bash
  python manage.py migrate
  python manage.py populate_data
  python manage.py createsuperuser
  ```
* setup static files
  ```bash
  python manage.py collectstatic
  ```
  * [PA page](https://help.pythonanywhere.com/pages/DjangoStaticFiles#set-up-a-static-files-mapping)
  * Go to the **Web** tab on the PythonAnywhere dashboard
  * Go to the **Static Files** section
  * Enter the same URL as `STATIC_URL` in the **url** section
  * Enter the path from `STATIC_ROOT` into the **path** section
* setup WSGI
  ```Python
  import os
  import sys

  # assuming your django settings file is at '/home/<myname>/gi_stat/gi_stat/settings.py'
  # and your manage.py is is at '/home/<myname>/gi_stat/manage.py'
  path = '/home/<myname>/gi_stat'
  if path not in sys.path:
      sys.path.append(path)

  os.environ['DJANGO_SETTINGS_MODULE'] = 'gi_stat.settings'

  # then:
  from django.core.wsgi import get_wsgi_application
  application = get_wsgi_application()
  ```
* reload the app
* navigate to `<host>/tg_bot/enable`
* optional, navigate to `<host>/admin`

# [Scheduled tasks](https://help.pythonanywhere.com/pages/ScheduledTasks/)
* Frequency - `daily`
* Time - `03:00 (UTC)`
* Command
  ```bash
  workon <env-name> && python /home/<myname>/gi_stat/manage.py send_daily
  ```

# Deploy (Pull) script
Create `pull_gistat.sh` in you PA user folder:
```bash
source virtualenvwrapper.sh
cd gi_stat/
git pull
workon venv
pip install -r requirements.txt
python manage.py migrate
# python manage.py collectstatic
```
Add mode:
```bash
chmod +x pull_gistat.sh
```
Now you can simply run 
```bash
./pull_gistat.sh
```
and restart the Web app
