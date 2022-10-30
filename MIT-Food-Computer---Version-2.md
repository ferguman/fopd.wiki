## DCB1 - 12 Volt DC bus Wiring

| Lug | Connection(s) | Voltage | Notes |
| :-- | :-- | :-- | :-- |
| 1 | No Connect | Gnd ||
| 2 | K8@2 | Gnd | Connector | 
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

## DCB2 - 12 Volt DC bus Wiring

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
| 16 | RB-47, RB Control DC+| 12 VDC | Relay 16 Pole |


## Motherboard Connector Leads

| Label | Side | Pins | Pin 1 | Pin 2 | Pin 3 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| K1 | | 2 | RB-1 (Relay 1 NO) | 12V@3-2 | |
| K2 | | 2 | RB-4 (Relay 2 NO) | DCB1-6 (GND) ||
| K3 | | 2 | RB-7 (Relay 3 NO) | DCB1-5 (GND) ||
| K4 | | 2 | RB-10 (Relay 4 NO) | DCB1-4 (GND) ||
| K5 | | 2 | RB-13 (Relay 5 NO) | DCB1-3 (GND) ||
| K6 | | 2 | RB-16 (Relay 6 NO) | DCB2-6 (GND) ||
| K7 | | 2 | RB-19 (Relay 7 NC) | DCB2-7 (GND) ||
| K8@1 | | 3 | RB-24 (Relay 8 NC) | RB-22 (Relay 8 NO) | DCB2-8 (GND)|
| K8@2 | | 3 | RB-24 (Relay 8 NC) | RB-22 (Relay 8 NO) | DCB1-2 (GND)|
| K9 | | 2 | RB-25 (Relay 9 NO) | 12V@4-2 (GND) ||
| K10 | | 2 | RB-28 (Relay 10 NO) | DCB2-4 (GND) ||
| K11 | | 2 | Danglng at Relay block | DCB2-5 (GND) ||
| K12 | | 2 | Dangling @ Relay block | DCB2-7 | | 
| K13 | | 2 | RB-37 (Relay 13 NC) | DCB2-6 (GND)||
| K14 | | 2 | RB-40 (Relay 14 NO) | DCB2-5 (GND) ||
| K15 | | 2 | RB-43 (Relay 15 NO) | DCB2-4 (GND) ||
| K16 | | 2 | RB-46 (Relay 16 NO) | DCB2-3 (GND) ||
| 12V@2 | 2 | DCB2-15 (12VDC) | DCB2-2 (GND) ||
| 12V@4DC | ? | ? | RB-26 (Relay 9 Pole) | K9-2 (GND) | |

## Arduino Connections

| Function | Pin | Active Low | Relay | Notes | 
| :-- | :-- | :-- | :-- | :- |
| ToneActuator chiller_compressor_1 | 9 | false || TODO - what do these settings do->, 140, -1|
| DoserPump pump_1_nutrient_a_1 | 28 | true |||
| DoserPump pump_2_nutrient_b_1 | 29 | true |||
| PulseActuator pump_3_ph_up_1 | 30 | true) |||
| PulseActuator pump_4_ph_down_1 | 31 | true |||
| BinaryActuator pump_5_water_1 | 32 | true| |10000 |
| BinaryActuator chiller_fan_1 | 33 | true | 11 |10000 |
| BinaryActuator chiller_pump_1 | 34 | true | |10000 |
| BinaryActuator heater_core_2_1 | 35 | true | 9 | 10000 |
| BinaryActuator air_flush_1 | 36 | true | 8 |10000 |
| BinaryActuator water_circulation_pump_1 | 37  | true | 7 |10000 |
| BinaryActuator water_aeration_pump_1 | 38 | true || 10000 |
| BinaryActuator chamber_fan_1 | 39 | true | 5 | 10000 |
| BinaryActuator heater_core_1_1 | 43 | true | 1 | 10000 |
| BinaryActuator grow_light | 10 | false | | 10000 |

## Arduino to Relay Board Ribbon Cable

### Arduino Side

```
|-------------------------------------------------|
| 44 | 42 | 40 | 38 | 36 | 34 | 32 | 30 | 28 | 26 |
| 45 | 43 | 41 | 39 | 37 | 35 | 33 | 31 | 29 | 27 |
|-------------------------------------------------|
```

### Relay Board Side

# 2V Multifunction Relay Cycle Timer Module
[Amazon Link](https://manuals.plus/uctronics/u6030-dc-12v-programmable-time-delay-relay-module-manual)
[Manual](https://manuals.plus/uctronics/u6030-dc-12v-programmable-time-delay-relay-module-manual)