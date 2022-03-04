ファイルパス  /webapp/static/WEBPIANO.js

{pckey =　キーボードのキー

pianoKey: 0 =　音源の配列から音を出す(黒鍵と白鍵の音の配列に注意)

abcKey: "A,," 　=　abc記法の入力　
}

`
const keyMap = [
                { pcKey: "a", pianoKey: 0 , abcKey: "A,,"}, `


注意　HTNLの対応するキーも変えてください。( A の部分を変えましょう)

`<div class="piano-key white-key" data-key-num="0"><span class="key-label"> A </span></div><!-- ラ A -->
`

対応するキーが分からなくなりますので表を作るとわかりやすいです。