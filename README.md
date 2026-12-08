# AtmosCore

AtmosCore is a smart ESP32-powered weather monitor! It consists of two modules that communicate wirelessly, one that collects weather data using sensors (which will typically be placed outside where weather data is sourced), and another that is connected to a screen and displays the data. It runs on battery that is charged by a solar panel.

# Key Features:
|Features|Model|
|-|-|
|Processor|ESPRESSIF ESP32-WROOM-32D-N8|
|Power Supply|Li-po Battery (may change in future), chargeable by Solar Panel and by USB-C|
|Communication/Data Transfer|ESP-now|
|LDO|TPS63020DSJR buck boost|
|Battery Charger|TP4056|
|Temperature + Humidity + Pressure sensor|BME280|
|Light Sensor|BH1750FVI-TR|
|Temperature Sensors|KNTC0603/10KF3950|
|Radar Sensor|LD2140C

# Pictures of Outdoor Module!!
<img width="2362" height="1672" alt="SCH_AtmosCore-Outdoor-Schematic_1-P1_2026-10-05" src="https://github.com/user-attachments/assets/89930ba5-e499-4782-b8ca-a346117adc3b" />
<img width="2160" height="1331" alt="PCB_AtmosCore-Outdoor-PCB_2026-10-05" src="https://github.com/user-attachments/assets/3e7d0401-8a12-455a-b47f-b41a5109b7fb" />
<img width="2160" height="1618" alt="3D_AtmosCore-Outdoor-PCB_2026-10-05" src="https://github.com/user-attachments/assets/14903b1d-7e95-4ca8-bfb5-9dc2999f15d7" />
<img width="1243" height="744" alt="image" src="https://github.com/user-attachments/assets/70813fc4-25f9-4c5b-9a29-ce944a5b098a" />

# Pictures of Indoor Module!!
<img width="2362" height="1672" alt="SCH_indoor-module_1-AtmosCore-Indoor-Schematic_2026-10-05" src="https://github.com/user-attachments/assets/b5fbae4d-ffa2-4447-8b2a-357dd840c696" />
<img width="2160" height="1904" alt="PCB_AtmosCore-Indoor-PCB_2026-10-05" src="https://github.com/user-attachments/assets/a665c19a-a97e-4849-909e-d05490623385" />
<img width="2160" height="1646" alt="3D_AtmosCore-Indoor-PCB_2026-10-05" src="https://github.com/user-attachments/assets/c8fb4547-3d68-454d-ba96-20ed0a6332b1" />
<img width="1246" height="840" alt="image" src="https://github.com/user-attachments/assets/f52a9381-8416-429b-84fb-7d9b82c2fd2a" />

## How to flash!

- plug your board using a usb-c cable
- hold the boot button down, press and release the reset button (whilc holding boot), then release boot!
- in arduino -> tools -> board -> esp32 -> esp32s3 dev module
- from usb-mode, select Hardware CDC and JTAG
- then enable usb cdc on boot
- click upload code (Arduino)
  
Do this for both the outdoor and indoor modules

# BOM
These are all the parts needed to assemble both modules!!
| No. | Quantity | Comment | Designator | Footprint | Value | Manufacturer Part | Manufacturer | Supplier Part | Supplier | LCSC Price | JLCPCB Price/Other Source Price | Link |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 100nF | C1,C2,C3,C12,C13 | C0603 | 100nF | CC0603JRX7R9BB104 | YAGEO(国巨) | C91183 | LCSC |  | 0.0032 | https://www.lcsc.com/product-detail/C91183.html |
| 2 | 2 | 10uF | C4,C8 | C0805 | 10uF | CL21A106KAYNNNE | SAMSUNG(三星) | C15850 | LCSC |  | 0.0098 | https://www.lcsc.com/product-detail/C15850.html |
| 3 | 2 | 1uF | C5,C11 | C0603 | 1uF | CL10A105KB8NNNC | SAMSUNG(三星) | C15849 | LCSC |  | 0.0022 | https://www.lcsc.com/product-detail/C15849.html |
| 4 | 3 | 100nF | C6,C7,C9 | C0402 | 100nF | CC0402KRX7R7BB104 | YAGEO(国巨) | C60474 | LCSC |  | 0.0008 | https://www.lcsc.com/product-detail/C60474.html |
| 5 | 1 | 1uF | C10 | C0402 | 1uF | TCC0402X5R105M6R3AT | CCTC(三环) | C2887021 | LCSC |  | 0.0007 | https://www.lcsc.com/product-detail/C2887021.html |
| 6 | 1 | 22uF | C15 | C0603 | 22uF | CL10A226MP8NUNE | SAMSUNG(三星) | C86295 | LCSC |  | 0.0065 | https://www.lcsc.com/product-detail/C86295.html |
| 7 | 2 | SS14 | D1,D3 | SMA_L4.3-W2.6-LS5.0-RD |  | SS14 | YONGYUTAI(永裕泰) | C47147601 | LCSC |  | 0.0019 | https://www.lcsc.com/product-detail/C47147601.html |
| 8 | 2 | Test-Point | GND,VBAT | Test-Point-0.5mm |  |  |  |  |  | 0.9351 |  |  |
| 9 | 1 | 2.54-1*14P母 | H1 | HDR-TH_14P-P2.54-V-F-1 |  | 2.54-1*14P母 | BOOMELE(博穆精密) | C52711 | LCSC |  | 0.0216 | https://www.lcsc.com/product-detail/C52711.html |
| 10 | 1 | YLED0603R | LED1 | LED0603-FD |  | YLED0603R | YONGYUTAI(永裕泰) | C19171390 | LCSC |  | 0.001 | https://www.lcsc.com/product-detail/C19171390.html |
| 11 | 2 | BSS138 | Q1,Q2 | SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR-1 |  | BSS138 | KUU | C3015220 | LCSC |  | 0.003 | https://www.lcsc.com/product-detail/C3015220.html |
| 12 | 3 | 1kΩ | R1,R2,R7 | R0402 | 1kΩ | FRC0402J102 TS | FOJAN(富捷) | C2906899 | LCSC |  | 0.0003 | https://www.lcsc.com/product-detail/C2906899.html |
| 13 | 2 | 10kΩ | R3,R4 | R0402 | 10kΩ | FRC0402F1002TS | FOJAN(富捷) | C2906861 | LCSC |  | 0.0004 | https://www.lcsc.com/product-detail/C2906861.html |
| 14 | 2 | 10kΩ | R5,R13 | R0603 | 10kΩ | RC0603FR-0710KL | YAGEO(国巨) | C98220 | LCSC |  | 0.0006 | https://www.lcsc.com/product-detail/C98220.html |
| 15 | 1 | 1.2kΩ | R6 | R0603 | 1.2kΩ | 0603WAF1201T5E | UNI-ROYAL(厚声) | C22765 | LCSC |  | 0.0006 | https://www.lcsc.com/product-detail/C22765.html |
| 16 | 2 | 5.1kΩ | R8,R9 | R0603 | 5.1kΩ | 0603WAF5101T5E | UNI-ROYAL(厚声) | C23186 | LCSC |  | 0.0003 | https://www.lcsc.com/product-detail/C23186.html |
| 17 | 2 | 4.7kΩ | R10,R11 | R0603 | 4.7kΩ | 0603WAF4701T5E | UNI-ROYAL(厚声) | C23162 | LCSC |  | 0.0005 | https://www.lcsc.com/product-detail/C23162.html |
| 18 | 2 | 470kΩ | R12,R14 | R0603 | 470kΩ | 0603WAF4703T5E | UNI-ROYAL(厚声) | C23178 | LCSC |  | 0.0005 | https://www.lcsc.com/product-detail/C23178.html |
| 19 | 1 | HLK-LD2410C-P | SM1 | SENSOR-TH_HLK-LD2410C-P |  | HLK-LD2410C-P | HI-LINK(海凌科) | C19723500 | LCSC |  | 0.8185 | https://www.lcsc.com/product-detail/C19723500.html |
| 20 | 2 | HX 3x4x2-2P-1.6N TACTILE SWITCH | SW1,SW2 | KEY-SMD_L4.0-W3.0-LS4.9-1 |  | HX 3x4x2-2P-1.6N TACTILE SWITCH | hanxia(韩下) | C49234124 | LCSC |  | 0.0038 | https://www.lcsc.com/product-detail/C49234124.html |
| 21 | 1 | 2.4GHz | U1 | WIFI-SMD_ESP32-WROOM-32E | 2.4GHz | ESP32-WROOM-32E-N8 | ESPRESSIF(乐鑫) | C701342 | LCSC |  | 0.6826 | https://www.lcsc.com/product-detail/C701342.html |
| 22 | 1 | MCP1700-3302E/TO | U2 | TO-92-3_L5.1-W4.1-P1.27-L |  | MCP1700-3302E/TO | MICROCHIP(美国微芯) | C511277 | LCSC |  | 0.1621 | https://www.lcsc.com/product-detail/C511277.html |
| 23 | 1 | YLED0603G | U3 | LED0603-FD |  | YLED0603G | YONGYUTAI(永裕泰) | C19273151 | LCSC |  | 0.001 | https://www.lcsc.com/product-detail/C19273151.html |
| 24 | 1 | BME280 | U4 | LGA-8_BME280_BL |  | BME280 | Bosch(博世) | C92489 | LCSC |  | 1.1485 | https://www.lcsc.com/product-detail/C92489.html |
| 25 | 1 | CH340C | U5 | SOP-16_L10.0-W3.9-P1.27-LS6.0-BL |  | CH340C | WCH(南京沁恒) | C84681 | LCSC |  | 0.091 | https://www.lcsc.com/product-detail/C84681.html |
| 26 | 1 | K6-6277D-02A | U6 | SW-TH_TM-007-D1-A-03 |  | K6-6277D-02A | 韩国韩荣 | C5337090 | LCSC |  | 0.2208 | https://www.lcsc.com/product-detail/C5337090.html |
| 27 | 1 | TP4056 | U7 | ESOP-8_L4.9-W3.9-P1.27-LS6.0-BL-EP |  | TP4056 | TECH PUBLIC(台舟) | C5311018 | LCSC |  | 0.0144 | https://www.lcsc.com/product-detail/C5311018.html |
| 28 | 1 | MC-403L68-Z20 | USB1 | USB-C-SMD_MC-403L68-Z20 |  | MC-403L68-Z20 | HANBO(汉博) | C47326497 | LCSC |  | 0.0105 | https://www.lcsc.com/product-detail/C47326497.html |
| 29 | 2 | Test-Point | BAT+,GND | Test-Point-0.5mm |  |  |  |  |  | 0.6791 |  |  |
| 30 | 3 | 10uF | C1,C8,C19 | C0603 | 10uF | CL10A106MA8NRNC | SAMSUNG(三星) | C96446 | LCSC |  | 0.0114 | https://www.lcsc.com/product-detail/C96446.html |
| 31 | 5 | 100nF | C2,C3,C12,C13,C14 | C0603 | 100nF | 0603B104M500NT | FH(风华) | C286510 | LCSC |  | 0.0008 | https://www.lcsc.com/product-detail/C286510.html |
| 32 | 1 | 10uF | C4 | C0805 | 10uF | CL21A106KAYNNNE | SAMSUNG(三星) | C15850 | LCSC |  | 0.0098 | https://www.lcsc.com/product-detail/C15850.html |
| 33 | 2 | 1uF | C5,C10 | C0402 | 1uF | TCC0402X5R105M6R3AT | CCTC(三环) | C2887021 | LCSC |  | 0.0007 | https://www.lcsc.com/product-detail/C2887021.html |
| 34 | 3 | 100nF | C6,C7,C9 | C0402 | 100nF | CC0402KRX7R7BB104 | YAGEO(国巨) | C60474 | LCSC |  | 0.0008 | https://www.lcsc.com/product-detail/C60474.html |
| 35 | 4 | 22uF | C11,C16,C17,C18 | C0603 | 22uF | CL10A226MP8NUNE | SAMSUNG(三星) | C86295 | LCSC |  | 0.0065 | https://www.lcsc.com/product-detail/C86295.html |
| 36 | 1 | 22uF | C15 | C0805 | 22uF | CL21A226MAQNNNE | SAMSUNG(三星) | C45783 | LCSC |  | 0.0332 | https://www.lcsc.com/product-detail/C45783.html |
| 37 | 2 | SS14 | D1,D2 | SMA_L4.3-W2.6-LS5.0-RD |  | SS14 | YONGYUTAI(永裕泰) | C47147601 | LCSC |  | 0.0019 | https://www.lcsc.com/product-detail/C47147601.html |
| 38 | 2 | ESD5Z5V0 | D3,D4 | SOD-523_L1.2-W0.8-LS1.6-RD |  | ESD5Z5V0 | JSMSEMI(杰盛微) | C917016 | LCSC |  | 0.0041 | https://www.lcsc.com/product-detail/C917016.html |
| 39 | 1 | DC-005-20 | DC1 | DC-IN-TH_DC-005-20 |  | DC-005-20 | JXTCONN(聚兴泰) | C52125075 | LCSC |  | 0.0265 | https://www.lcsc.com/product-detail/C52125075.html |
| 40 | 1 | HX PH254-01-04-Z-L11.5 straight pin header | H1 | HDR-TH_4P-HX-PH254-01-04-Z-L11.5 |  | HX PH254-01-04-Z-L11.5 straight pin header | hanxia(韩下) | C52016392 | LCSC |  | 0.005 | https://www.lcsc.com/product-detail/C52016392.html |
| 41 | 1 | 1uH | L1 | L0603 | 1uH | FHW0603UF1R0JST | FH(风华) | C127458 | LCSC |  | 0.0069 | https://www.lcsc.com/product-detail/C127458.html |
| 42 | 2 | BSS138 | Q1,Q2 | SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR-1 |  | BSS138 | KUU | C3015220 | LCSC |  | 0.003 | https://www.lcsc.com/product-detail/C3015220.html |
| 43 | 2 | 1MΩ | R1,R2 | R0603 | 1MΩ | 0603WAF1004T5E | UNI-ROYAL(厚声) | C22935 | LCSC |  | 0.0003 | https://www.lcsc.com/product-detail/C22935.html |
| 44 | 1 | 180kΩ | R3 | R0603 | 180kΩ | 0603WAF1803T5E | UNI-ROYAL(厚声) | C22827 | LCSC |  | 0.0003 | https://www.lcsc.com/product-detail/C22827.html |
| 45 | 3 | 10kΩ | R4,R5,R13 | R0603 | 10kΩ | RC0603FR-0710KL | YAGEO(国巨) | C98220 | LCSC |  | 0.0006 | https://www.lcsc.com/product-detail/C98220.html |
| 46 | 1 | 1.2kΩ | R6 | R0603 | 1.2kΩ | 0603WAF1201T5E | UNI-ROYAL(厚声) | C22765 | LCSC |  | 0.0006 | https://www.lcsc.com/product-detail/C22765.html |
| 47 | 1 | 1kΩ | R7 | R0805 | 1kΩ | 0805W8F1001T5E | UNI-ROYAL(厚声) | C17513 | LCSC |  | 0.0007 | https://www.lcsc.com/product-detail/C17513.html |
| 48 | 2 | 5.1kΩ | R8,R9 | R0603 | 5.1kΩ | 0603WAF5101T5E | UNI-ROYAL(厚声) | C23186 | LCSC |  | 0.0003 | https://www.lcsc.com/product-detail/C23186.html |
| 49 | 2 | 4.7kΩ | R10,R11 | R0603 | 4.7kΩ | 0603WAF4701T5E | UNI-ROYAL(厚声) | C23162 | LCSC |  | 0.0005 | https://www.lcsc.com/product-detail/C23162.html |
| 50 | 2 | 10kΩ | R12,R14 | R0402 | 10kΩ | FRC0402F1002TS | FOJAN(富捷) | C2906861 | LCSC |  | 0.0004 | https://www.lcsc.com/product-detail/C2906861.html |
| 51 | 2 | 470kΩ | R15,R16 | R0603 | 470kΩ | 0603WAF4703T5E | UNI-ROYAL(厚声) | C23178 | LCSC |  | 0.0005 | https://www.lcsc.com/product-detail/C23178.html |
| 52 | 2 | HX 3x4x2-2P-1.6N TACTILE SWITCH | SW1,SW2 | KEY-SMD_L4.0-W3.0-LS4.9-1 |  | HX 3x4x2-2P-1.6N TACTILE SWITCH | hanxia(韩下) | C49234124 | LCSC |  | 0.0038 | https://www.lcsc.com/product-detail/C49234124.html |
| 53 | 1 | 2.4GHz | U1 | WIFI-SMD_ESP32-WROOM-32E | 2.4GHz | ESP32-WROOM-32E-N8 | ESPRESSIF(乐鑫) | C701342 | LCSC |  | 0.6826 | https://www.lcsc.com/product-detail/C701342.html |
| 54 | 1 | BME280 | U2 | LGA-8_BME280_BL |  | BME280 | Bosch(博世) | C92489 | LCSC |  | 1.1485 | https://www.lcsc.com/product-detail/C92489.html |
| 55 | 1 | BH1750FVI-TR | U3 | WSOF-6_L2.6-W1.6-P0.50-TL-EP |  | BH1750FVI-TR | ROHM(罗姆) | C78960 | LCSC |  | 0.1414 | https://www.lcsc.com/product-detail/C78960.html |
| 56 | 1 | CH340C | U5 | SOP-16_L10.0-W3.9-P1.27-LS6.0-BL |  | CH340C | WCH(南京沁恒) | C84681 | LCSC |  | 0.091 | https://www.lcsc.com/product-detail/C84681.html |
| 57 | 1 | TPS63020DSJR | U6 | VSON-14_L4.0-W3.0-P0.50-BL-EP_TI_DSJ |  | TPS63020DSJR | TI(德州仪器) | C15483 | LCSC |  | 0.1367 | https://www.lcsc.com/product-detail/C15483.html |
| 58 | 1 | TP4056 | U7 | ESOP-8_L4.9-W3.9-P1.27-LS6.0-BL-EP |  | TP4056 | TECH PUBLIC(台舟) | C5311018 | LCSC |  | 0.0144 | https://www.lcsc.com/product-detail/C5311018.html |
| 59 | 1 | MC-403L68-Z20 | USB1 | USB-C-SMD_MC-403L68-Z20 |  | MC-403L68-Z20 | HANBO(汉博) | C47326497 | LCSC |  | 0.0105 | https://www.lcsc.com/product-detail/C47326497.html |
| 60 | 10 (2 PCBs MOQ 5) | PCBs | - | - | - | - | JLCPCB | - | JLCPCB | - | $5.68 | https://jlcpcb.com/ |
| 61 | 2 | 3D Prints | - | - | - | - | Printing Legion | - | Printing Legion | - | $20 |  |
| 62 | 2 | 2000mAh 3.7v LiPo Batteries | - | - | - | - | - | - | AliExpress | - | $9.97 | https://www.aliexpress.us/item/3256812494637031.html |
| 63 | 1 | Wire to Barrel Plug 5.5mm OD x 2mm ID | - | - | - | - | - | - | AliExpress | - | $2.07 | https://www.aliexpress.us/item/3256806869607321.html |
| 64 | 1 | 6V 2W Solar Panel | - | - | - | - | - | - | AliExpress | - | $5.78 | https://www.aliexpress.us/item/3256812551427539.html |
| 65 | 1 | 2.8 Inch TFT Display ILI9341 | - | - | - | - | - | - | AliExpress | - | $6.33 | https://www.aliexpress.us/item/3256806129218488.html |
| 66 |  | Total Cost | - | - | - | - | - | - | - | - | $58.21 | - |


## Note: This project was made with AI for researching stuff!
