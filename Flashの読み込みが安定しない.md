Programした内容をDumpしてみるとところどころ化けている場合。

* DataBusをFetchするタイミングが早すぎる？ 
  - YES: SuperSlowModeを試してみると安定する（All 0が読み出せる）はず
    - ファームを修正する
  - No: next
* 電源品質が悪い
　- YES: 電源ライン（VCC/GND）の配線本数を増やすと安定する
  - YES: アルミテープでシールドを張ると安定する
  - YES: 小さめの容量のパスコンを増やす
  - NO: お手上げ

今のところ以下のFlashで顕著
- MX29F1610MC