## 環境構築
#### 1.コンテナ起動
```bash
$ cd project-LG/src/api/v1/django-project/
$ docker-compose up -d
$ docker-compose ps -a
     Name                   Command               State                       Ports                    
-------------------------------------------------------------------------------------------------------
nginx-backend    /docker-entrypoint.sh ngin ...   Up      0.0.0.0:8080->80/tcp,:::8080->80/tcp         
nginx-frontend   /docker-entrypoint.sh /wai ...   Up      0.0.0.0:80->80/tcp,:::80->80/tcp             
pgadmin4         /entrypoint.sh                   Up      443/tcp, 0.0.0.0:5431->80/tcp,:::5431->80/tcp
postgres         docker-entrypoint.sh postgres    Up      0.0.0.0:5432->5432/tcp,:::5432->5432/tcp     
python-backend   gunicorn --bind :8000 conf ...   Up      8000/tcp                                     
web-frontend     docker-entrypoint.sh bash  ...   Up      0.0.0.0:3000->3000/tcp,:::3000->3000/tcp
```
#### 2.マイグレーション実行
**初回起動時**
```bash
$ bash backend/web-back/sh/migrate.sh
```
**ロールバック**
```bash
$ bash backend/web-back/sh/migrate.sh rollback
```
## アクセスページ
|page|url|
|:---|:---|
|Django 管理サイト|http://localhost:8080/admin/|
|pgAdmin 4|http://localhost:5431/|
|サンプルページ|http://localhost/|