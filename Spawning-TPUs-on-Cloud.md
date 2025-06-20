# Spawn a TPU-pod on GCP

To spawn a TPU-pod on GCP, the following script can be used. It spawns a v3-TPU-pod with 8 cores in the zone `us-central1-a`, and attaches a VM to it. The VM will have TensorFlow 2.17.0 preinstalled. 
For TPU v2 and v3, be sure to select the *S*tream *E*xecutor (`-se`) API (i.e., `tpu-vm-tf-2.17.0-pod-se`), ****do not use the**** `-pjrt` version (see [documentation on TPU software versions](https://cloud.google.com/tpu/docs/runtimes#tf-v2-v3)).
```shell
#!/bin/bash                                                                        
                                                                                 
PROJECT=<YOUR_PROJECT_ID>                                                            
TPU=node-1                                                                       
ZONE=us-central1-a                                               
TYPE=v3-8                                                                   
TPU_FLAGS='--xla_jf_conv_full_precision=true'                   
                                                                                   
echo "Spawning ${TPU} (${TYPE}) in zone ${ZONE}"                                   
                                                                                   
gcloud compute tpus tpu-vm create $TPU --project=$PROJECT --zone=$ZONE \           
--accelerator-type=$TYPE --version=tpu-vm-tf-2.17.0-pod-se \                       
--metadata="tensorflow-env-vars=-e LIBTPU_INIT_ARGS='$TPU_FLAGS' -e TPU_VMODULE=execute=2"
```

* An active project ID should be set as the `PROJECT` variable. Use `gcloud projects list` to list all active projects assigned to your account.
* The `TPU` variable can be any unique name.
* The `ZONE` variable should be set to a zone which is assigned to the project. To minimize latency during data transfer, the TPU-pod and storage bucket should be in the same geographic zone.
* The `TYPE` variable defines the type of the TPU-pod and can be e.g., `v2-8`, `v2-32`, `v3-8`, `v3-32`, etc. You may not have access to larger TPU-pods. Check quotas and pricing on Cloud Console. If using `v4` or higher, you may need a more recent TensorFlow version, and possibly a different API. Since I don't have access to more recent TPUs than `v3`, I could not check compatibility.
* Lastly, spawn a TPU-pod with TensorFlow version 2.17.0 (as defined by the `--version`-flag).

> [!warning]
> As of June 2025, TensorFlow 2.19.0 appears to be incompatible with TPU `v3` and `v4` (see [issue tracker of the official TensorFlow GitHub](https://github.com/tensorflow/tensorflow/issues/93618)). Although `swirllm` does compile with TensorFlow `2.19.0-pod-se`, the TPU initialization will cause an error:
> ```
> tensorflow.python.framework.errors_impl.InternalError: {{function_node __inference__tpu_init_fn_582}} RET_CHECK failure (learning/45eac/google/xla/tpu_node_interfaces.cc:432) *platformtensorflow.python.framework.errors_impl.InternalError: {{function_node __inference__tpu_init_fn_582}} RET_CHECK failure (learning/45eac/google/xla/tpu_node_interfaces.cc:432) *platform
>          [[{{node disconnect_tpu_host/_1}}]]
> ```
> If possible, use TensorFlow version `tpu-vm-tf-2.17.0-pod-se` (with TPU `v3`).
> In the `pyproject.toml` of `swirllm`, modify the `dependencies` as follows:
> 1. Replace the last entry in the dependency list (`"tensorflow"`) with `"tensorflow==2.17.0"`. 
> 2. Execute the setup (and ignore possible dependency conflicts related to `ml_dtypes`).
> 
> Note: This workaround should become obsolete once [this bug](https://github.com/tensorflow/tensorflow/issues/93618) in TensorFlow 2.19.0 is fixed.

# Dependency matrix
For reference, the following package versions are compatible with the pre-selected TensorFlow version (of the TPU pod). Use these packages (i.e., version-pin the dependencies in the `pyproject.toml`) if dependency conflicts occur.

| TensorFlow | swirl-dynamics  | einops | fancyflags | jax    | jaxlib | scipy  |
| ---------- | --------------- | ------ | ---------- | ------ | ------ | ------ |
| 2.16.1     | commit: c53c46b | 0.8.1  | 1.2        | 0.4.34 | 0.4.34 | 1.15.3 |