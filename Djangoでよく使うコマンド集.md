### 仮想環境の構築

```
$ python3 -m venv myvenv
```

### migrate!
```
$ python manage.py migrate
```

### djangoサーバの立ち上げ
```
$ python manage.py runserver
```

### アプリケーションの作成
```
$　python manage.py startapp [application名]
```

### migrationファイルの作成
```
$ python manage.py makemigrations [モデル名]
```
### superuserの作成
```
$　python manage.py createsuperuser
```