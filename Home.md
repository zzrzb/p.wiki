In [1]: import numpy as np

In [2]: class knn_data():
   ...:     def __init__(self):
   ...:         pass
   ...:     def train(self,x,y):
   ...:         self.x_train=x
   ...:         self.y_train=y
In [6]: class knn_data():
   ...:     def __init__(self):
   ...:         pass
   ...:     def train(self,x,y):
   ...:         self.x_train=x
   ...:         self.y_train=y
   ...:     def predict(self,x,k):
   ...:         x_test=x.shape[0]
   ...:         x_train=self.x_train.shape[0]
   ...:         distance=title(x,(x_shape[0],1))-self.x_train
   ...:         distance=distance**2
   ...:         distance=distance.sum(axis=1)
   ...:         distance=diatance**0.5
   ...:         sortdistance=distance.argsort()
   ...:         count={}
   ...:         num_test=distance.shape[0]
   ...:         for i in range(num_test):
   ...:             closest_y=sortdistance[:k]
   ...:             y_pred[i]=np.argmax(np.bincount(closest_y))
   ...:         return y_pred
