To spawn a TPU-pod on GCP, the following script can be used. It spawns a v3-TPU-pod with 8 cores in the zone `us-central1-a`, and attaches a VM to it. The VM will have TensorFlow 2.19.0 preinstalled. 
```shell
#!/bin/bash                                                                        
                                                                                 
PROJECT=<YOUR_PROJECT_ID>                                                            
TPU=node-1                                                                       
ZONE=us-central1-a                                               
TYPE=v3-8                                                                   
TPU_FLAGS='--xla_jf_conv_full_precision=true'                   
                                                                                   
echo "Spawning ${TPU} (${TYPE}) in zone ${ZONE}"                                   
                                                                                   
gcloud compute tpus tpu-vm create $TPU --project=$PROJECT --zone=$ZONE \           
--accelerator-type=$TYPE --version=tpu-vm-tf-2.19.0-pod-se \                       
--metadata="tensorflow-env-vars=-e LIBTPU_INIT_ARGS='$TPU_FLAGS' -e TPU_VMODULE=execute=2"
```

* An active project ID should be set as the `PROJECT` variable. Use `gcloud projects list` to list all active projects assigned to your account.
* The `TPU` variable can be any unique name.
* The `ZONE` variable should be set to a zone which is assigned to the project. To minimize latency during data transfer, the TPU-pod and storage bucket should be in the same geographic zone.
* The `TYPE` variable defines the type of the TPU-pod and can be e.g., `v2-8`, `v2-32`, `v3-8`, `v3-32`, etc. You may not have access to larger TPU-pods. Check quotas and pricing on Cloud Console.
* Lastly, spawn a TPU-pod with TensorFlow version 2.16.1 (as defined by the `--version`-flag).