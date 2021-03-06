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






(dc_12v_bus     
___(p1 nc) (p2 k8_1) (p3 k5_2) (p4 k4_2) (p5 k3_2) (p6 k2_2) (p7 dc_12v_2amp_2) (p8 dc_dc_converter neg)   
___(p9 (dc_dc_converter pos) (dc_12v_2amp_1)) (p10 rb_5) (p11 rb_8) (p12 rb_11) (p13 rb_14) (p14 rb_17) (p15 rb_20) (p16 rb_23)

# Relay block
(relay_block (rb_1 relay_1 normally_open) (rb_2 (relay 1) pole) (p3 (relay 1) (normally_closed)