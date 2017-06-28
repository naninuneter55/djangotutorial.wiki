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
$ foreman start
19:37:11 web.1  | started with pid 11284
19:37:12 web.1  | [2017-06-28 19:37:12 +0900] [11284] [INFO] Starting gunicorn 19.7.1
19:37:12 web.1  | [2017-06-28 19:37:12 +0900] [11284] [INFO] Listening at: http://0.0.0.0:5000 (11284)
19:37:12 web.1  | [2017-06-28 19:37:12 +0900] [11284] [INFO] Using worker: sync
19:37:12 web.1  | [2017-06-28 19:37:12 +0900] [11287] [INFO] Booting worker with pid: 11287
```
http://localhost:5000/polls/ でアクセスできればOK


