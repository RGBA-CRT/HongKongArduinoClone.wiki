# SPC7110のセーブデータの取り扱い
SPC7110搭載カートリッジ（天外魔境Zeroなど）は、電源を入れたまま ほんこんに抜き差しすると確実にセーブが消えます。
なので、電源切った状態でカートリッジを抜き差しする必要があります。

読み込み：
1. USBケーブルを抜く
2. クロック回路とカセットを接続
3. USBケーブルを接続
4. HongKongArduinoCloneで接続
5. SRAMダンプ

書き込み：
1. Write SRAM
2. USBケーブルを抜く

このために電源スイッチつけた方が良いかも.  
他のカセットのようにホットプラグできる方法がわかる方は是非教えてください. 

-------------------
# Warning for the SPC7110 Save-data
The SPC7110 cartridge (such as Far East of Eden Zero) surely break Save-data when insert/remove the cartridge to dumper while turning on the power.
So it is necessary to insert/remove the cartridge with the power off.

Read SRAM：
1. Disconnect Dumper
2. Connect Clock Module And Cartridge
3. Connect to PC
4. Push [Connect] via HongKongArduinoClone
5. Dump SRAM

Write SRAM：
1. Press [Write SRAM]
2. Unplug USB cable
