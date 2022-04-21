## Model creation

The plugin can use a sklearn binary classifier saved `.pmml` format and inferences with the use of [PMML4S](https://github.com/autodeployai/pmml4s). There are many ways to obtain a model in that format but we will describe the pipeline used in the creation of the classifier used in the plugin.

### Step 1, Train a model with [sklearn](https://scikit-learn.org/stable/)
Most of the sklearn's models are supported by the PMML converter but it's best to first consult with the [list](https://github.com/jpmml/jpmml-sklearn#supported-packages) of such ML models. 

### Step 2, Save a model in `.pmml` format with [sklearn2pmml](https://github.com/jpmml/sklearn2pmml) python module.
We provide an example of usage of the aforementioned module, however, recommend first reading the documentation on the module's GitHub page

```
from sklearn2pmml.pipeline import PMMLPipeline

pipeline = PMMLPipeline([
	("classifier", classifier) # classifier is the model trained in step 1.
])

from sklearn2pmml import sklearn2pmml

sklearn2pmml(pipeline, "my_cool_model.pmml", with_repr = True)
```

### Step 3(optional), changing the list of used features
By default, the model uses 78 features described in Gradle module available [here](https://github.com/JetBrains-Research/extract-method-experiments/blob/master/extract-method-metrics/src/main/java/org/jetbrains/research/extractMethod/metrics/features/Feature.java), although, it is possible to inference the model with a subset of these features (given it was trained on the same subset). 

In order to change the list of used metrics, it is needed to pass an augmented list of indices of used metrics in this [line](https://github.com/JetBrains-Research/anti-copy-paster/blob/7ff2de35e957b8b45948f19f453ffac1a05a6309/src/main/java/org/jetbrains/research/anticopypaster/models/PredictionModel.java#L14). 

E.g. if one wants the model to not access feature 'TotalSymbols', then they should delete element `1` from the `leftFeatures` list.
P.s. the order in which features' id are passed matters.

### Step 4, add the `.pmml` model file to `src/main/resources/`

### Step 5, slightly modify source code

In class `RefactoringNotificationTask`, change row `Prediction model = new TensorflowModel()` in method `run()`, to 

```
Prediction model = new ScikitModel()
```

Once you perform all the steps, the plugin built with Gradle task `buildPlugin` will use the model you created!
