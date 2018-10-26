## SFメモリカセットについて / About NP FLASH Cart
Ver0.8からSFメモリカセットの吸出しに対応しました。

![NPSS](https://raw.githubusercontent.com/RGBA-CRT/HongKongArduinoClone/master/ss/NP.png "NP")  　　

 * 接続手順
     1. クロックモジュールを装着する。まだカセットは挿入しない。※1
     1. PC側でConnectボタンを押す。
     1. カセットを挿入し、GetCartInfoを押す。
     1. MENU PROGRAMと出れば成功。・・・・や888888等と表示された場合は1.からやり直し。(割と失敗が多い)
     1. Mappingが"SF MEMORY MX15001"となっているときは、SFMボタンが出現するので押す。するとスクショのようなダイアログが出る。
     1. Ditect SFM2ボタンを押す。するとGame Listに入っているゲームが表示される。出なかったら1.からやり直し。
     1. 吸い出す。  
     ※1 カセットを入れたままConnectをすると、高確率で失敗するので注意。

 * ゲームの吸出し
 
     * 吸い出したいゲームを選択し、Dump Gameボタンを押す。
     * Full Dumpを吸い出すと、ゲーム部分が全て連結された状態で吸い出される。
     * ウィンドウ本体の方のDumpROMボタンを使うと正しい容量で吸い出せないので、Dump Gameボタンを使ってください。

 * SRAMの吸出し
      * 吸い出したいゲームを選択し、Switch Gameボタンを押す。
      * ウィンドウの本体のDumpSRAMボタンを押してSRAMを吸い出す。
 
---
 * Detection of NP
     1. Install Clock Module. Don't insert cart yet.
     1. Press [Connect] button.
     1. Insert NP cartridge and Press GetCartInfo.
     1. If "ROM Title" isn't "MENU PROGRAM" it is an error. Retry from (i.).
     1. When Mapping is SF MEMORY MX15001, be displayed SFM button. Press it. Appear the window like screenshot.
     1. Press [Detect SF2]. Then the game in "Game List" is displayed. If error, go to (i.)
     1. Dump

 * Dumping the Game
 
     * Select the game and press [Dump Game].
     * If use the main window's [DumpROM] button, you can not dump with the correct size.

 * Dumping the SRAM
      * Select the game and press [Switch Game].
      * Press main window's [DumpSRAM] button.