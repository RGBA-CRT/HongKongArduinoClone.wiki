修復 MX29LV0320の例
* RESET#に10Vかける --> SNES CICを外して3ピン(RESET out)に10Vかける
* todo


# 資料
## Boot Sector Protected ( WP#/ACC = Low )
![image](https://github.com/user-attachments/assets/55d11c8c-27f9-4ea7-aedd-d45c6e970fb6)
(top boot sector)

* 01がProtectedを示す
* 19はSecuritySectorがUnprotectedを示す

## Boot Sector Unprotected ( WP#/ACC = High )
![image](https://github.com/user-attachments/assets/cbc11142-7973-4a25-a7af-0d39699a8eb7)
(top boot sector)

## Sector Protected ( by command )
![image](https://github.com/user-attachments/assets/288262aa-5647-4fe1-83d3-c8aa6d72bd63)

