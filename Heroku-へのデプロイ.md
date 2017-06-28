# 参考にしたサイト
[たった5分でDjangoアプリをherokuにデプロイする方法](http://qiita.com/kilhyungdoo/items/ae0b4d2970bc0937e884)

# Heroku toolbelt インストール

```
$ brew install heroku
```

# アカウント認証

```
$ heroku login
Enter your Heroku credentials:
Email: naninuneter55@gmail.com
Password: **************
Logged in as naninuneter55@gmail.com
```

# PostgreSQL導入

## インストール

```
$ brew install postgresql
```

## パスを通す（~/.bash_profile)

```
export PATH=/usr/local/Cellar/postgresql/9.6.3/bin:"$PATH"
```

# Django環境を構築

## Django関連ライブラリ一式をダウンロードする

```
$ workon xxx
(xxx) $ pip install django-toolbelt
(xxx) $ pip freeze
dj-database-url==0.4.2
dj-static==0.0.6
Django==1.11.2
django-toolbelt==0.0.1
gunicorn==19.7.1
psycopg2==2.7.1
pytz==2017.2
static3==0.7.0
(xxx) $ pip freeze > requirements.txt
```

## Procfile作成し、以下の内容を記述

```
web: gunicorn djangotutorial.wsgi --log-file -
```

## ローカルサーバーを起動

### foreman の再インストール（command not foundとなるため）

```
(xxx) $ sudo gem uninstall foreman
Password:
(xxx) $  sudo gem install foreman
Fetching: thor-0.19.4.gem (100%)
Successfully installed thor-0.19.4
Fetching: foreman-0.84.0.gem (100%)
Successfully installed foreman-0.84.0
Parsing documentation for thor-0.19.4
Installing ri documentation for thor-0.19.4
Parsing documentation for foreman-0.84.0
Installing ri documentation for foreman-0.84.0
2 gems installed
(xxx) $ which foreman
/usr/local/bin/foreman
```

### ローカルサーバーを起動

```
(xxx) $ foreman start
19:37:11 web.1  | started with pid 11284
19:37:12 web.1  | [2017-06-28 19:37:12 +0900] [11284] [INFO] Starting gunicorn 19.7.1
19:37:12 web.1  | [2017-06-28 19:37:12 +0900] [11284] [INFO] Listening at: http://0.0.0.0:5000 (11284)
19:37:12 web.1  | [2017-06-28 19:37:12 +0900] [11284] [INFO] Using worker: sync
19:37:12 web.1  | [2017-06-28 19:37:12 +0900] [11287] [INFO] Booting worker with pid: 11287
```
http://localhost:5000/polls/ でアクセスできればOK

# Django設定

settings.pyの最後尾に以下の内容を追加

```
# Parse database configuration from $DATABASE_URL
import dj_database_url
DATABASES['default'] =  dj_database_url.config()

# Honor the 'X-Forwarded-Proto' header for request.is_secure()
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')

# Allow all host headers
ALLOWED_HOSTS = ['*']

# Static asset configuration
import os
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
STATIC_ROOT = 'staticfiles'
STATIC_URL = '/static/'

STATICFILES_DIRS = (
    os.path.join(BASE_DIR, 'static'),
)
```

wsgi.pyを以下の内容で書き換える

```
import os
from django.core.wsgi import get_wsgi_application
from dj_static import Cling

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "djangotutorial.settings")

application = Cling(get_wsgi_application())
```

# herokuへデプロイ

## herokuにリポジトリを作成（アプリケーションの登録）

```
(xxx) $ heroku create djangotutorial2
```

## HerokuでGitHub連携設定

## dynoの数を設定

```
(xxx) $ heroku ps:scale web=1
```

## ブラウザから確認

```
$ heroku open
```

## DBマイグレーション

```
(xxx) $ heroku run bash
~$  ./manage.py makemigrations
~$  ./manage.py migrate
./manage.py createsuperuser
Username (leave blank to use 'u12051'): admin
Email address: admin@foo.com
Password: 
Password (again): 
Superuser created successfully.
~$  exit
```