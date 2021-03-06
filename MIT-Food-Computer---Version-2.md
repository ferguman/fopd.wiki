# 12 Volt DC bus Wiring

| Pin | Connection(s) | Notes |
| :-- | :-- | :-- |
| 1 | No Connect ||
| 2 | K8-1 | Connector 12V ground (double check) doesn't match connector pattern| 
| 3 | K5-2 | ditto |
| 4 | K4-2 | ditto |
| 5 | K3-2 | ditto |
| 6 | K2-2 | ditto |
| 7 | 12V@2amp-2 | 12 V supply negative lead |
| 8 | DC-DC Converter Negative lead ||
| 9 | 12V@2amp-1, DC-DC Convert Positive lead | 12 V supply negative lead |
| 10 | RB-5 | Relay 2 Pole |
| 11 | RB-8 | Relay 3 Pole |
| 12 | RB-11 | Relay 4 Pole |
| 13 | RB-14 | Relay 5 Pole |
| 14 | RB-17 | Relay 6 Pole |
| 15 | RB-12 | Relay 7 Pole |
| 16 | RB-23 | Relay 8 Pole |


# Relay block
(relay_block (rb_1 relay_1 normally_open) (rb_2 (relay 1) pole) (p3 (relay 1) (normally_closed)