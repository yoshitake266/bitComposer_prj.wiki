## Flaskとは
  - Webアプリケーションを作るためのフレームワーク
　　- フレームワーク : アプリの基盤となるソフトウェア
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
## Anaconda Promptで起動
```cmd
> python run.py
```
- 開発者モード
```cmd
> set FLASK_APP=run.py
> set FLASK_ENV=development
> flask run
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

## 送信されたファイルをアップロード・ダウンロード
  
  run.py
  ```python
    import os
    from flask import Flask, flash, request, redirect, url_for
    from flask import render_template
    from flask import send_directory
    from werkzeug.utils import secure_filename
    from datetime import timedelta

    UPLOAD_FOLDER = './uploads'
    #許可する拡張子
    Allowed_Extentions = {'txt', 'pdf', 'png'}

    app = Flask(__name__)
    #ダウンロードするフォルダ
    app.config['UPLOAD_FOLDER'] = UPLOAD_FOLDER
    #アップロードファイルの容量(16MBまで)
    app.config['MAX_CONTENT_LENGTH'] = 16 * 1024 * 1024

    def file_allow(filename):
      return '.' in filename.split('.', 1)[1].lower() in Allowed_Extentions

    @app.route('/', methods=['GET','POST'])
    def upload_file():
      #送信にファイルがあるかチェック
      if 'file' not in request.files:
        flash('No file part')
        #送信元のurlを返信
        return redirect(request.url)
      file = request.files['file']

      if file.filename == '':
        flash('No selected file')
        return redirect(request.url)
      elif file and allowed_file(file.filename)
        filename = secure_filename(file.filename)
        #ファイルを保存
        file.save(os.path.join(app.config['UPLOAD_FOLDER'], filename))

      return render_template('form.html')

    @app.route('/uploads/<name>')
    def download_file(name):
      #フォルダのファイルをダウンロード
      return send_from_directory(app.config['UPLOAD_FOLDER']), name)

    if __name__ == '__main__':
      app.run(debug=True)

　```
