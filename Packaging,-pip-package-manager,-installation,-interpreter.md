***
# Installation for Linux distribution

```bash
wget https://www.python.org/ftp/python/3.7.4/Python-3.7.4.tar.gz
tar -xvf Python-3.7.4.tar.xz
cd Python-3.7.4/
./configure
make
# apt-get install zlibc zlib1g zlib1g-dev
make install
which python3 
#/usr/local/bin/python3
```

# Quick python interpreter and virtual env setup for machine

```
# download and update package list
sudo apt-get update

# install virtual env
sudo apt-get install virtualenv

# create virtualenv
virtualenv -p python3 venv

# activate virtualenv
source venv/bin/activate
```
# Package managers

pip vs easy_install
https://packaging.python.org/discussions/pip-vs-easy-install/ 


[pip](https://pip.pypa.io/en/stable/user_guide/)
* Install pip `/usr/bin/easy_install pip`  
* Configure pip to pull from other mirrors (create `pip.conf` for linux or `C:\Users\<USER>\AppData\Roaming\pip\pip.ini` for windows):  
`$HOME/.config/pip/pip.conf` (`/etc/pip.conf`), e.g:  

```bash
# pip install --no-cache-dir
pip config set global.cache-dir false
```
```bash
[global]

timeout = 60
index-url = https://https://download.zope.org/ppix/releases_pypi_all/simple

trusted-host = artifactory.domain.net
```


* install module from tarball  
`pip install relative_path_to_seaborn.tar.gz`  
or  
   ```bash
      cd directory_containing_tar.gz
      tar -xvzf tar_file_name.tar.gz
      pip install .
      python setup.py install
    ```



 
* The package manager pip or easy_install are located `C:\PythonX.x\Scripts` or `/usr/local/lib/python2.7/dist-packages`

* Easy Install is a python module (``easy_install``) bundled with ``setuptools`` that lets you automatically download, build, install, and manage Python packages.  

 ### pip installation
* https://pip.pypa.io/en/stable/installing/
* In order to install python packages you need pip package manager which install packages from Python Package Index (PyPI). If pip is not available, run following:  

* MAC: `sudo easy_install pip`  
* Debian\Ubuntu: `apt install python-pip` or `apt-get install python3-pip`  
* CenOS\RHEL: `yum install epel-release` then `yum install python-pip`  
* Fedora: `dnf install python-pip` or `dnf install python3`     

# Modules

Python modules are objects and have several useful attributes, e.g the `__name__`, a module's __name__ depends on how you're using the module:  
  

* if you `import` the module then: `__name__` is the module's filename;  
* if you run the module as a standalone app: `__name__` == `__main__`  
So when you import your module everything under `if __name__ == "__main__":` will not be excuted

**Non standard modules** can be found on Python Package Index: [PyPI](https://pypi.python.org/pypi)  

The packages location:  
* Windows : Default libraries are in `C:\PythonX.x\Lib\` and third-party modules should be stored in `C:\Python\Lib\site-packages\`.
* Linux: `/usr/local/lib/pythonX.x/site-packages/`

**Get site-packages directory**: `python -c "import site; print(site.getsitepackages())`  
**View installed packages**: `pip freeze` or `pip list` 

 When importing a module, python looks in `sys.path` variable which is a list of string that specifies the search path for module; `sys.path` is initialized from env variable PYTHONPATH plus an installation-dependent default.    


PYTHONPATH is an environment variable, much like PATH, and it is used by the Python interpreter to find out where to look for modules to import (it can be modified according to the module location:    
UNIX: `export PYTHONPATH=$PYTHONPATH:/Path/to_pymodules` or `export PYTHONPATH=$PYTHONPATH:"pwd"` 

WINDOWS:`set PYTHONPATH=%PYTHONPATH%;C:\My_python_lib`      




**Install package locally (lib/ dir) using requirements.txt**  
`pip install -r requirements.txt -t lib/`   


https://packaging.python.org/tutorials/installing-packages/ 

**Calling `python -m module_name` vs. `python path/to/file`**

`python -m pip`(shortcut for calling a module which invokes `pip`'s `__main__.py`) so it equivalent `python path/to/my/python/lib/site/-packages/pip/__main__.py`


# Python Interpreter

* Execute python command in shell and writing multiple instructions on one line:  
`$ python -c 'import os; print(os.getcwd())'`   

* Execute python script and remain in interpreter   
` python -i script.py `


