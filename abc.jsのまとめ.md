# abc.jsは楽譜作成と楽譜の表示ができる
[サンプルコード](https://codesandbox.io/s/5379j4jowp)
* ## インストール   
`$ npm i abcjs` 
* ## 読み込み 
`import abc.js from "abc.js";`

# 使用API
## 楽譜を表示するコード　
`abcjs.renderAbc(${楽譜描画先要素のID}, ${ABC譜面});`

[サンプルコード](https://codesandbox.io/s/5379j4jowp)
## 曲のタイトル 作者の名前 
`T:作品名`
`C:作者の名前`
[参考資料](https://qiita.com/stkay/items/08e7fe5ec1f5546f89a8)