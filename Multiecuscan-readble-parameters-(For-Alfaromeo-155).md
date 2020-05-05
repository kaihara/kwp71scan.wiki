| Parameter | Unit | Read From | Query(sample) | ECU response(sample) |
| ---- | ---- | ---- | ---- | ---- |
| Engine speed | rpm | RAM | 06 6E 01 02 00 3B 03 | 05 6F FE 00 00 03 | 
| Engine temperature | °C | ADC | 04 34 08 03 03 | 05 35 FB 00 FF 03 | 
| Air temperature | °C | ADC | 04 AC 08 02 03 | 05 4D FB 00 FF 03 | 
| Air quantity | kg/h | RAM | 06 EC 01 02 00 B3 03 | 05 ED FE 00 00 03 | 
| Airflow meter signal | V | ADC | 04 32 08 00 03 | 05 33 FB 00 FF 03 | 
| Spark advance | deg. | RAM | 06 E4 01 01 00 50 03 | 04 E5 FE 00 03 | 
| Injection time | ms | RAM | 06 CC 01 02 00 5B 03 | 05 CD FE 00 00 03 | 
| Throttle valve position(absolute) | deg. | RAM | 06 E0 01 01 03 41 03 | 04 E1 FE 3C 03 | 
| Throttle valve position(relative) | deg. | RAM | 06 A2 01 01 03 42 03 | 04 A3 FE 3C 03 | 
| Adaptive idle opening | deg. | RAM | 06 58 01 01 03 46 03 | 04 59 FE 00 03 | 
| Engine load | ms | RAM | 06 38 01 01 00 40 03 | 04 39 FE 00 03 | 
| Battery voltage | V | ADC | 04 46 08 01 03 | 05 47 FB 00 AD 03 | 
| Vehicle speed | km/h | RAM | 06 4A 01 01 00 A4 03 | 04 4B FE 00 03 | 
| Lambda sensor signal | mV | ADC | 04 DA 08 05 03 | 05 DB FB 00 5D 03 | 
| Lambda sensor Integrator |  | RAM | 06 36 01 01 02 11 03 | 04 37 FE FF 03 | 
| Lambda sensor status | Open loop | RAM | 06 D6 01 01 02 23 03 | 04 D7 FE FF 03 | 
| Self-adaptive FRA parameter |  | RAM | 06 70 01 01 02 01 03 | 04 71 FE FF 03 | 
| Self-adaptive TRA parameter |  | RAM | 06 24 01 01 02 07 03 | 04 25 FE 00 03 | 
| Evaporation conister control | % | RAM | 06 B6 01 01 02 6C 03 | 04 B7 FE 00 03 | 
| A/C Compressor |  | RAM | 06 46 01 01 00 20 03 | 04 47 FE 00 03 | 
| Universal code |  | RAM | 06 14 01 01 04 B0 03 | 04 15 FE 19 03 | 
| Engine startup |  | RAM | 06 B4 01 01 04 B0 03 | 04 B5 FE 19 03 | 
