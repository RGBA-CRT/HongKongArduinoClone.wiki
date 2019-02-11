[English](https://github.com/RGBA-CRT/HongKongArduinoClone/wiki/Detect-the-SA-1-Cartridge#stable-connection-method-for-sa-1-cart)

# 比較的安定する接続方法
SA1カセットは認識が難しく、なかなかゲームタイトルが出ません。  
具体的な解決方法はわかりませんが、以下の手順で接続すると安定する確率が高いように思われます。
安定状態に突入すると、SA1カセットを取り外して別のSA1カセットに接続しても一発で認識します。　　

## 前準備  
* RST SWをRST by CICにする　　
* ~~二股USBケーブルやACアダプタでArduinoに十分な電力を供給する  
    スマホの5V2A充電器が良いらしい。 [ソースはsanni氏のwiki](https://github.com/sanni/cartreader/wiki/Dumping-SA1-cartridges)~~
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
# Stable connection method for SA-1 cart
(Google Transrator)
The SA1 cartridge is difficult to unlock. I do not know how to solve.
However, it seems that there is a high probability of stability when connecting with the following procedure.

# Preparation
* Set [RST SW] to [RST by CIC]
* ~~Provide sufficient power to Arduino with double power USB cable or AC adapter  
   The smartphone's 5V2A charger seems to be good. ([from sanni's wiki](https://github.com/sanni/cartreader/wiki/Dumping-SA1-cartridges))~~
## Connection
1. Insert USB connector into Arduino
1. Confirm that [CIC STAT LED] is lighted 
1. Confirn [CIC STAT LED] is off when pushing [CIC RST]
1. If it can not be confirmed, return to step 1
1. Press Connect button on HongCongArduino
1. When the game title is displayed, procedure is done

## If the game title is not displayed
1. Press the CIC RST button
1. Press GetCartInfo button on PC
1. When the title is displayed, procedure is done

## If the game title still does not appear
1. Unplug the USB cable from Arduino
1. Redo from step 1 of  Connection
