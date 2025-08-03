|flash|size|package|HKAC flash type|program type|note|
|-----|----|-------|----|----|----|
| AT29C010A   | 1Mbit  | DIP     | JDEC Standard 8bit (A14)            | byte         | JRA PAT                        |
| W49F002U    | 2Mbit  | PLCC32  | JDEC Standard 8bit (A14)            | byte         | Pulse: 50us ChipErase: 0.2sec  |
| EN29F002T   | 2Mbit  | PLCC32  | JDEC Standard 8bit (A14)            | byte         | Pulse: 200us ChipErase: 35sec  |
| MX29F040    | 4Mbit  | DIP32   | JDEC Standard 8bit (A14)            | byte         |                                |
| SST39SF040  | 4Mbit  | DIP32   | JDEC Standard 8bit (A14)            | byte         | Pulse: 14us, ChipErase: 0.1sec |
| AM29F040    | 4Mbit  | PLCC32  | JDEC Standard 8bit (A14)            | byte         |                                |
| A29040      | 4Mbit  | PLCC32  | JDEC Standard 8bit (A14)            | byte         | Pulse: 300us ChipErase: 11sec  |
| AM29F800BB  | 8Mbit  | SOP44   | JDEC Standard 8/16bit (8bit mode)   | byte         | ChipErase: 6.750 sec                                                                                                        |
| MX29F1610MC | 16Mbit | SOP44 | 128 bytes page write<br> + cmd mask A14 w/o A-1 shift | word         | HiROMの場合、Mapを適切に選ばないとDetectされない<br>要パスコン0.01uF, シールド, 拡張電源<br>WordProgram, 24.6KB/s, ChipErase: 0.109 sec [#10](https://github.com/RGBA-CRT/HongKongArduinoClone/issues/10) |
| MX29F3211MC | 32Mbit | SOP44 | 128 bytes page write<br> + cmd mask A14 w/o A-1 shift | word         | 不安定<br>HiROMの場合、Mapを適切に選ばないとDetectされない<br>Program: 29.4KB/s, Chip Erase done! 0.125 sec |
| MX29LV320   | 32Mbit | TSOP48  | JDEC Standard 8/16bit (8bit mode)   | byte         | 3.3V ChipErase: 24.250 sec         |
| MX29LV640   | 64Mbit | TSOP48  | JDEC Standard 8/16bit (8bit mode)   | byte         | 3.3V ChipErase: 20.328 sec         |
| M29W320     | 32Mbit | TSOP48  |   | byte         | 3.3V [#8](https://github.com/RGBA-CRT/HongKongArduinoClone/issues/8)    
| S29GL064N   | 32Mbit | TSOP48  |  Spansion with word write (8bit mode) | byte         | 3.3V [#8](https://github.com/RGBA-CRT/HongKongArduinoClone/issues/8)    

<img width="867" height="334" alt="image" src="https://github.com/user-attachments/assets/0b9b7c22-6a24-4b9f-b462-1cc5cdecb776" />
<img width="867" height="336" alt="image" src="https://github.com/user-attachments/assets/bc99081e-f18c-4571-9d73-4726616f849b" />
<img width="848" height="279" alt="image" src="https://github.com/user-attachments/assets/31439efd-a45f-422f-b58b-ca81cea9f8ac" />
<img width="851" height="319" alt="image" src="https://github.com/user-attachments/assets/a4d452df-4bb0-4617-bb15-52757f101af5" />
<img width="856" height="286" alt="image" src="https://github.com/user-attachments/assets/35004d0b-2978-4c7b-ae1c-756590ae85b4" />


