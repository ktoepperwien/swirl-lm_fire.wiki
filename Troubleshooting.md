The following errors may be encountered and can be solved as detailed in each section.

## `initialize_tpu_system(resolver)` error / RET_CHECK failure with TensorFlow 2.17.0 - 2.19.0
At initialization of a **TPU v4** (or earlier), the following error may occur:
```bash
# TPU v3 or earlier
tensorflow.python.framework.errors_impl.InternalError: {{function_node __inference__tpu_init_fn_582}} RET_CHECK failure (learning/45eac/google/xla/tpu_node_interfaces.cc:432) *platform
         [[{{node disconnect_tpu_host/_1}}]]
```
Alternatively, the code my freeze/hang at line 114 in `base/driver_tpu.py` at:
```python
tf.config.experimental_connect_to_cluster(resolver)
```
without throwing an error (observed with TPU v4).

This is a [known bug in TensorFlow version `2.19.0`](https://github.com/tensorflow/tensorflow/issues/93618) and [`2.17.0` and `2.18.0`](https://github.com/tensorflow/tensorflow/issues/82208). If you encounter this error, your TensorFlow version is likely not compatible with your TPU.
On **TPU v4 and earlier**, only `tpu-vm-tf-2.16.2-pod-se` is currently working (January 2026). Importantly, the Portable JIT Runtime (PJRT) API is not fully supported, and SWIRL-LM will only run with the Stream Executor (SE) API. Official TensorFlow support may change, so check the [TensorFlow PJRT Support table](https://docs.cloud.google.com/tpu/docs/runtimes#pjrt-support) for updates.

Note for **TPU v5e and v6e**: This hardware only supports the PJRT API (see [support page](https://docs.cloud.google.com/tpu/docs/runtimes#training-v5p-v5e)).

**To fix**, spawn a TPU VM (v4 or earlier) with `tpu-vm-tf-2.16.2-pod-se` (see instructions in [Spawning TPUs on Cloud](Spawning-TPUs-on-Cloud)). Installation of SWIRL-LM may cause dependency conflicts with `ml_dtypes` and TensorFlow `2.16.2`. In that case, add an explicit dependency in the `pyproject.toml` of SWIRL-LM:
```toml
# pip dependencies of the project
dependencies = [
    "absl-py",
    "attrs",
    "einops",
    "fancyflags",
    "h5py",
    "jax",
    "netCDF4",
    "numpy",
    "scipy",
    "six",
    # "tensorflow",     # <<-- Comment out the tensorflow dependency to avoid installing a newer version which isn't supported!
    "ml_dtypes~=0.3.1", # <<-- ADD THIS LINE!
]
```

## SliceBuilder error
Upon initialization of a TPU-pod, the following error may occur at every _other_ run:
```
INFO:tensorflow:Initializing the TPU system: node-2
I1014 21:22:13.698744 139844898379776 tpu_strategy_util.py:101] Initializing the TPU system: node-2
Traceback (most recent call last):
  File "/home/karl/swirllm/swirl_lm/example/fire/./fire_main.py", line 117, in <module>
    app.run(main)
  File "/usr/local/lib/python3.10/dist-packages/absl/app.py", line 308, in run
    _run_main(main, args)
  File "/usr/local/lib/python3.10/dist-packages/absl/app.py", line 254, in _run_main
    sys.exit(main(argv))
  File "/home/karl/swirllm/swirl_lm/example/fire/./fire_main.py", line 113, in main
    driver.solver(simulation.initialization, params)
  File "/home/karl/.local/lib/python3.10/site-packages/swirl_lm/base/driver.py", line 774, in solver
    strategy, logical_coordinates = get_strategy_and_coordinates(params)
  File "/home/karl/.local/lib/python3.10/site-packages/swirl_lm/base/driver.py", line 623, in get_strategy_and_coordinates
    strategy = driver_tpu.initialize_tpu(
  File "/home/karl/.local/lib/python3.10/site-packages/swirl_lm/base/driver_tpu.py", line 115, in initialize_tpu
    topology = tf.tpu.experimental.initialize_tpu_system(resolver)
  File "/usr/local/lib/python3.10/dist-packages/tensorflow/python/distribute/cluster_resolver/tpu/tpu_cluster_resolver.py", line 72, in initialize_tpu_system
    return tpu_strategy_util.initialize_tpu_system_impl(
  File "/usr/local/lib/python3.10/dist-packages/tensorflow/python/tpu/tpu_strategy_util.py", line 140, in initialize_tpu_system_impl
    context.async_wait()
  File "/usr/local/lib/python3.10/dist-packages/tensorflow/python/eager/context.py", line 2870, in async_wait
    context().sync_executors()
  File "/usr/local/lib/python3.10/dist-packages/tensorflow/python/eager/context.py", line 755, in sync_executors
    pywrap_tfe.TFE_ContextSyncExecutors(self._context_handle)
tensorflow.python.framework.errors_impl.InternalError: {{function_node __inference__tpu_init_fn_580}} SliceBuilder detects hardware error and is stopping TPU slice.
     [[{{node configure_tpu_host/_5}}]]
```

This is due to bad termination of one (or more) workers. Currently there is only a workaround for this error: Before running a job (e.g., `python3 <some_main.py> --some_command_line_flags`), execute the following command:

    $ sudo systemctl restart tpu-runtime.service

**Note:** If you use multiple TPU pods, this command needs to be executed on **all** workers:

    $ gcloud compute tpus tpu-vm ssh tpu-name \
        --project=your_project_ID \
        --zone=zone \
        --worker=all \
        --command='sudo systemctl restart tpu-runtime.service'