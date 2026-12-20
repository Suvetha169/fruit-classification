# Fruit Image Classification using a Pre-trained AI Model

Identifies the type of a fruit from an uploaded image using **MobileNetV2** (TensorFlow/Keras), pre-trained on ImageNet. No training or dataset download is needed. Built in Python for Google Colab.

## How it works

```
Upload image --> Resize 224x224 --> MobileNetV2 (pre-trained) --> Find the fruit --> Show predicted fruit
```

1. The image is resized to 224 x 224 and scaled for the model.
2. MobileNetV2 gives probabilities for 1000 ImageNet classes.
3. The program checks the model's best 5 guesses (inside the code, not displayed) for a known fruit with at least 10% confidence.
4. It shows only the predicted fruit, or says no known fruit was found.

## Fruits supported

Apple, Banana, Orange, Lemon, Strawberry, Pineapple, Pomegranate, Fig, Jackfruit, Custard Apple.

## Run on Google Colab

1. Open [colab.research.google.com](https://colab.research.google.com) and create a new notebook.
2. Paste the full content of `fruit_classifier.py` into a cell and run it.
3. The model downloads the first time (about 14 MB), so internet is needed.
4. Click **Choose Files** and upload a fruit image.

TensorFlow, NumPy and Matplotlib are already available in Colab.

## Example output

```
Predicted fruit: Apple
```

or, when no known fruit is found:

```
No known fruit found in this image
```

Add your own screenshot here after running the program.

## Settings you can change

| Setting | Where | Effect |
|---|---|---|
| `MIN_CONFIDENCE = 0.10` | Top of the code | Higher value gives fewer but more certain answers |
| `fruit_names` | Top of the code | Add or remove fruits (use the ImageNet class name) |

## Project files

| File | Description |
|---|---|
| `fruit_classifier.py` | Main program |
| `README.md` | This file |
| `Fruit_Classification_Project_Report.pdf` | Project report |

## Limitations

- Knows only the 10 fruits above. Mango, grapes, watermelon and others are not ImageNet classes.
- The apple class is the Granny Smith variety, so other apples may be missed or mislabelled.
- Blurry images or many objects in one image reduce accuracy.

## Future scope

Transfer learning on a fruit dataset such as Fruits-360 to support more fruits, live camera detection, a web or mobile app.

## Author

Suvetha, B.Tech AI & Data Science (First Year), KIT, Coimbatore.
