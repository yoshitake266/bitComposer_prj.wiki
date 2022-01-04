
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

# flaskをApacheのデフォルトぺージに設定
~/appの内容を /var/www/html/appにリンク 
```
$ sudo ln -sT ~/app /var/www/html/app
```

apacheのデフォルトの設定ファイルを編集 (新しく作ってもよい)
```
$ sudo vi /etc/apache2/sites-enabled/000-default.conf
```
```
<VirtualHost *:80>
    DocumentRoot /var/www/html

    WSGIDaemonProcess app threads=5
    WSGIScriptAlias /var/www/html/app/wsgi.py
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
- pythonのライブラリなどはsudoでインストールしなければ使えない
- プログラムの中のファイルパスはrootディレクトリからの絶対パスで指定
- もしサーバエラーが起こったら/var/log/apache2/error_logをlessコマンドで見てみる