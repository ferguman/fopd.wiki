# DCB-1 - 12 Volt DC bus Wiring

| Lug | Connection(s) | Voltage | Notes |
| :-- | :-- | :-- | :-- |
| 1 | No Connect | Gnd ||
| 2 | K8-1 | Gnd | Connector (double check) doesn't match connector pattern| 
| 3 | K5-2 | Gnd | Connector |
| 4 | K4-2 | Gnd | Connector |
| 5 | K3-2 | Gnd | Connector |
| 6 | K2-2 | Gnd | Connector |
| 7 | 12V@2amp-2 | Gnd | 12 V supply negative lead |
| 8 | DC-DC Converter Negative lead |Gnd | |
| 9 | 12V@2-1, DC-DC Convert Positive lead | 12 VDC |12 V supply positive lead |
| 10 | RB-5 | 12 VDC | Relay 2 Pole |
| 11 | RB-8 | 12 VDC | Relay 3 Pole |
| 12 | RB-11 | 12 VDC | Relay 4 Pole |
| 13 | RB-14 | 12 VDC | Relay 5 Pole |
| 14 | RB-17 | 12 VDC | Relay 6 Pole |
| 15 | RB-20 | 12 VDC | Relay 7 Pole |
| 16 | RB-23 | 12 VDC | Relay 8 Pole |

# DCB-2 - 12 Volt DC bus Wiring

| Lug | Connection(s) | Voltage | Notes |
| :-- | :-- | :-- | :-- |
| 1 | RB Control DC- | GND |
| 2 | 12v@1-2 | GND| 12 Volt supply
| 3 | K16-2 | GND |
| 4 | K15-2, K10-2 | GND |
| 5 | K14-2, K11-2 | GND |
| 6 | K13-2, K6-2 | GND |
| 7 | K12-2, K7 (-) | GND |
| 8 | K8@1-3, Arduino DC Neg | GND |
| 9 | Arduino DC Postive | 12 VDC |
| 10 | Goes to relay - need to fix | 12 VDC |
| 11 | RB-32 | 12 VDC | Relay 11 Pole |
| 12 | RB-35 | 12 VDC | Relay 12 Pole |
| 13 | RB-38 | 12 VDC | Relay 13 Pole |
| 14 | RB-41 | 12 VDC | Relay 14 Pole |
| 15 | RB-44, 12V@1-1 | 12 VDC | Relay 15 Pole, 12 Volt supply |
| 16 | RB-47, RB Control DC+| 12 VDC | Relay 16 Pole


# Connections
| Label | Side | Pins | Pin 1 | Pin 2 | Pin 3 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 12V@4DC | ? | ? | RB-26 (Relay 9 Pole) | K9-2 (GND) | |
| K9 | | | RB-25 (Relay 9 NO) | 12V@4DC-2 (GND) ||


# RB - Relay Block
