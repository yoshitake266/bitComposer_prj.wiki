[参考文献ピアノ](https://web-breeze.net/web-piano-html5audio/)

[abc.js公式サイト](https://paulrosen.github.io/abcjs/overview/purpose.html)

詳しくは　bitComposer_prj/presentation/Tech_students/WEBpagepiano.pptx

# WEBピアノ解説
#  HTML
### Flaskの継承

 メインページから継承
`{% extends "bcbase.html" %}`

outputmp3に継承
`{% block content %}`

abcjsのプラグインとcssのリンク

    `<script type='text/javascript' src={{ url_for('static', filename='js/abcjs-basic-min.js')}}></script>
    <link rel="stylesheet" href={{ url_for('static', filename='css/abcjs-audio.css')}}>`

送信データ<サーブレット>

`    <form action="/key/syori" method="POST">
    <div id="container-wrap">
        <div id='container'></div>
    </div>`
## 鍵盤


### ID設定
 後にピアノに必要な機能を追加のに使う。
`    <div id="piano-container">
        <div id="piano-wrap"> `


### WEBピアノの作成

白鍵か黒鍵を選択してドレミファの音を出すために配列に番号を振ります。
そして色の指定とサイズの指定をCSSでします。

(div class =白鍵or黒鍵　音を出すための配列=1)対応しているキー(spen =白鍵(黒鍵)のサイズ)

`<div class="piano-key white-key" data-key-num="29"><span class="key-label">,</span></div><!-- レ -->`


### 楽譜表示

`<textarea id='input_notes' name="onpu" readonly="readonly" required></textarea>`

### 音符をボタンで切り替えるようにする

        `<input type="number" id="bpm" name='bpm' value="100" min="60" max="240">
        <button type="button" id='zen' class="btn btn-dark" onclick="but_leng(this);">1: 全</button>
        <button type="button" id='2' class="btn btn-dark" onclick="but_leng(this);">2: 2分</button>
        <button type="button" id='4' class="btn btn-dark" onclick="but_leng(this);">3: 4分</button>
        <button type="button" id='8' class="btn btn-dark" onclick="but_leng(this);">4: 8分</button>
        <button type="button" id='16' class="btn btn-dark" onclick="but_leng(this);">5: 16分</button>
    </div> `

送信ボタン

`
<button type="submit" id='commit' class="btn btn-outline-primary btn-lg" onclick="arrange_note()">送信</button>
`

## textareaのabc記法の文字列の音を流す
```   
      <script type='text/javascript'>
        function selectionCallback(abcelem){
            var note = {};
            for(var key in abcelem){
                if(abcelem.hasOwnProperty(key) &&
                key !== "abslem")
                    note[key] = abcelem[key];
            }
        }
           new ABCJS.Editor('input_notes', { paper_id: "container",
            synth: {
                el: "#audio",
                options: { 
                    displayloop: true,
                    displayRestart: true,
                    displayPlay: true,
                    displayProgress: true,
                    displayWarp: true,
                }
            },
            abcjsParams: {
                generateDownload: true,
                clickListener: selectionCallback
            }
        });
    </script>
</body>
```
