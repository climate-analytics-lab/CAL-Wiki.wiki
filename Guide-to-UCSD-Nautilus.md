# How to nautilus


## Quick Starts
Instead of creating pod config and build image manually, let the Toolbox automate the creation of environment and batch running experiments for you.
- Zihao's [Toolbox](https://github.com/Rose-STL-Lab/Zihao-s-Toolbox)

- Peter's `image:gitlab-registry.nrp-nautilus.io/r2zheng/torch-tf` with useful development packages (e.g. PyTorch, Tensorflow, Numpy, etc)

- Following official Nautilus Documentation - [Quick Start](https://ucsd-prp.gitlab.io/userdocs/start/quickstart/)
 


# Setup
Step by step setup to get Nautilus to run **pods** and **jobs** for ML Jobs using Gitlab and Docker for easier control over the environment and faster setups.

## Kubectl installation + setup
1. `kubectl` is the official cmd-line tool to interact with kubernetes clusters  👉 [download](https://kubernetes.io/docs/tasks/tools/).
2. Login to [Nautilus](https://portal.nrp-nautilus.io/) and get approved to a namespace.
3. Get `config` by clicking **get config** on top right corner after logging in.
4. Make the dir `./kube` at your PCs root and put the `config` file inside it.
5. Test connection to Nautilus using `kubectl get pods -n your_namespace`

## Gitlab + Docker setup
1. Create a gitlab account on the Nautilus Gitlab installation $$\rightarrow$$ [🦊 Gitlab-Nrp](https://gitlab.nrp-nautilus.io/).
    - Create a Project on gitlab-nrp
    - Take note of `username` and `password`
2. Create Dockerhub account $$\rightarrow$$ [🐳 Dockerhub](https://hub.docker.com/).
    - Take note of your `username` and `password`
3. Create and push a `dockerfile` into your gitlab project [example dockerfile](https://github.com/climate-analytics-lab/CAL-Wiki/blob/main/Nautilus_example_files/dockerfile)
4. Setup Environment Variables for Gitlab CI/CD
    - Go to <Your-Project> $\rightarrow$ ⚙️ Settings $\rightarrow$ 🖥️ CI/CD $\rightarrow$ 📖 Variables
    - Enter the variables following the table below



Variables/Key | Value | Desc
-- | -- | --
CI_REGISTRY | gitlab-registry.nrp-nautilus.io | Nautilus Gitlab registry
CI_REGISTRY_IMAGE | gitlab-registry.nrp-nautilus.io/gitlab-username/project-repo-name | To be sure goto Project $\rightarrow$ Deploy $\rightarrow$ Container Registry
CI_REGISTRY_PASSWORD | gitlab-password | Password for GitLab
CI_REGISTRY_USER | gitlab-username | Gitlab username
DOCKERHUB_PASSWORD | dockerhub-password | Password for dockerhub
DOCKERHUB_USERNAME | dockerhub-username | dockerhub user

5. Create and add + push a `.gitlab-ci.yml` to project
    - [Example gitlab-ci file](https://github.com/climate-analytics-lab/CAL-Wiki/blob/main/Nautilus_example_files/.gitlab-ci.yml)
    - Commit and push to gitlab

A CI/CD process should've started, and once there pipeline shows passed, container is ready.
[**More on Nautilus Documentation**](https://ucsd-prp.gitlab.io/userdocs/development/gitlab/)

## Basics

### Creating a pod
If you have never used kubernetes and nautilus before, the [ml pod tutorial](https://pacificresearchplatform.org/userdocs/running/jupyter/) is a good way to start. Following through is a good way to learn basic commands and debugging techniques. Otherwise for the basics we have:

1. Create a `Podcomp.yml` E.g - [Example Pod](https://github.com/climate-analytics-lab/CAL-Wiki/blob/main/Nautilus_example_files/Podcomp.yml)
2. Navigate to directory with `Podcomp.yml`
3. Run:
```
kubectl create -f Podcomp.yml
```

> Pods exist for 6 hours only, and will automatically shut down afterwards (you can't retrieve data from terminated pods). They are good for quick tasks and proof-of-concept runs. 

### Useful Commands
- `kubectl get po`  - List running pods
- `kubectl describe po <pod-name>`  - To get more info on pod
- `kubectl delete po <pod-name> --force` - Delete running pod
- `kubectl exec -it <podname> -- /bin/bash` - Go into pod

### Connect to Github
Create a PAT from Github then run:

```bash
kubectl create secret generic <secret-name> --from-literal=user=<Github-Username> --from-literal=token=<PAT_TOKEN>

```
Can run `kubectl get secret` to verify. Allows you to use the `initContainer` below to clone your code into `/src` when initializing the pod/jobs
```
initContainers:
  - name: clone-git-repo
    image: alpine/git
    env: # Environment variables
      - name: GIT_USERNAME # GitHub username
        valueFrom:
          secretKeyRef:
            name: <secret-name>
            key: user
      - name: GIT_PASSWORD # GitHub Access Token
        valueFrom:
          secretKeyRef:
            name: <secret-name>
            key: token
    args:
      - clone
      - --verbose
      - --single-branch
      - --
      - https://$(GIT_USERNAME):$(GIT_PASSWORD)@github.com/jackljk/climatebench-diffusion.git
      - /src/code
    volumeMounts:
        - name: git-repo
        mountPath: /src
```

## Storage

### Persistent Storage Volumes (PVC)
[Posix](https://pacificresearchplatform.org/userdocs/storage/ceph-posix/) is the easiest way to have persistent storage in nautilus. Having a `ReadWriteMany` volume is handy for saving data, code, and logs. 
​
My `pvc.yaml` looks like this:
​
```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: <NAME>
spec:
  storageClassName: rook-cephfs 
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 40Gi
```
> Other types of PVC storage [Linstor (RWO) fastest PVC good if only you are using](https://ucsd-prp.gitlab.io/userdocs/storage/linstor/), [Ceph - FS / RBD](https://ucsd-prp.gitlab.io/userdocs/storage/ceph/)


And then you can open a pod to move stuff in, and attach it to your job/pods. I found copying, moving, or deleting files in the volume to be quite slow, so I'd say do your processing before moving them into the volume. [More Info for moving](https://ucsd-prp.gitlab.io/userdocs/storage/move-data/)


### Data Transfer
We recommend using S3 to transfer data to Nautilus, see
   [Nautilus data transfer using S3](https://github.com/Rose-STL-Lab/Lab-Wiki/wiki/Data-transfer-using-s3-(Nautilus)) 

## Performance Monitoring 

Use the [Dashboard](https://grafana.nrp-nautilus.io/d/dRG9q0Ymz/k8s-compute-resources-namespace-gpus?orgId=1&refresh=30s&var-namespace=spatiotemporal-decision-making) to monitor compute resources and memory use. 

## Nautilus Learning Curve Notes:
* Pods running with Jupiter notebook are destroyed in 6 hrs
* Data and code dependencies can be saved in a docker image
* Batch jobs are recommended for running longer jobs without babysitting
* When specifying a GPU type you need to add the affinity definition under template/spec in the YAML file
* There is only 1 node for requesting a Tesla V100 GPU
* Attach a persistent volume to your pod for saving data and results (i.e. model torch files .pth)
* Support for nautilus is available through [rocketchat](https://element.nrp-nautilus.io/#/room/#general:matrix.nrp-nautilus.io)
* [Dashboard](https://grafana.nrp-nautilus.io/d/dRG9q0Ymz/k8s-compute-resources-namespace-gpus?orgId=1&refresh=30s&var-namespace=spatiotemporal-decision-making) to monitor compute resources and memory use. **important!**
​

​
## Jobs
​
Jobs are useful for heavier tasks. 


[This](https://pacificresearchplatform.org/userdocs/running/jobs/) tutorial guides you through running a batch job with code in a gitlab repo. Unlike github there isn't a size limit, so you could even dump your dataset in the gitlab repo if the dataset is small, to save you some trouble.   
​
I usually use this image:
​

`gitlab-registry.nautilus.optiputer.net/prp/jupyter-stack/tensorflow`
​

and install packages either via `conda` or a `pip install -r requirements.txt`.
​
​
### Debugging tips 
​
If your job/pod fails (or can't be created) it might be stuck in different places. Here are some debugging commands that I find useful. 
​
```
kubectl describe jobs/<JOB NAME>    # job creation errors
kubectl describe pods <POD NAME>    # pod creation errors
kubectl logs --tail=20 <POD NAME>   # last x lines of the pod's stdout, pod-level failures
```
​
​
if the cluster is complaining about access when you download or install things, adding these lines to the `spec` section in your yaml file might help.
​
```
securityContext:
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
```
​
remember to [monitor](https://pacificresearchplatform.org/userdocs/running/monitoring/) your resource usage. If your resource utilization is too low (1) there might be some problem with your code and (2) you won't be able to create new pods/jobs for a little while. 

## K9s
K9s is a more tool to make interacting with kubernetes more visual, just [download](https://k9scli.io/topics/install/) and run `k9s` in the cmd-line


## SHM Pytorch Issue
There is a chance that there can be shared memory limit issues with Pytorch when data sizes are large. To avoid this, point the `/dev/shm` volume to the memory. Below is a part of a dummy `.yaml` file. Add the lines at proper places in your file.

```
spec:
  volumes:
  - name: dshm
    emptyDir:
      medium: Memory
  containers:
  - image:  image-name #specify your image name here
    volumeMounts:
      - mountPath: /dev/shm
        name: dshm
```

This approach, however, will cause the shared memory limit to half of the total RAM allotted.

## Useful Links

* [Quick start](https://ucsd-prp.gitlab.io/userdocs/start/quickstart/)
* [GPU pods](https://ucsd-prp.gitlab.io/userdocs/running/gpu-pods/)
* [Storage](https://ucsd-prp.gitlab.io/userdocs/storage/intro/)
* [ML/Jupyter pod tutorial](https://ucsd-prp.gitlab.io/userdocs/development/jupyterhub/) 
* [Very responsive IT support](https://element.nrp-nautilus.io/#/room/#general:matrix.nrp-nautilus.io)