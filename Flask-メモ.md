## Flaskとは
  - Webアプリケーションを作るためのフレームワーク
  - Pythonでアプリケーションを簡単に作れる

## フォルダの構成
  - templates : HTML文書を入れる
  - static : cssを入れる
  - run.py : サーバの起動

## Hello Worldを表示
  run.py
  ```python
    from flask import Flask
    
    app = Flask(__name__)
    @app.route('/') #トップページ
    def index():
      return 'Hello World'
    
    if __name__ == '__main__':
      app.run(debug=True) #  開発者モードでサーバを立ち上げる
  ```