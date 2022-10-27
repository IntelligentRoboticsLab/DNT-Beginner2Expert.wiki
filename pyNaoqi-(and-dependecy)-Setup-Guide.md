This guide is meant for linux users and has been proven to work for Ubuntu 20.04.3 LTS and Ubuntu 22.04.1 LTS

If anything in this guide seems outdated, you can check the documentation for 2.8 [here](http://doc.aldebaran.com/2-8/dev/python/install_guide.html)

# Python 2.7
Install python2 using
```
sudo apt install python2 python-pip
```

## Installing Opencv
```bash
python2 -m pip install opencv-python==4.2.0.32
```
## Installing Numpy
```bash
python2 -m pip install numpy
```

## [Optional] Pip not installed
If you have trouble installing these packages with pip, because it isn't installed, try the following commands.
```bash
curl https://bootstrap.pypa.io/pip/2.7/get-pip.py --output get-pip.py
python2 get-pip.py
```

# pyNaoqi SDK
##### _Version 2.4.3.28 of the pynaoqi-python2.7 sdk has been proven to work correctly, but isn't used anymore_
##### _Version 2.8.6.23 of the pynaoqi-python2.7 sdk has been proven to also work correctly_

## Downloading

[Download pyNaoqi version 2.8.7.4 here](https://drive.google.com/file/d/1V0vkp9Nj_58pe_mGUsniX0pIwjEyS4hL/view?usp=sharing)

SDKs for other Operating systems can be found [here](https://www.softbankrobotics.com/emea/en/support/nao-6/downloads-softwares)

_If the link doesn't work, ask a member of the team for access to the google-drive._

## Installing
Move and then extract the tar.gz file in a directory where you won't delete it.
This can be done in ubuntu by right clicking the file and pressing "Extract Here"
An example of where you could place it would be: 

```bash
~/Documents/DNT/pynaoqi
```

### Setting Environment Variables
* PYTHONPATH: link to a specific folder inside the pynaoqi folder
* QI_SDK_PREFIX: link to the pynaoqi folder

Open the **~/.bashrc** file with your favorite editor
```bash
nano ~/.bashrc  # Open in console

or

code ~/.bashrc  # Open in Visual Studio Code

or 

vim ~/.bashrc # If you're crazy
```

Add these lines at the bottom of the file and replace '/path/to/pynaoqi-folder' with the absolute path to the folder you just extracted
```bash
export PYTHONPATH=${PYTHONPATH}:/path/to/pynaoqi-folder/lib/python2.7/site-packages
export QI_SDK_PREFIX=/path/to/pynaoqi-folder
```
If you placed the pynaoqi folder in the suggested folder the above line should look a bit like this
```bash
export PYTHONPATH=${PYTHONPATH}:/home/[your name here]/Documents/DNT/pynaoqi/lib/python2.7/site-packages
export QI_SDK_PREFIX=/home/[your name here]/Documents/DNT/pynaoqi
```

After adding the above lines, source the .bashrc file:
```bash
source ~/.bashrc
```

To test if the environment variables have been set correctly run these commands:
```bash
echo $PYTHONPATH #Returns the path you set and should end with lib/python2.7/site-packages
echo $QI_SDK_PREFIX #Returns the path to the pynaoqi folder
```

## Testing 
Run these commands in a terminal
```python
python2
import naoqi
```
If this code runs without any errors everything works!
If it doesn't, check the Known Naoqi Errors section.

## Known pyNaoqi Errors

ImportError: libpython2.7.so.1.0: cannot open shared object file: No such file or directory

Solution: set LD_LIBRARY_PATH in the same way you set PYTHONPATH.

ImportError: No module named naoqi

Solution: PYTHONPATH not correcctly set. Check the testing section to see if the path is set corretly.

ImportError: version `ZLIB_1.2.9' not found

Solution: [Zlib fix](https://stackoverflow.com/questions/48306849/lib-x86-64-linux-gnu-libz-so-1-version-zlib-1-2-9-not-found)