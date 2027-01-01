## Data Science Project

1. Login to [OpenShift AI](https://rh-ai.<CLUSTER_DOMAIN>) with the `Students` login option. The link and the credentials will be provided by your instructor. Under `Projects`, you'll see there are already two projects created for you. 

![datascienceproject.png](./images/datascienceproject.png)

2. Click on the `<USER_NAME>-jukebox` project. This project will be the place where we start experimenting, training and deploying our model.

![datascienceproject-2.png](./images/datascienceproject-2.png)

3. Let's create a notebook. Open the `Workbenches` tab and click `Create workbench`. OpenShift AI Dashboard is pretty intuitive, isn't it? :)

   Select a name you want, could be something like `<USER_NAME>-hitmusic-wb` 🎺

    **Notebook Image:** 

    - Image selection: `Jupyter | Data Science | CPU | Python 3.12`
    - Version selection: `3.6`
  
    **Deployment size**
    - Hardware profile: `default-profile`
    - Expand `Customize resource requests and limits` to increase `Memory`:
      - **Memory requests:** `6 GiB`
      - **Memory limits:** `8 GiB`

    **Environment variables**
    - Click `Add variable` > select `ConfigMap` > `Create` and add below values:
      - **Key:** `PIP_INDEX_URL`
      - **Value:** `https://pypi.org/simple`

    **Cluster storage**
    - Leave it as max 20 GiB.

    **Connections**
    - Select `Attach existing connections`
  
      From the `Connections` dropdown, select `models` and click `Attach`
       
..and finally, hit `Create workbench`.

4. When the status of the new workbench indicates `Running`, click on the name of the workbench to access.

    ![create-a-workbench.png](./images/create-a-workbench.png)

<!-- 
    It will open up the Jupyter Notebook UI. You need to use your credentials again to log in. If you see the below screen, click `Allow selected permissions`. That will redirect you to your Jupyter Notebook.

    ![create-a-workbench-4.png](./images/create-a-workbench-4.png)
-->

1. There are a couple of Git repositories already set up under your username in Gitea server. You can verify them by logging in Gitea [here](https://<GIT_SERVER>). Use the same username and password.

    ```bash
    https://<GIT_SERVER>
    ```
2. Use the same credentials to login and verify that you have 4 repositories waiting to be user for the upcoming exercises. Spoiler alert: be on the watch out for GitOps 🦄🔥

  ![gitrepositories.png](./images/gitrepositories.png)

7. Now, we'll begin by cloning the `Jukebox` repository, which contains the model source code. Go back to your Jupyter Notebook, click the Git icon, and copy the GitHub link to **clone** the repository.

    ```bash
    https://<USER_NAME>:<PASSWORD>@<GIT_SERVER>/<USER_NAME>/jukebox.git
    ```

    ![notebook-clone-repo.png](./images/notebook-clone-repo.png)

    After cloning the repository, you should see the `jukebox` folder in the left-hand panel.

    ![jupyter-notebook-ui.png](./images/jupyter-notebook-ui.png)

8. Before we get hands-on and start experimenting, let's learn about the storage environment available for us in the next chapter. 🫡
