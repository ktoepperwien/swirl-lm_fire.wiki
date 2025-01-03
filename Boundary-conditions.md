# Inflow boundary conditions

## Blasius boundary layer profile
For the example fire spread simulation, the following command line flags can be added to set a Blasius boundary layer profile as inflow condition. Note that this velocity profile will be initialized in the entire domain at `t = 0 s`.

```--flat_surface_init_bl=True \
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
```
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
```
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
🚧 _Work in progress..._

`start_step_id` should be the same as the loading step ID specified under `GCS_LOAD_DIR`.
```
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
    start_step_id: <STEP_ID_OF_LOADING_STEP>                                                         
    delta_t: 1e-1                                                                  
  }
}
```


# Immersed boundary methods
> [!warning]
> Immersed boundary methods are currently incompatible with Rhie-Chow correction since this correction term assumes *constant* grid spacing.
> However, the immersed boundary violates this assumption (distance between the immersed boundary and a given grid node, e.g., ghost point is smaller than the grid spacing $$\Delta x$$), and results in a non-physical correction term around the immersed boundary.
> As a consequence, pressure and transported scalar properties (i.e., temperature, species) will exhibit oscillations/wiggles around the immersed boundary.

## Direct forcing method


## Ghost point method
🚧 Testing...