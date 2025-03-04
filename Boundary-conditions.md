# Inflow boundary conditions

## Blasius boundary layer profile
For the example fire spread simulation, the following command line flags can be added to set a Blasius boundary layer profile as inflow condition. Note that this velocity profile will be initialized in the entire domain at `t = 0 s`.

```bash
--flat_surface_init_bl=True \
--flat_surface_blasius_bl_distance=10000000000.0 \
--flat_surface_blasius_bl_transition=False --flat_surface_blasius_bl_fraction=0.5
```

## Turbulent inflow profile generation
To use a turbulent inflow profile, we first need to run precursor simulations. Importantly, these precursor simulations must have the same domain dimensions, number of TPU cores and partitioning as the final simulation for which a turbulent inflow profile is desired.

In short, we record multiple snapshots of instantaneous velocity components (and additional scalars if required) across an arbitrary cut-plane in a precursor simulation (see illustration below). 
The velocity data on this cut-plane is subsequently used as temporally varying inflow boundary condition for the final ("production") simulation.
For example, if we need a turbulent inflow profile for a (production) simulation of a turbulent boundary layer which we wish to run for 10 flow-through times, we need to collect turbulent velocity data from a precursor simulation for at least 10 flow-through times.
This procedure will ensure unique inflow profiles for the production run. If we collect data for _e.g.,_ 2 flow-through times only, the inflow profiles for the production run will repeat after every 2 flow-through times. Therefore, it is generally more desirable to run the precursor simulations for at least the duration of the final production run to ensure unique inflow profiles.

![Turbulent inflow profile generation](https://github.com/ktoepperwien/swirl-lm_fire/blob/main/docs/turbulent_inflow.png)

### Step 1: Precursor simulation with perturbed temperature profile
First, we run a precursor simulation with a perturbed temperature profile. Small perturbations in temperature induce buoyant flow perturbations and artificially perturb the flow field. The domain is set to be periodic in streamwise direction, i.e.,
```yaml
grid_params {
   periodic {
      dim_0: true dim_1: true dim_2: false
   }
}
```
Hence, the flow will develop into a turbulent flow after several flow-through times.
To setup random temperature perturbations, please see the section in the [Developer's corner](https://github.com/ktoepperwien/swirl-lm_fire/wiki/Development-of-boundary-conditions#randomly-perturb-a-scalar-field).

### Step 2: Recording velocity profiles on a cutplane
Once the simulation of the previous step is converged, we can record velocity fields on an arbitrary (downstream) cut-plane that is parallel to the domain inlet (i.e., perpendicular to the flow direction).
We add a `simulated_inflow` to `boundary_models`, and specify the inflow dimension (`inflow_dim`), and a `location` in meters at which we wish to record velocity profiles. For example, if we set `inflow_dim: 0` and `location: 900`, we will sample `u, v, w` velocity components at a cut-plane that is perpendicular to the `x`-axis, at a distance of `900 m` from the domain inlet (which is at `x = 0 m` in this example). 
Additionally, we add `helper_var_keys` for each velocity component (or scalar) that we want to record.
```yaml
boundary_models {                                                                  
  simulated_inflow {                                                               
    inflow_dim: 0                                                                                                                                           
    generation {                                                                   
      location: 900                                                                
    }                                                                              
    nt: 5000                                                                       
    start_step_id: 50001                                                           
    delta_t: 1e-1                                                                  
  }
}

helper_var_keys: "INFLOW_U"                                                        
helper_var_keys: "INFLOW_V"                                                        
helper_var_keys: "INFLOW_W" 
```

### Step 3: Production run with turbulent inflow profile
To impose the previously recorded velocity profiles as inflow profiles in a separate simulation (which may also have different terrain, but *must* have the same overall domain dimensions and partitioning), we setup a new run as follows.
1. In `simulated_inflow`, we replace the `generation` block by `enforcement` as shown below. Note that `inflow_data_{dir,prefix,step}` are unused! 
2. `nt` and `delta_t` remain unchanged.
3. `start_step_id` should be the same as the start step ID specified by the `--start_step` flag. For example, if we wish to start the simulation with enforced turbulent inflow profiles at a `--start_step=0`, the simulation step counter will start at 0, regardless of the specified loading step! The `--loading_step` should, however, designate the step from which we wish to use the recorded turbulent inflow profiles.
4. We keep all `helper_var_keys` of the recorded inflow profiles (i.e., `INFLOW_U`, `INFLOW_V`, `INFLOW_W`, and other scalars that may have been recorded).
5. Since it is possible to enforce the recorded turbulent inflow profile on a domain with *different* terrain (i.e., different from the flat surface boundary layer simulation we used to record velocity profiles), we need to specify which fields we wish to load from the `--loading_step`. Thus, we need to specify `states_from_file`, which must contain the recorded inflow profiles (`INFLOW_U`, `INFLOW_V`, `INFLOW_W`, and other scalars, if present). Additionally, if we also wish to use the previously converged 3D velocity profile as initial condition in the full domain (as opposed to using *e.g.,* a constant velocity profile), we need to add these fields as well (see below). Since the terrain may be different, we need to ensure that `pre_post_process_info` is set correctly. Specifically, we need to set `apply_preprocess: true`, and `preprocess_step_id` should be identical to the value set as `--start_step`. This will set the velocity components in the solid domain to zero.
```yaml
pre_post_process_info {                                                                                                                   
  from_config {                                                                    
    apply_preprocess: true                                                         
    preprocess_step_id: 0                                                          
    preprocess_periodic: false 
  }
}
boundary_models { 
  simulated_inflow {                                                               
    inflow_dim: 0                                                                  
    enforcement {                                                                  
      inflow_data_dir: "" # UNUSED                                                 
      inflow_data_prefix: "" # UNUSED                                              
      inflow_data_step: 42 # UNUSED                                                
      face: 0                                                                      
    }                                                                              
    nt: 5000                                                                       
    start_step_id: <STEP_ID_OF_START_STEP_SPECIFIED_BY_FLAG>                                                         
    delta_t: 1e-1                                                                  
  }
}

helper_var_keys: "INFLOW_U"                                                        
helper_var_keys: "INFLOW_V"                                                        
helper_var_keys: "INFLOW_W"

# Load these fields from the --loading_step
states_from_file: "INFLOW_U"                                                   
states_from_file: "INFLOW_V"                                                   
states_from_file: "INFLOW_W"

# Optionally, also load turbulent velocity profiles as initial conditions
states_from_file: "u"
states_from_file: "v"
states_from_file: "w"

# If terrain changes, also adjust pre_post_process_info
pre_post_process_info {                                                                                                                   
  from_config {                                                                    
    apply_preprocess: true
    preprocess_step_id: <VALUE_DEFINED_BY_START_STEP_FLAG> # e.g., 0
    preprocess_periodic: false
    apply_postprocess: false
    postprocess_periodic: false
    postprocess_step_id: 60000                                         
  }                                                                                
}
```


# Immersed boundary methods
> [!warning]
> Immersed boundary methods are currently incompatible with Rhie-Chow correction since this correction term assumes *constant* grid spacing.
> However, the immersed boundary violates this assumption (distance between the immersed boundary and a given grid node, e.g., ghost point is smaller than the grid spacing $$\Delta x$$), and results in a non-physical correction term around the immersed boundary.
> As a consequence, pressure and transported scalar properties (i.e., temperature, species) will exhibit oscillations/wiggles around the immersed boundary.

## Direct forcing method
To use the `direct_forcing` method by [Zhang & Zheng, JCP (2007)](https://linkinghub.elsevier.com/retrieve/pii/S0021999106002877), we need to specify the `ib`-block as follows.
```yaml
ib {
  direct_forcing {
    damping_coeff: 100.0
      variables { name: "rho_u" value: 0.0 bc: DIRICHLET override: false }
      variables { name: "rho_v" value: 0.0 bc: DIRICHLET override: false }
      variables { name: "rho_w" value: 0.0 bc: DIRICHLET override: false }
  }
}
```

## Ghost point method
To use the `ghost_point_method` by [Ghias et al., JCP (2007)](https://linkinghub.elsevier.com/retrieve/pii/S0021999106006048), we need to define the `ib`-block as follows.
```yaml
ib {                                                                             
  ghost_point_method {                                                           
    damping_coeff: 100.0
    #dim: 2 # Only z-dimension fully supported right now
    variables { name: "rho_u" value: 0.0 bc: DIRICHLET override: false }
    variables { name: "rho_v" value: 0.0 bc: DIRICHLET override: false }
    variables { name: "rho_w" value: 0.0 bc: DIRICHLET override: false }
    #variables { name: "rho_T" value: 283.0 bc: NEUMANN override: false }    # not yet fully supported
    #variables { name: "rho_Y_O" value: 0.21 bc: NEUMANN override: false }   # not yet fully supported
    }                                                                              
  }
```
Note that only `dim: 2` is fully supported right now (someone needs to generalize the computation of the surface gradients...)