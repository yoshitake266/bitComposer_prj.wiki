## Flaskとは
  - Webアプリケーションを作るためのフレームワーク
  - Pythonでアプリケーションを簡単に作れる

## インストール
```bash
   $ pip install Flask
```
## フォルダの構成
  - templates : HTML文書を入れる
  - static : cssを入れる
  - run.py : サーバの起動

## Hello Worldを表示
  run.py
  ```python
    from flask import Flask
    
    app = Flask(__name__)
    @app.route('/') #localhost:5000//
    def index():
      return 'Hello World'
    
    if __name__ == '__main__':
      app.run(debug=True) #  開発者モードでサーバを立ち上げる
  ```

## 複数のHTMLを配置
  run.py
  ```python
    @app.route('/') 
    def index():
      return 'Hello World'

    @app.route('/aloha')  #localhost:5000/aloha
    def hello():
      return 'Aloha World'

    @app.route('/ciao')  #localhost:5000/ciao
    def ciao():
      return 'Ciao World'
  ```

## routeにパラメータを渡す
  run.py
  ```python
    @app.route('/<country>')  #localhost:5000/japan
    def hello(country):
      return f'Hello {country}'  #Hello japan

  ```
## templateを用いてHTMLを表示
  - ディレクトリ
    - static
      - hello.html
    - run.py

  hello.html
  ```html
  <!doctype html>
  <html>
  <head>
    <meta charset='utf-8'>
    <title>Hello World</title>
  </head>
  <body>
    <h1>Hello World</h1>
  </body>
  </html>

  ```
  run.py
  ```python
    from flask import render_template

    @app.route('/')
    def hello():
      return render_template('hello.html')
  ```

## FlaskのテンプレートエンジンであるJinja2
  - Flask用のJavaScriptのようなもの
