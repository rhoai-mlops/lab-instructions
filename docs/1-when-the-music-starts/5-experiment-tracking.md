## Experiment Tracking

Training a model is rarely a one-shot thing. We change the number of epochs, add a layer, use different data... and every time we get a slightly different model. After a few rounds it's hard to remember which settings gave which accuracy 🤯

This is what **experiment tracking** is for. Every training becomes a **run** that records:

- **Parameters**: the settings we trained with, like the number of epochs
- **Metrics**: how well the model did, like accuracy and loss
- **Artifacts**: files that came out of the training, like the model itself or a chart

Runs are grouped into **experiments**, so we can compare them side by side.

OpenShift AI comes with **MLflow** for experiment tracking, and your workbench is already connected to it. In fact, you already tracked your first run: the `🧪 Track the Experiment` cell in `1-experiment_train.ipynb` sent it to MLflow. Let's go and have a look!

1. In OpenShift AI Dashboard, go to `Develop & train` > `Experiments` and select `<USER_NAME>-jukebox` as the project. You'll see the `jukebox-training` experiment that the notebook created.

    ![mlflow-experiments.png](./images/mlflow-experiments.png)

2. Click `jukebox-training`. This is the list of all the training runs of this experiment. For now there's only one: `notebook-training`.

    ![mlflow-runs.png](./images/mlflow-runs.png)

3. Click `notebook-training` to open the run. The `Overview` tab shows the **parameters** the model was trained with (`epochs`, `batch_size`, `optimizer`) and the latest value of each **metric**. `test_accuracy` is the same accuracy the notebook printed.

    ![mlflow-run-overview.png](./images/mlflow-run-overview.png)

4. Open the `Model metrics` tab. Here you see how `accuracy` and `loss` changed epoch by epoch, for both the training data and the validation data (`val_accuracy`, `val_loss`). If the validation accuracy stops improving while the training accuracy keeps going up, the model starts memorizing the training data instead of learning from it.

    ![mlflow-run-metrics.png](./images/mlflow-run-metrics.png)

5. Open the `Artifacts` tab. The confusion matrix and the `model.onnx` file are stored with the run, so you can always go back to the exact model a run produced.

    ![mlflow-run-artifacts.png](./images/mlflow-run-artifacts.png)

### Compare Runs (optional)

Experiment tracking shines when there's more than one run to compare.

1. Go back to `1-experiment_train.ipynb`, change `epochs=2` to `epochs=3` in the `model.fit()` cell, and run the notebook again from that cell onwards. _It takes a few more minutes._

2. Back in the `jukebox-training` experiment, you now have two `notebook-training` runs. Select both of them and click `Compare` to see their parameters and metrics side by side. Did the extra epoch help? 🤔

    ![mlflow-compare.png](./images/mlflow-compare.png)

We'll come back to MLflow when we train our model with pipelines, where every pipeline run is tracked automatically 🪄
