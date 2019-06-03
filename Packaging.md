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

* The package manager pip or easy_install are located `C:\PythonX.x\Scripts` or `/usr/local/lib/python2.7/dist-packages`

* Easy Install is a python module (``easy_install``) bundled with ``setuptools`` that lets you automatically download, build, install, and manage Python packages.  

 ### pip installation
* https://pip.pypa.io/en/stable/installing/
* In order to install python packages you need pip package manager which install packages from Python Package Index (PyPI). If pip is not available, run following:  

* MAC: `sudo easy_install pip`  
* Debian\Ubuntu: `apt install python-pip` or `apt-get install python3-pip`  
* CenOS\RHEL: `yum install epel-release` then `yum install python-pip`  
* Fedora: `dnf install python-pip` or `dnf install python3`     


 When importing a module, python looks in `sys.path` variable which is a list of string that specifies the search path for module; `sys.path` is initialized from env variable PYTHONPATH plus an installation-dependent default.    


PYTHONPATH is an environment variable, much like PATH, and it is used by the Python interpreter to find out where to look for modules to import (it can be modified according to the module location:    
UNIX: `export PYTHONPATH=$PYTHONPATH:/Path/to_pymodules` or     `export PYTHONPATH=$PYTHONPATH:"pwd"` 

WINDOWS:`set PYTHONPATH=%PYTHONPATH%;C:\My_python_lib`      




**Install package locally (lib/ dir) using requirements.txt**  
`pip install -r requirements.txt -t lib/`   


https://packaging.python.org/tutorials/installing-packages/ 
