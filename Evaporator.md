# Evaporator
- name: evaporator-v0

Evaporation process modelled in [Control studies on a model evaporation process](https://www.sciencedirect.com/science/article/pii/0959152494800251).

![evaporator](https://github.com/Chachay/ClassicGym/blob/main/assets/evaporator.png)

This figure is cited from the paper mentioned above.

## Observation
Type: Box(2)

Num | Observation | Min | Max
---|---|---|---
0 | Concentration [-] | 0.25 | 1.
1 | Pressure [kPa] | 40  | 80

## Actions
Type: Box(2)

Num | Action | Min | Max
--- | --- | --- | ---
0 |  Pressure [kPa] | 100 | 400 
1 | Flow Rate [kg/min] | 100 | 400 

## Reward
To be described

## Starting State
To be described

## Episode Termination
1. Observation states is out of range
2. Episode length is greater than 3600 (60min in 1Hz)