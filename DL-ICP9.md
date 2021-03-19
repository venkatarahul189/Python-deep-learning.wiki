### video link:-
### Q1-Plot the loss and accuracy for both training data and validation data using the history object in the source code.
* Here first i imported all the libraries like shown.
```
from keras import Sequential
from keras.datasets import mnist
import numpy as np
import matplotlib.pyplot as plt
from keras.layers import Dense
from keras.utils import to_categorical
```
* Then next i display the first image in the training data.
```
plt.imshow(train_images[0,:,:],cmap='gray')
plt.title('Ground Truth : {}'.format(train_labels[0]))
plt.show()
```
* After that i process with the given data.
* And finally i Plotting loss for the both training data and validation data using a history object and Plotting Accuracy for the both training data and validation data using a history object like shown.
```
plt.plot(history.history['accuracy'])
plt.plot(history.history['val_accuracy'])
plt.legend(['train', 'test'], loc='upper right')
plt.title('Accuracy data comparison')
plt.ylabel('Accuracy')
plt.xlabel('epoch')
plt.show()
```
### Q2-Plot one of the images in the test data, and then do inferencing to check what isthe prediction of the model on that single image.
* Here also same as first import the libraries and then import the data.
* And then here Plotting one of the images in the test data, and then do inferencing to check what is the prediction of the model.
* Finally here i predicting the image like shown.
```
pred = model.predict(test_data[image_index].reshape(1,784))
print("Image ater predection:",pred.argmax())
```
### Q3-We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens.
* Here also everything same on the previous code but here i created a network and summarize the history of accuracy and loss like shown.
```
plt.plot(history.history['loss'])
plt.plot(history.history['val_loss'])
plt.title('model loss')
plt.ylabel('loss')
plt.xlabel('epoch')
plt.legend(['train', 'test'], loc='upper left')
plt.show()
```
### Q4-Run the same code without scaling the images and check the performance?
* Here also everything same import all the libraries and import the data from the given source code.
* And here i just run the same code but without scaling the images and check the accuracy performance.
### Learnings:
* In this lecture i learned about Image Classification on the hand written digits data set
### Remarks:
* Nothing and everything looks good.
