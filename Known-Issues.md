# Known Issues
+ It displayed [x0] [x1] [x2] [x3] [x4] ... and can not be dumped.
   + The baudrate may be too high. The maximum communicable rate is different for each serial converter.
   + Please connect to root hub.
   + Please lower the baudrate.
   + Tested Configuration：
      + CH340      : 1000000 bps ・・・　It often used for Chinese board.
      + ATMega16u2 :  500000 bps ・・・　Official board.
      + FT232RL : unknown

## 既知の問題
+ [x0][x1][x2][x3][x4]…と表示され、吸出しできない
   + 通信速度が高すぎる可能性があります。Arduinoに乗っているシリアルコンバータによって通信可能な最高速度が変わります。
   + ハブを使わず本体のUSBポートに接続したり、ボーレートの設定を下げるなどしてください。
   + 参考：
      + CH340      : 1000000 bps ・・・　互換品によく使用されているもの
      + ATMega16u2 :  500000 bps ・・・　純正品に近いもの
      + FT232RL : 不明

