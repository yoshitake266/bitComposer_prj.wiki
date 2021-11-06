# abc.jsは楽譜作成と楽譜の表示ができる


## 1. インストール   (プラグイン)

[abc.js プラグイン](https://www.abcjs.net/#where)

## 2. 読み込み
`<meta http-equiv="Content-Type" content="text/html;charset=utf-8"/>`

` <script src="abcjs-plugin-min.js" type="text/javascript"></script>`

 # 3. 使用API
# 楽譜を表示するコード　
`abcjs.renderAbc(${楽譜描画先要素のID}, ${ABC譜面});`

[サンプルコード](https://codesandbox.io/s/5379j4jowp)
## 曲のタイトル 作者の名前 
`T:作品名`
`C:作者の名前`

##  基準の音価を変える:L
### ABCでは何も指定しない限り、音符は8分音符(1/8)を基準として入力されます。この基準となる音価を変更する場合は、Lフィールドを設定します。
`L:1/4`
`CCCC`
## 調号を変える:K
`K:G`

## 音価を変える
`C1/4 C1/2 C C2 C3 C4`
## 小節線を書く
`|` が小節線になります。
### 例 CCCC | CCCC |
## はたを区切る
`C C CC CCCC`
#  リアルタイム楽譜編集
`new abcjs.Editor(${テキストエリアのID}, {paper_id: ${楽譜描画先要素のID})`
# ライブラリのインポート元を変更

`import abcjs from "abcjs/midi";`

[リアルタイム作曲のサンプルのコード](https://codesandbox.io/s/8lwow11kp0)

# 楽譜のMIDIを再生する

## 使用API

`abcjs.renderMidi(${シークバー描画先要素のID}, ${ABC})`

[MIDI再生のサンプルコード](https://codesandbox.io/s/x3xjjj9vk4?file=/src/index.js)

[参考資料](https://qiita.com/stkay/items/08e7fe5ec1f5546f89a8)

[クイックエディタ](https://editor.drawthedots.com/)