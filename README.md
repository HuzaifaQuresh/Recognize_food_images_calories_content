# Food Image Recognition and Calorie Estimation

A CNN model that recognises food items from images and estimates their calorie content, to help track dietary intake.

## Contents

- `Recognize_food_images_calories_content/Recognize_food_items_from_images_and_estimate_calories.ipynb` — the notebook (5 cells)
- `Recognize_food_images_calories_content/food_recognition_model.h5` — the trained model file
- `Recognize_food_images_calories_content/README.md` — the original project note, including the dataset links

## Dataset

As noted in the subfolder README: Food-101 — https://www.kaggle.com/datasets/dansbecker/food-101/data and http://data.vision.ee.ethz.ch/cvl/food-101.tar.gz

## Method

As seen in the notebook, it uses TensorFlow, OpenCV, numpy, scikit-learn and tqdm.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook "Recognize_food_images_calories_content/Recognize_food_items_from_images_and_estimate_calories.ipynb"
```

No accuracy figure is quoted here — the notebook was documented, not re-run.
