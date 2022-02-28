
# apache2のインストール
```
$ sudo apt install apache2 
#インストール後にデフォルトのWebページの表示確認をしておく
```

# mod_wsgiのインストール
```
$ apt-get install libapache2-mod-wsgi-py3
```

# test.pyを作成
```
from flask import flask

app = Flask(__name__)

@app.route('/')
def hello():
    return 'hello'

if __name__ = '__main__':
    app.run()
```

# wsgi.pyを作成
```
import sys
sys.path.insert(0,'/var/www/html/app') #rootからappへのファイルパス
from app import app as application #flaskのappをインポート
```
### フォルダ構成
- myapp
  - test.py
  - wsgi.py

# flaskをApacheのデフォルトぺージに設定
プロジェクトフォルダを/var/www/html/appにリンク 
```
$ sudo ln -sT ./myapp /var/www/html/app
```

apacheのデフォルトの設定ファイルを編集 (新しく作ってもよい)
```
$ sudo vi /etc/apache2/sites-enabled/000-default.conf
```
```
<VirtualHost *:80>
    DocumentRoot /var/www/html

    WSGIDaemonProcess app threads=5
    WSGIScriptAlias / /var/www/html/app/wsgi.py
    WSGIApplicationGroup %{GLOBAL}
    <Directory app>
        WSGIProcessGroup app
        WSGIApplicationGroup %{GLOBAL}
        Require all granted
    </Directory>
</VirtualHost>
```
# apacheを再起動
```
$ sudo service apache2 restart
```

# 実装にあたっての注意
- pythonのライブラリはsudoでインストールしなければ使えない
- pythonプログラムの中のファイルパスはrootディレクトリからの絶対パスで指定
- もしサーバエラーが起こったら `/var/log/apache2/error.log`をcatコマンドで見てみる
- 権限によってファイルがアクセスできないことがあるのでファイルやフォルダの権限の確認をする

### 参考記事
- [Ubuntu + Apache + Python + Flaskでサーバ構築](https://gb-j.com/column/ubuntu-flask/)
- [Flask 公式(日本語)](https://msiz07-flask-docs-ja.readthedocs.io/ja/latest/deploying/mod_wsgi.html)
- [Apacheのログの確認方法](https://nodoame.net/archives/5334)