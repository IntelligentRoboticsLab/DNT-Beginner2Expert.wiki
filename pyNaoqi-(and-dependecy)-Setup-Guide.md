This guide has been proven to work for Ubuntu 20.04.3 LTS

If anything in this guide seems outdated, you can check the documentation [here](http://doc.aldebaran.com/2-1/dev/python/install_guide.html)

## Download Naoqi SDK
##### _Version 2.4.3.28 of the pynaoqi-python2.7 sdk has been proven to work correctly_
##### _Version 2.8.6.23 of the pynaoqi-python2.7 sdk has been proven to NOT work correctly_

[Link to pynaoqi-python2.7 version 2.4.3.28](https://drive.google.com/file/d/164z02r2LlB9MIntTOE75l4acgzlhailY/view?usp=sharing)

If the link doesn't work, ask a member of the team.

## Setting Environment Variables
* PYTHONPATH: link to pynaoqi folder
* LD_LIBRARY_PATH: Same as PYTHONPATH


Open the **~/.bashrc** file with your favorite editor
```bash
nano ~/.bashrc  # Open in console

or

code ~/.bashrc  # Open in Visual Studio Code

or

atom ~/.bashrc  # Open in Atom
```

## Python 2.7
Install python2 using
```
sudo apt install python2
```

Add these two lines at the bottom of the file
```bash
export PYTHONPATH=:/absolute/path/to/pynaoqi-folder
export LD_LIBRARY_PATH=$PYTHONPATH
```
After adding the above lines, run the .bashrc file:
```bash
source ~/.bashrc
```

To test if the environment variables have been set correctly run these commands:
```bash
echo $PYTHONPATH #Returns absolute path to the pynaoqi folder
echo $LD_LIBRARY_PATH #Returns the same as PYTHONPATH
```


## Testing if Naoqi is installed
Run these commands in a terminal
```python
python
import naoqi
```
If this code runs without any errors everything works!
If it doesn't check the Known Naoqi Errors section.

## Installing Opencv
```bash
python2 -m pip install opencv-python==4.2.0.32
```
## Pip not installed
curl https://bootstrap.pypa.io/pip/2.7/get-pip.py --output get-pip.py
python2 get-pip.py

## Installing Numpy
```bash
pip install numpy
```
## Download Choregraphe

This is necessary to run the program on the robot.

[Download Choregraphe](https://www.softbankrobotics.com/emea/en/support/nao-6/downloads-softwares)

ImportError: version `ZLIB_1.2.9' not found

Solution: [Zlib fix](https://stackoverflow.com/questions/48306849/lib-x86-64-linux-gnu-libz-so-1-version-zlib-1-2-9-not-found)


## Known Naoqi Errors

ImportError: libpython2.7.so.1.0: cannot open shared object file: No such file or directory

Solution: LD_LIBRARY_PATH not correctly set.

ImportError: No module named naoqi

Solution: PYTHONPATH not correcctly set or wrong sdk version (make sure to use the python one, not c++). 

OpenCV install fails:

Solutions:
The attemtped version is too new, try an older one
`pip2 install opencv-python==3.1`

ImportError: version `ZLIB_1.2.9' not found

Solution: [Zlib fix](https://stackoverflow.com/questions/48306849/lib-x86-64-linux-gnu-libz-so-1-version-zlib-1-2-9-not-found)

Error: opencv imshow is not installed

Solution: Use matplotlib.pyplot
```bash
// import matplotlib.pyplot
import matplotlib.pyplot as plt

// above in main
plt.ion()

// to show the image
plt.imshow(img)
plt.pause(0.001)
plt.clf()
```
 

