## Tensorflow version
Tensorflow 2.3 is installed system-wide. Direct import within python3.7 script will let you use the Tensorflow 2.3 with optimized GPU support. To test, type `python3` in terminal to open up an interactive session and do:
```
import tensorflow as tf
tf.__version__ # print out the current version of tensorflow
tf.config.experimental.list_physical_devices() # list all available GPU devices
```
### Use Tensorflow 2.3 with the virtual environment
