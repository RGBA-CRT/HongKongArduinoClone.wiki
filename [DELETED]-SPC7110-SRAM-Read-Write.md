# SPC7110のセーブデータの取り扱い
~~SPC7110搭載カートリッジ（天外魔境Zeroなど）は、電源を入れたままHongKongArduinoへ抜き差しすると確実にセーブが消えます。~~
~~したがって、電源切った状態でカートリッジを抜き差しする必要があります。~~
+ **2020/06追記：データが消える原因はカセットの電池が切れでした。以下の記述に従う必要はありません。**

読み込み：
1. USBケーブルを抜く
2. クロック回路とカセットを接続
3. USBケーブルを接続
4. HongKongArduinoCloneで接続
5. SRAMダンプ

書き込み：
1. Write SRAM
2. USBケーブルを抜く

~~このために電源スイッチつけた方が良いかも.~~
~~他のカセットのようにホットプラグできる方法がわかる方は是非教えてください~~

-------------------
# Warning for the SPC7110 Save-data
~~The SPC7110 cartridge (such as Far East of Eden Zero) surely break Save-data when insert/remove the cartridge to dumper while turning on the power.~~
~~So it is necessary to insert/remove the cartridge with the power off.~~
+ **The cause of the save data breaking was that the battery of my cartridge was dead. Therefore, the following description is meaningless. You can treat the SPC7110 cartridge like any other cartridge.**


Read SRAM：
1. Disconnect Dumper
2. Connect Clock Module And Cartridge
3. Connect to PC
4. Push [Connect] via HongKongArduinoClone
5. Dump SRAM

Write SRAM：
1. Press [Write SRAM]
2. Unplug USB cable
