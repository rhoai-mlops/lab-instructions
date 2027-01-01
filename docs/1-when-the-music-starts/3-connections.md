## Object Storage

Object storage provides a flexible and scalable way to store large amounts of unstructured data efficiently, making it a popular choice for cloud storage, content distribution, and for our use case as well! We will use object storage to store our datasets and model artifacts.

### Walk through the Object Storage

> S4 (Super Simple Storage Service) is a lightweight, S3-compatible object storage with a web UI. It is tailored for cloud-native setups so it is fairly quick to spin up an instance for experimentations. As it speaks the Amazon S3 API, integration with cloud-native applications and automation is pretty straightforward.

1. For simplicity, an S4 instance is already installed in your dev environment for you. You can access S4 via its UI and check that there are already four buckets created for you: in `Storage Browser`, open the `Storage Location` dropdown. Below is the link to your S4 instance. You can use the same credentials; `<USER_NAME>` as username, `<PASSWORD>` as password.


S4 UI: [https://s4-<USER_NAME>-jukebox.<CLUSTER_DOMAIN>](https://s4-<USER_NAME>-jukebox.<CLUSTER_DOMAIN>)


![minio-ui.png](./images/minio-ui.png)

The `models` bucket is where we will store our models, and the `pipeline` bucket is to store Data Science pipeline artifacts. The other two (`data` and `data-cache`) will be useful a bit later, be patient :)

## Connections

1. If you return to the OpenShift AI Dashboard, under `Projects` > `<USER_NAME>-jukebox`, there is a tab called `Connections`. There you’ll notice four `Connections` have already been created for you. These connections are objects that store the S4 endpoint and bucket information. You can view their details by clicking the three dots on the right-hand side and selecting `Edit`.

> Connections also help us to expose bucket information as environment variables to our workbenches, allowing us to use such information without hardcoding them into our code.

![data-connections.png](./images/data-connections.png)

You selected `models` connection while creating the workbench as we will interact with this bucket during our experimentation phase.


 🪄🪄🪄 Now that we have the essential tools to start our journey, let's dive into our dataset! 🪄🪄🪄
