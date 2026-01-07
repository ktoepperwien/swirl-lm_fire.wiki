# Spawn a TPU-pod on GCP

### TPU v4 and earlier

To spawn a TPU-pod on GCP, the following script can be used. It spawns a v3-TPU-pod with 8 cores in the zone `us-central1-a`, and attaches a VM to it. The VM will have TensorFlow 2.16.2 preinstalled. 
For TPU v2, v3, and v4, be sure to select the *S*tream *E*xecutor (`-se`) API (i.e., `tpu-vm-tf-2.16.2-pod-se`), ****do not use the**** `-pjrt` API (see [documentation on TPU software versions](https://cloud.google.com/tpu/docs/runtimes#tf-v2-v3)).
```shell
#!/bin/bash                                                                        
                                                                                 
PROJECT=<YOUR_PROJECT_ID>                                                            
TPU=node-1                                                                       
ZONE=us-central1-a                                               
TYPE=v3-8                                                                   
TPU_FLAGS='--xla_jf_conv_full_precision=true'                   
                                                                                   
echo "Spawning ${TPU} (${TYPE}) in zone ${ZONE}"                                   
                                                                                   
gcloud compute tpus tpu-vm create $TPU --project=$PROJECT --zone=$ZONE \           
--accelerator-type=$TYPE --version=tpu-vm-tf-2.16.2-pod-se \                       
--metadata="tensorflow-env-vars=-e LIBTPU_INIT_ARGS='$TPU_FLAGS' -e TPU_VMODULE=execute=2"
```

* An active project ID should be set as the `PROJECT` variable. Use `gcloud projects list` to list all active projects assigned to your account.
* The `TPU` variable can be any unique name.
* The `ZONE` variable should be set to a zone which is assigned to the project. To minimize latency during data transfer, the TPU-pod and storage bucket should be in the same geographic zone.
* The `TYPE` variable defines the type of the TPU-pod and can be e.g., `v2-8`, `v2-32`, `v3-8`, `v3-32`, etc. You may not have access to larger TPU-pods. Check quotas and pricing on Cloud Console. 
* Lastly, spawn a TPU-pod with TensorFlow version 2.16.2 (as defined by the `--version`-flag).

> [!warning]
> As of June 2025, TensorFlow 2.19.0 appears to be incompatible with TPU `v3` and `v4` (see [issue tracker of the official TensorFlow GitHub](https://github.com/tensorflow/tensorflow/issues/93618)). Although `swirllm` does compile with TensorFlow `2.19.0-pod-se`, the TPU initialization will cause an error:
> ```
> tensorflow.python.framework.errors_impl.InternalError: {{function_node __inference__tpu_init_fn_582}} RET_CHECK failure (learning/45eac/google/xla/tpu_node_interfaces.cc:432) *platformtensorflow.python.framework.errors_impl.InternalError: {{function_node __inference__tpu_init_fn_582}} RET_CHECK failure (learning/45eac/google/xla/tpu_node_interfaces.cc:432) *platform
>          [[{{node disconnect_tpu_host/_1}}]]
> ```
> If possible, use TensorFlow version `tpu-vm-tf-2.16.2-pod-se` (with TPU `v4` and earlier).
> In the `pyproject.toml` of `swirllm`, modify the `dependencies` as follows:
> 1. Replace the last entry in the dependency list (`"tensorflow"`) with `"tensorflow==2.16.2"`. 
> 2. Execute the setup (and ignore possible dependency conflicts related to `ml_dtypes`).
> 
> Note: This workaround should become obsolete once [this bug](https://github.com/tensorflow/tensorflow/issues/93618) in TensorFlow 2.19.0 is fixed.

### TPU v5e, v5p, and v6e
For TPU v5e and v6e, only the PJRT API is supported. Refer to the [official documentation](https://docs.cloud.google.com/tpu/docs/runtimes#training-v5p-v5e) for instructions.

# Dependency matrix
For reference, the following package versions are compatible with the pre-selected TensorFlow version (of the TPU pod). Use these packages (i.e., version-pin the dependencies in the `pyproject.toml`) if dependency conflicts occur.

**UPDATE:** As of commit [632ca16](621ca1655d6537c253180b3b91ebde60def87310) (June 24, 2025), the `swirl-dynamics` dependency has been dropped!

| TensorFlow | swirl-dynamics  | einops | fancyflags | jax    | jaxlib | scipy  | ml_dtypes |
| ---------- | --------------- | ------ | ---------- | ------ | ------ | ------ | --------- |
| 2.16.1     | commit: c53c46b | 0.8.1  | 1.2        | 0.4.34 | 0.4.34 | 1.15.3 | 0.3.2     |
| 2.16.2     |                 | 0.8.1  | 1.2        | 0.4.34 | 0.4.34 | 1.15.3 | 0.3.2     |