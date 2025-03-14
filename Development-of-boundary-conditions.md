# Inflow conditions

## Randomly perturb a scalar field

To impose a randomly perturbed scalar as a boundary condition at the inlet, we need to define the `bc_`-key for that scalar.
For example, to perturb the inlet temperature, we first generate a full 3D field with a perturbed temperature, and use it to update the `bc_`-key during initialization. Note that this approach will only affect the _boundary_ condition; 
the initial scalar field won't be perturbed! 
Rather, the perturbations will be convected with the flow starting from the inlet.
In the example below, we perturb the inlet temperature during initialization.
```python
    if self.fire_utils.t_var in self.config.transport_scalars_names:                 
      # Generate a full 3D field with a randomly perturbed temperature field.        
      # The yz-plane at x = 0 m is then used as an inflow condition for              
      # temperature. This boundary condition is read from file after restarts!       
      halo_width = self.config.halo_width                                            
      perturbed_init_fn_t = (  # pylint: disable=g-complex-comprehension
          geophysical_flow_utils.perturbed_constant_init_fn(
              seed=my_seed,
              mean=self.fire_utils.t_init,
              g_dim=2,
              local_grid_no_halos=(
                  self.config.nx - 2 * halo_width,
                  self.config.ny - 2 * halo_width,
                  self.config.nz - 2 * halo_width,
              ),
              rms=my_rms,
              mean_init_fn=self.fire_utils.init_fn_t,
              cloud_base=self.config.lz)
      )
                                                                              
      # Perturbed temperature
      perturbed_t_var = self.fire_utils.states_init(coordinates,                     
                                                    perturbed_init_fn_t)             
                                                                                     
      logging.info(f'PeRtUrBiNg inflow condition for {self.fire_utils.t_var}!!')     
      output.update({                                                                
          'bc_{}_0_0'.format(self.fire_utils.t_var):                                 
             perturbed_t_var,                                                        
      }
```
Set `my_seed` to an arbitrary number, and define a desired RMS value `my_rms`.
In the above example, we assume the average temperature to be given by `mean=self.fire_utils.t_init`.
If the perturbation should _not_ extend across the entire vertical dimension of the computational domain, set `cloud_base` to any lower value than `self.config.lz`.
Finally, add `additional_state_keys: "bc_theta_0_0"` to the simulation config file (i.e., the `.pbtxt' file).
Replace `theta` by `T`, if you don't use the potential temperature.