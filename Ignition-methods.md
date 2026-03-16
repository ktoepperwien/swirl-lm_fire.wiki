# Igniting the flow

## Ignition shapes
```shell
  --ignition_option=SPHERE --ignition_radius=2.0 \
  --ignition_center_x=22.0203 --ignition_center_y=25.6557 --ignition_center_z=7.894 \
  --ignition_scale=10.0 \
```

## Ignition with heat source
Ignites the flow with a heat source of magnitude with a specified heat source magnitude in Watt, which is ramped up and down according to the time intervals **in seconds of physical time**:
```shell                                                      
  --ignition_method=heat_source \
  --ignition_with_heat_source.heat_source_magnitude=2500 \
  --ignition_with_heat_source.t_0=750 --ignition_with_heat_source.t_1=775 \
  --ignition_with_heat_source.t_2=2000 --ignition_with_heat_source.t_3=3000 \
```
Ramp parameters:
* `t_0`: start of ramping up the heat source magnitude (in seconds)
* `t_1`: end of ramp, full heat source magnitude
* `t_2`: start of ramping down
* `t_3`: end of ramp, zero heat source magnitude