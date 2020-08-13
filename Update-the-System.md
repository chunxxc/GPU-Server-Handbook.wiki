### All in all, can follow this guide: https://towardsdatascience.com/build-and-setup-your-own-deep-learning-server-from-scratch-e771dacaa252
## Update system package manager
```
sudo apt update #run system manager
sudo apt full-upgrade -s #this will print out all possible updates. Updates should happen when they include security and cuda
sudo apt full-upgrade 
```
> after updating the system, a reboot is usually needed to let the driver and CUDA happily marry again
## Update Nvidia-driver 
```
apt search nvidia-driver # search for available driver version and take a look into nvidia to see what your card support:https://www.nvidia.com/Download/index.aspx?lang=en-us
sudo apt-get purge nvidia*
sudo add-apt-repository ppa:graphics-drivers #use it if you can not see the newest driver
sudo apt-get update
sudo apt-get install nvidia-XXX
```
> perhaps a reboot is needed again
- test nvidia-smi should now work agian
```
sudo apt autoremove # remove the leftovers
```
## Install CUDA Toolkit 
Follow this https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=deblocal
- remember to change the ENV path in /etc/bash.bashrc:
```
export LD_LIBRARY_PATH=/usr/local/cuda-11.0/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}:/usr/local/cuda-11.0/extras/CUPTI/lib64
export LD_LIBRARY_PATH=/usr/local/cuda-11.0/lib64\
export PATH=/usr/local/cuda-11.0/bin${PATH:+:${PATH}}
export GLPATH=/usr/lib export
```
then do:
```
source /etc/bash.bashrc
```
for cuDNN: https://developer.nvidia.com/rdp/cudnn-download (need register account and use the general linux tar file) and follow:https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html
## Now tensorflow
:exclamation:  CAUSION! Carefully check what Tensorflow supports which python version, sometime the old TF 1.X don't work the newest python!
```
sudo add-apt-repository ppa:deadsnakes/ppa # alternative ppa that has newest libs
sudo apt-get install pythonX.Y,pythonX.Y-dev # the old version still exist, they are all at /usr/bin/python*
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/pythonX.Y N # add the python as one alternative
```
:exclamation:  CAUSION! There can only be one pip in the system! Do not try to install python pip3, which means: DO NOT $pip install --upgrade pip!
```
sudo update-alternatives --config python3 # set prior for which python to use when hit "python3"
```
- if the above makes the apt_pkg module missing, do 
```
sudo cp /usr/lib/python3/dist-packages/apt_pkg.cpython-36m-x86_64-linux-gnu.so /usr/lib/python3/dist-packages/apt_pkg.so
```
Download the Bazel source and bootstrap it on the server in local user libs (do not sudo) follow this:https://docs.bazel.build/versions/master/install-compile-source.html#download-distfile

then follow here:https://www.tensorflow.org/install/source (but be aware: all command should be done with 'sudo' except for Bazel, which is only needed locally to create the image)
./configure: 
* OpenCL: No
* ComeputeCPP: No
* ROCM: no
* TensorRT: NO
* use clang as CUDA compiler: No
### :crying_cat_face: Up to now 4 hours has past