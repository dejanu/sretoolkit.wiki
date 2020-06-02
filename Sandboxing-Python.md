### Virtual Environments
- semi-isolated Python environment (self-contained directory) that allows packages to be installed for use by a particular application, rather that being installed system wide.
- enable the user to install for each python project different libraries, dependencies and why not, even a different Python interpreter 

### Modules and Tools  
1. **venv** 
    * standard module for creating virtual environments, and has been part of Python since Python 3.3. Starting with Python 3.4, it defaults to installing pip into all created virtual environments.
    * create virtual env: `python3 -m venv VENV_ENV_NAME`
    * activate virtual env: windows `VENV_ENV_NAME\Scripts\activate.bat` or linux `source VENV_ENV_NAME/bin/activate`

2. **pyenv**  

[Pyenv version management repo](https://github.com/pyenv/pyenv) 


3. **pipenv**  
    * wrapper over pyenv
    * user installation: `pip install --user pipenv`
    * install dependencies per project, first cd into project directory then: `pipenv install requests`
        * pipenv will create a Pipfile , Pipfile.lock and a .venv directory
        * run the entry-point for your project using pipenv: `$ pipenv run python app.py`
, using `pipenv run` ensures that the installed packages are available for your python script
        * if you want to enter in the virtual environment (old school `activate`) just invoke `$pipenv shell`
    * In order to have the **.venv** directory in current directory set the **env_var** for user: 
`PIPENV_VENV_IN_PROJECT : true`  
    * _Pipfile_ = track which dependencies your project needs  
    * _Pipfile.lock_ = dependencies of the install package (e.g flask)    

    * `pipenv install django` #it will update the Pipfile and Pipfile.lock for the new installed packages    
    * `pipenv shell` # spawn a subshell aka activate venv   
    * `exit` #deactivate shell    

`pipenv --where` #looks for Pipfile   
`pipenv install` #install all dependencies from Pipfiles


4. **virtualenv** 
    * tool that allows you to create virtual environments both for Python 2.7 and Python 3.x., it can be use as standalone in place of Pipenv
    * syste-wide installation: `pip install virtualenv` 
    * virtualenv can be configured in `~/.bashrc` via env var `export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python2.7`
    * create virtual env specifying the python interpreter :  `virtualenv -p /usr/bin/python2.7 VENV_ENV_NAME` or `python3 -m virtualenv --python=$(which python) ENV_NAME` 
    
    * activate virtual env `VENV_ENV_NAME/Scripts/activate.bat` or `source VENV_ENV_NAME/bin/activate` or for somelinux distros it could be in the location of you virtualenvs `~/.virtualenvs/` 
    * for Python2 install the module `pip install virtualenv`
    * for Python3 use the build-in venv module `C:\Python36\Tools\scripts\pyvenv.py`
 

5. **virtualenvwrapper**
    * installation: `pip-install --no-deps virtualenvwrapper` skip dependencies for MAC issue   
    * Virtualenvwrapper is just a wrapper around virtualenv. You need to execute the `source /usr/local/bin/virtualenvwrapper.sh` or `Python\Python36-32\Scripts\virtualenvwrapper.bat` script every time when you need to use it, so you need to put it into your `~/.bashrc` file or add it to %path% aka `setx path "%path%;c:\dir1\dir2"`:   
    * virtualenvwrapper will create `/usr/local/bin/virtualenvwrapper.sh`, add it to your `~/.bashrc` file:   
`echo "source /usr/local/bin/virtualenvwrapper.sh" >> ~/.bashrc` 
    * prerequisites, create dir in which **all virtual environments** will be installed `~/envs`
      ```bash
        export WORKON_HOME=~/envs && \
        mkdir $WORKON_HOME && \
        source /usr/local/bin/virtualenvwrapper.sh && \```
    * create virtualenv:  
`mkvirtualenv --python=python3.5 VENV_NAME`   
`(VENV_NAME)$ pip install -U django==1.11 ##install pkg in VENV`  
`(VENV_NAME)$ which django-admin.py`  

    * activate a virtual environment:   `workon VENV_NAME`   
    * delete a virtual environment:   `rmvirtualenv VENV_NAME`   
    * list all the virtual environment previously created:  `lsvirtualenv`

**!! note that `venv` does not permit creating virtual environments with other versions of Python (only Python3). For that, install and use the `virtualenv` package.**

6.**Conda**  

"Having been involved in the python world for so long, we are all aware of pip, easy_install, and virtualenv, but these tools did not meet all of our specific requirements. The main problem is that they are focused around Python, neglecting non-Python library dependencies, such as HDF5, MKL, LLVM, etc., which do not have a setup.py in their source code and also do not install files into Python’s site-packages directory"


Create venv:  
`>>conda create --name VENV_NAME django`  
`>>conda create --name VENC_name python=3.x`  
  
List venvs:  
`>>conda env list`  
`>>conda info --envs`  

Remove venv (the venv must be deactivate before removal):  
`>>conda-env remove -n VENV_NAME`     

Activate/Deactivate venv:  
`>>activate/deactivate VENV_NAME` 

1) conda create -n <nameoftheapplication> python=3.6  
2) source activate <nameoftheapplication> Note: For Windows just put activate  
3) pip install django   
4) django-admin.py startproject <nameoftheapplication>  

Search an package:  
`>>conda search scipy`  

To install a specific package such as SciPy into an existing environment “myenv”:  

`>>conda install --name myenv scipy`    

### Sources  
[Follow Pipenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/)  


```bash
# Mac/Linux
sudo apt-get install python3-venv    # If needed
python3 -m venv .env
source .env/bin/activate
pip install -r requirements.txt
export set FLASK_APP=hello_app.webapp
python3 -m flask run
```
```powershell
# Windows
py -3 -m venv .env
.env\scripts\activate
pip install -r requirements.txt
set FLASK_APP=hello_app.webapp
python -m flask run
```














