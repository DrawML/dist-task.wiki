A Guide for Environment Settings for Dist-Task
=====================

1. Master
-----------

2. Slave
--------------
1. install cuda
2. install nvidia graphic driver
3. install cuDNN
4. install tensorflow (must be python 3.5 above)
5. install pycuda
 - sudo apt-get install build-essential python-dev python-setuptools libboost-python-dev libboost-thread-dev -y
 - sudo apt-get install libboost-all-dev
 - export PATH="$CUDA_HOME/include:$CUDA_HOME/bin:$PATH"
 - export CUDA_ROOT=$CUDA_HOME
 - sudo pip3 install pycuda
 - .....
<br>
...

#### Helpful Links
https://www.tensorflow.org/versions/r0.10/get_started/os_setup.html#optional-install-cuda-gpus-on-linux<br/>
http://askubuntu.com/questions/799184/how-can-i-install-cuda-on-ubuntu-16-04</br>
https://www.ahnbk.com/?p=398<br>