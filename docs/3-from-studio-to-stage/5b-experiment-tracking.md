## Track the Continuous Training

Our Continuous Training pipeline will retrain the model every time something changes: new code, an alert, new data... That's a lot of models! 🎶 Just like in the inner loop, MLflow keeps track of every training run, so we can see how our model evolves over time.

The Tekton pipeline starts the Kubeflow pipeline in the `jukebox-training` MLflow experiment, this time in your `<USER_NAME>-toolings` project. There's nothing to set up, the runs are already there.

1. Go to `Develop & train` > `Experiments` and select `<USER_NAME>-toolings` as the project. Open `jukebox-training`.

    You'll find one run for each Continuous Training run, named like the Kubeflow pipeline run (`kfp-training-pipeline <date>`). The `Metrics` and `Parameters` columns show `test_accuracy` and `epochs` for each of them.

    ![mlflow-ct-runs.png](./images/mlflow-ct-runs.png)

2. Click a run to open it. On the `Overview` tab, the `model_version` tag tells you which version of the model in the Model Registry this run produced. So if something looks off with a model in `test` or `prod`, you can come back here to see how it was trained.

    ![mlflow-ct-run.png](./images/mlflow-ct-run.png)

3. Expand a run to see the runs of its steps. Open `train-model` and go to the `Model metrics` tab to see the training curves, just like you did for your notebook run.

    ![mlflow-ct-train-model.png](./images/mlflow-ct-train-model.png)

4. Every time the pipeline runs, a new run shows up here. As the course goes on, the pipeline will be triggered by alerts, by new data and by new features. Come back to this experiment from time to time, select a few runs and click `Compare` to see how your model changes 📈

    ![mlflow-ct-compare.png](./images/mlflow-ct-compare.png)
