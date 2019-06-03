# Py2exe  
https://medium.com/dreamcatcher-its-blog/making-an-stand-alone-executable-from-a-python-script-using-pyinstaller-d1df9170e263
`pyinstaller --onefile radu.py` 
***

# Py2exe  

** py2exe ** is a distutils extension which allows to build standalone Windows executable programs (32-bit and 64-bit) from Python scripts; Python 3.3 and later are supported. It can build console executables, windows (GUI) executables, windows services, and DLL/EXE COM servers.  

https://sourceforge.net/projects/py2exe/files/py2exe/0.6.9/ 


1. Create you _setup.py_ script in the same directory with your script:  

`From distutils.core import setup`  
`import py2exe`  
`setup(console=['your_script_to_convert.py'])`  

2. Open cmd in the location of your scripts and run:  
`python setup.py install`  
`python setup.py py2exe`

Inside dist folder you have the executable   


# cx_freeze 

1. Create you _setup.py_ script in the same directory with your script:  

`from cx_Freeze import setup, Executable`  
`setup(`  
`name="GUI PROGRAM",`  
`version="0.1",`  
`description="MyEXE",`  
`executables=[Executable("smtp_send_text.py", base="Win32GUI")],`  
`)`  

2. Open cmd in the location of your scripts and run: 

`python.exe setup.py build`