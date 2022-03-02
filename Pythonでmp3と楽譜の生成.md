# midi2audioでmidiからmp3に変換

## FluidSynthとmidi2audio,soundfontのインストール
注: `windowで使う場合インストール後に環境PATHにbinフォルダを通す必要があります`

まずは[FluidSynth](https://github.com/FluidSynth/fluidsynth/releases)をインストールします。<br>
次に、Pathを通します。<br>
Pathを通したら、`pip install midi2audio`をコマンドプロンプトに入力します。<br>
これでmidi2audioのインストールは完了です。<br>
soundfontはどこかでダウンロードしてください。

## 使うとき
使うときは `from midi2audio import FluidSynth`と入力します。<br>
`fs = FluidSynth(sound_font="インストールしたサウンドフォントのパス")`と入力して、<br>
`fs.midi_to_audio('変換したいmidi','変換した後のフォーマット')`と入力します。

# music21で楽譜の生成
## Lilypondのインストールとmusic21にパスを通す
まずは[lilypond](https://lilypond.org/download.ja.html)をインストールします。使っているOSのやつをインストールしてください。<br>
次に、music21にPathを通します。通し方は
```
from music21 import *
us = environment.UserSettings() 
us.create() #最初の時だけ
us['lilypondPath'] = 'C:/LilyPond/usr/bin/lilypond.exe' #lilypond.exeへのPath
```
です。

## 使い方
`from music21 import *`を入力します。<br>
音符は適当に入力してください。<br>
入力し終わったら、
```
　 midi_stream = stream.Stream(音符)
   midi_stream.write('lily.png', '出力したいパス')
```
と入力すれば楽譜が出てきます。

# 参考記事
- [music21 インストール・動作確認まで](https://ameblo.jp/delphinus1024/entry-12365205195.html)
- [FluidSynth GitHub](https://github.com/FluidSynth/fluidsynth)
- [PythonでMIDIをMP3またはWAV形式に変換](https://qiita.com/NoriakiOshita/items/7696ce5fa42d4cc02b0c)