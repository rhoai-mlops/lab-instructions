## AI500 Cluster Setup

<p class="warn">
    ⛷️ <b>NOTE</b> ⛷️ - You need an OpenShift 5 cluster with cluster-admin privilege. The lab installs OpenShift AI 3.6. For an OpenShift 4 cluster, use the <code>prod</code> branch of the deploy-lab repository.
</p>

Just like we practice throughout the course, we keep the cluster configuration as code in a GitHub repository: https://github.com/rhoai-mlops/deploy-lab

This repository has three parts:
- A Helm chart to deploy operators for installing products in OpenShift AI.
- A Helm chart to configure OpenShift AI, S4 object storage, the logging stack, user workload monitoring and so on.
- And lastly a Helm chart for the student environments.

The cluster is expected to log in with `htpasswd`. If your cluster comes with a Keycloak login instead, see `cluster-prep/README.md` in the repository first.

## Installation

The `install.sh` script installs the three charts in order and waits for each part to be ready:

```bash
git clone https://github.com/rhoai-mlops/deploy-lab.git
cd deploy-lab
ATTENDEES=5 ./install.sh # number of users you want to create
```

This can take 30 minutes or more 🙈 The script finds the cluster domain on its own and adds a `Students` login with the student users.

## Verify The Installation
Log in to the cluster via UI and use the `Students` login with your student username and password. You should only see your own projects: `<USER_NAME>-jukebox`, `<USER_NAME>-toolings`, `<USER_NAME>-test` and `<USER_NAME>-prod`. 


## Getting the Necessary Links
The necessary links such as OpenShift console, OpenShift AI Dashboard, Gitea are embedded in the top right of this page under `Quick Links`.

## Red Hat Product Demo System

This is currently only available to Red Hat Associates. You can order up your own AI500 environment in [RHPDS](https://demo.redhat.com/catalog?search=ml500). This will provision for you the latest OpenShift & AI500 workshop environment. You can select cluster size, number of users and region.

![images/tl500-order-rhpds.png](images/ml500-order-rhpds.png)
