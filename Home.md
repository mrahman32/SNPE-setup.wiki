# Prerequisits
1. Ubuntu 18.04
2. Python 3.6


# Installations
I am using a Ubuntu-18.04 in Virtual Box. Ubuntu-18.04 comes with preinstalled Python 3.6. First, we will set an alias for python3 in the ~/.bashrc file. The reason behind setting up the alias is to start python3.6 by writing the python command.

First open the .bashrc file using terminal
    ```sudo nano ~/.bashrc```
Then add the line at the end of the file
   ``` alias python=python3```

Next we have to install pip3
```sudo apt -y install python3-pip```


* After that we need to set priority of the python library ```$ sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.6 2```
* Check the python list ` $ update-alternatives --list python`

After that install these library one by one using pip3_
* install numpy `pip3 install numpy==1.16.5`
* install sphinx `pip3 install sphinx==2.2.1`
* instal scipy `pip3 installscipy==1.3.1`
* install matplotlib  `pip3 install matplotlib==3.0.3`
* install scikit-image `pip3 install scikit-image==0.15.0`
* install protobuf `pip3 install protobuf==3.6.0`
* install pyyaml  `pip3 install pyyaml==5.1`
* install mako `pip3 install mako`
* install clang `pip3 install clang`
* install tensorflow `pip3 install tensorflow==2.3.0`

