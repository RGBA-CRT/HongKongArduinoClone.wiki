# 比較的安定する接続方法
SA1カセットは認識が難しく、なかなかゲームタイトルが出ません。  
具体的な解決方法はわかりませんが、以下の手順で接続すると安定する確率が高いように思われます。
安定状態に突入すると、SA1カセットを取り外して別のSA1カセットに接続しても一発で認識します。　　

## 前準備  
* RST SWをRST by CICにする　　
* 二股USBケーブルやACアダプタでArduinoに十分な電力を供給する  
    （スマホの5V2A充電器が良いらしい [ソースはsanni氏のwiki](https://github.com/sanni/cartreader/wiki/Dumping-SA1-cartridges)）
## 接続
1. ArduinoにUSBコネクタをさしこむ
1. CIC STATが点灯していることを確認する
1. CIC RSTボタンで消灯することも確認する
1. 確認できなかった場合手順1に戻る
1. HongCongArduinoでConnectボタンを押す
1. タイトルが表示されたらOK

## タイトルが表示されない場合
1. CIC RSTボタンを押す
1. PCでGetCartInfoボタンを押す
1. タイトルが表示されたらOK

## それでもタイトルが表示されない場合
1. ArduinoからUSBケーブル抜く
1. [接続]の手順1からやり直す

![回路図](https://raw.githubusercontent.com/RGBA-CRT/HongKongArduinoClone/master/ss/SA1.png "回路図")  

-----------------------------

