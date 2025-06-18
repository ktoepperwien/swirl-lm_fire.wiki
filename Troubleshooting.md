The following errors may be encountered and can be solved as detailed in each section.

## `initialize_tpu_system(resolver)` error / RET_CHECK failure with TensorFlow 2.19.0
At initialization of a TPU, the following error may occur:
```
tensorflow.python.framework.errors_impl.InternalError: {{function_node __inference__tpu_init_fn_582}} RET_CHECK failure (learning/45eac/google/xla/tpu_node_interfaces.cc:432) *platform
         [[{{node disconnect_tpu_host/_1}}]]
```
This is a [known bug in TensorFlow version `2.19.0`](https://github.com/tensorflow/tensorflow/issues/93618). If you encounter this error, try spawning a TPU-pod with `tpu-vm-tf-2.17.0-pod-se`. See instructions in [Spawning TPUs on Cloud](Spawning-TPUs-on-Cloud).
In short:
> In the `pyproject.toml` of `swirllm`, modify the `dependencies` as follows:
> 1. Replace the last entry in the dependency list (`"tensorflow"`) with `"tensorflow==2.17.0"`. 
> 2. Execute the `setup.sh` (and ignore possible dependency conflicts related to `ml_dtypes`) as instructed in the [official swirllm repo](https://github.com/google-research/swirl-lm).
> 
> Note: This workaround should become obsolete once [this bug](https://github.com/tensorflow/tensorflow/issues/93618) in TensorFlow 2.19.0 is fixed.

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