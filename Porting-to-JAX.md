# Introduction
I have started creating a simple callgraph to facilitate porting Swirl-LM to JAX, specifically identifying entry points which would allow to work oneself up in the code hierarchy. I'm using the `example/wildfire` case as a reference.
Note: Some fundamental functions have already been ported to JAX. These can be found in the `jax` subfolder.

## Callgraph
When running the `fire_main.py` example, one would get the following callgraph:
```mermaid
---
title: Wildfire
---
graph TD
  fire_main["fire_main.py: main()"] --> params["parameters_lib.params_from_config_file_flag()"]
  fire_main --> wildfire_utils["WildfireUtils"]
  fire_main --> simulation["fire.Fire(WildfireUtils)"]
  simulation --> source_update["source_term_update_fn()"]
  simulation --> additional_update["additional_states_update_fn()"]
  simulation --> preprocessing["pre_simulation_update_fn()"]
  simulation --> postprocessing["post_simulation_update_fn()"]
  fire_main --> driver["driver.solver()"]
  driver --> initialization["simulation.initialization"]
  driver --> solver_loop
  solver_loop --> _one_cycle
  solver_loop --> get_model
```

## Code architecture
To visualize how the above fire-example ties into the main code architecture, I've started a simple class diagram. Note: `driver` and `driver` aren't actual classes (hence a different fill color), however I wanted to include them regardless because their functions require some extra work to be ported over to JAX.
```mermaid
classDiagram
	class driver {
		solver_loop()
	}
	style driver fill:#d34f10
	class driver_tpu {
		_distribute_values()
		initialize_tpu()
		_inner_wrapped_value_fn()
		distribute_values()
		_read_input_at_step()
		_inner_read_step_fn()
		distributed_read_state()
	}
	style driver_tpu fill:#d34f10
    class Simulation{
        +kernel_op
        +params
        +velocity
        +scalars
        +pressure
        +step()
    }
	class Scalars{
		+kernel_op
		+params
		+prestep()
		+prediction_step()
		+correction_step()
	}
	class Velocity{
		+kernel_op
		+params
		+thermodynamics
		+prestep()
		+prediction_step()
		+correction_step()
	}
	class Pressure{
		+kernel_op
		+params
		+thermodynamics
		+prestep()
		+step()
	}
        	class convection{
		+convection_term
	}
	style convection fill:#d34f10
	class diffusion{
		+diffusion_momentum
		+diffusion_scalar
	}
	style diffusion fill:#d34f10
	class poisson_solver{
		+poisson_solver_factory
	}
	style poisson_solver fill:#d34f10
	class jacobi_solver{
		+jacobi_solver_factory
	}
	style jacobi_solver fill:#d34f10

	Simulation --> Pressure
	Simulation --> Velocity
	Simulation --> Scalars
	driver -- driver_tpu
	driver -- Simulation

        	Scalars --> diffusion
	Velocity --> diffusion
	Scalars --> convection
	Velocity --> convection

	Pressure --> poisson_solver
	poisson_solver --> jacobi_solver
```