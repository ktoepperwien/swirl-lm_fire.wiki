# Inflow boundary conditions

## Blasius boundary layer profile
For the example fire spread simulation, the following command line flags can be added to set a Blasius boundary layer profile as inflow condition. Note that this velocity profile will be initialized in the entire domain at `t = 0 s`.

```--flat_surface_init_bl=True \
--flat_surface_blasius_bl_distance=10000000000.0 \
--flat_surface_blasius_bl_transition=False --flat_surface_blasius_bl_fraction=0.5
```


# Immersed boundary methods

## Direct forcing method
> [!warning]
> Incompatible with Rhie-Chow correction!

## Ghost point method
🚧 Testing...