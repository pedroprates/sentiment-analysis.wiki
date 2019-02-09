# Prediction

It's pretty straightforward to make a prediction on your own review, to check how good the model is. For this, you'll use the `predict.py` file, and to run this script you'll need to fill only two arguments:

1. **Review**: The review to be predicted (put it inside double quotes)
2. **Model Path** - *--path*: The path where the model files are stored, *i.e.* the path where the **weights_0_1.npy**, **weights_1_2.npy** and **parameters.npy**, created by the training (on `train.py`), are. This should be a simple string containing the path of the folder. 

So, the script to call a prediction on your own review is: 
```
python predict.py "This movie is really bad" --path model
```

You should change the review to your own review, and the path to the path where your model files are stored. This should print the prediction of your review, if it's a **positive** or **negative** review. 

Have fun! :-)