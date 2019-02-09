# Training

To reproduce the results on this repository you'll need first to clone it on your machine `git clone https://github.com/pedroprates/sentiment-analysis.git`, and then download the training data [here](https://drive.google.com/uc?export=download&id=14OK_8FfFdkoJUcpAl5cb0zEPcqmKUVhT), leave it on a `data` folder. 

All the action happens on the `train.py` file. It should receive a couple of parameters: 

1. **Reviews Path** - *--reviews*: The path of your *.txt* file that contains all the reviews of your training data
2. **Labels Path** - *--labels*: The path of your *.txt* file that contains all the labels of your training data
3. **Output path** - *--output*: The path where you'd want to store the parameters to be saved of your trained network. The `train.py` will automatically save the *weights* and *parameters* of your trained network so you can load it later and predict on other reviews. 
4. **Hidden Nodes** - *--hidden*: The number of hidden nodes that the hidden layer will have. The default value is 10, but feel free to play with this number and see if you can achieve better performance! Be careful not to overfit, though.
5. **Learning Rate** - *--lr*: The learning rate of your training process. Again, the default value is 0.01, but feel free to change and try to achieve better performances.
6. **Minimum** - *--minimum*: The minimum number of appearances of each word on the training data to be added to the network's vocabulary. The default value is 20. 
7. **Polarity** - *--polarity*: The number of polarity of each word to be considered. This polarity is calculated as a log-ratio of the positive appearances over the negative appearances of each word on the training data. The default value is 0.05.


With that said, the call for training the network is:
```
python train.py --reviews data/reviews.txt \
                --labels data/labels.txt \
                --output model \
                --hidden 10 \
                --lr 0.01 \
                --minimum 20 \
                --polarity 0.05
```

The training shouldn't take longer than one minute, and you should replace the paths on this code to the paths corresponding to those files on your environment. As soon as the training is completed, there will be 3 `.npy` files saved on your *output directory*:

1. **weights_0_1.npy**: The trained weights from the input to the hidden layer 
2. **weights_1_2.npy**: The trained weights from the hidden layer to the output layer
3. **parameters.npy**: The parameters of the network. This file contains parameters such as: number of hidden nodes, learning rate, vocabulary and *word2index* dictionary to reproduce the trained network. 
