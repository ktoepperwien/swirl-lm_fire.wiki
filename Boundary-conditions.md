# Inflow boundary conditions

## Blasius boundary layer profile
For the example fire spread simulation, the following command line flags can be added to set a Blasius boundary layer profile as inflow condition. Note that this velocity profile will be initialized in the entire domain at `t = 0 s`.

```--flat_surface_init_bl=True \
--flat_surface_blasius_bl_distance=10000000000.0 \
--flat_surface_blasius_bl_transition=False --flat_surface_blasius_bl_fraction=0.5
```


# Immersed boundary methods
> [!warning]
> Immersed boundary methods are currently incompatible with Rhie-Chow correction since this correction term assumes *constant* grid spacing.
> However, the immersed boundary violates this assumption (distance between the immersed boundary and a given grid node, e.g., ghost point is smaller than the grid spacing $$\Delta x$$), and results in a non-physical correction term around the immersed boundary.
> As a consequence, pressure and transported scalar properties (i.e., temperature, species) will exhibit oscillations/wiggles around the immersed boundary.

## Direct forcing method


## Ghost point method
🚧 Testing...