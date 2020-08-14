## Tensorflow
### TensorFlow 2.3
Tensorflow 2.3 is installed system-wide. Direct import within python3.7 script will let you use the Tensorflow 2.3 with optimized GPU support. To test, type `python3` in terminal to open up an interactive session and do:
```
>>import tensorflow as tf
>>tf.__version__ # print out the current version of TensorFlow
>>tf.config.experimental.list_physical_devices() # list all available GPU devices
```
- when using Tensorflow 2.3 with the virtual environment, remember to use the option '--system-site-packages'. This will allow you to use the pre-installed Tensorflow 2.3 optimized with the server's GPU without extra effort.

### To use Tensorflow 1.15
For users who prefer more control of the low-level functions, Tensorflow 1.15 is THE better choice. However, since the system can no-longer have two versions of TensorFlow co-exist, whoever needs this will have to install it by themself. Fortunately, it is pretty easy with pip and virtual env. 
```
$python3 -m venv PATH_TO_YOUR_CHOICE_OF_VENV
$source PATH_TO_YOUR_CHOICE_OF_VENV/bin/activate
$pip3 install tensorflow-gpu==1.15
```
> after deactivating the specific venv you will be able to use TensorFlow 2.3 agian
## System-wide settings about TensorFlow
```
TF_FORCE_GPU_ALLOW_GROWTH=true # prevent TensorFlow to allocate all memories on GPU
TF_CPP_MIN_LOG_LEVEL=3 # prevent TensorFlow to log debugging message
```