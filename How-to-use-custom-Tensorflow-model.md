## Model creation

### Step 1, Train a model with [Tensorflow](https://www.tensorflow.org/learn)

### Step 2, Save the model 
It is important to not just serialize the model the pickle, joblib or others, but to use the Tensorflow's included method, e.g.

```
model = tf.keras.Sequential([
    tf.keras.layers.Dense(5, input_shape=(3,)),
    tf.keras.layers.Softmax()]) # Change to your trained model.
model.save('model')
```

### Step 3, add the directory created in Step 2 to the resources folder.

### Step 4, slightly modify source code; Part 1

In class `RefactoringNotificationTask`, change row `Prediction model = new ScikitModel()` in method `run()`, to 

```
Prediction model = new TensorflowModel()
```
(Or make sure that this row is actual)


### Step 5, slightly modify source code; Part 2.

In class `TensorflowModel`, change attribute `modelResourcePath` to the name of directory you created in step 2.

Also, check that names of Input Layer and Output Layer correspond to the ones used in `runModel()` method. To get the names used in your model, run the following command, from Tensorflow.

```
saved_model_cli show --dir <model> --tag_set serve --signature_def serving_default
```
Where <model> is the path to your model from step 2.

Example: 
![image](https://user-images.githubusercontent.com/18403426/164481990-b91bec19-6f41-402c-8dae-b5593259c7e3.png)

Once you perform all the steps, the plugin built with Gradle task `buildPlugin` will use the model you added.