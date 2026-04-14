import numpy as np
import matplotlib.pyplot as plt

print ("Hello Day!")

dice1= np.randomd.randint(1,7,100)
dice2 = np.random.randint(1,7,1000)
sum_dice = dice1 + dice2
print(np.mean(sum_dice))

