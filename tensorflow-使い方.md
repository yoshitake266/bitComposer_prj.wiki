## TensorflowでRNNを使う
- [tensorflowでRNN,LSTM,GRU](https://www.tensorflow.org/guide/keras/rnn?hl=ja)

## 学習モデルを作る
```
model = Sequential()
model.add(Lambda((lambda x: x/data_length), input_shape=(network_input.shape[0], network_input[1])))
#学習データにラムダ式で前処理

model.add(LSTM(100, return_sequences=True)) 
# return_sequences: 時系列データの途中のデータを学習に含めるか

model.add(LSTM(100))

model.add(Dropout(0.3)) #ノードを減らす

model.add(Dense(10)) #全結合層  引数: 入力ノード数

model.add(Activation('softmax')) # 最終的な出力関数
```

## 重みの保存
- [モデルの保存](https://www.tensorflow.org/tutorials/keras/save_and_load?hl=ja)