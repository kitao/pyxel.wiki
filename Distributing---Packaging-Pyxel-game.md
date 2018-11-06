# Windows
Tested on Windows 10.

1. Install cx_freeze
`python -m pip install cx_Freeze --upgrade`

2. create setup.py in your Pyxel game folder. 
Don't forget to edit these variables in the file
* NAME
* VERSION
* DESCRIPTION
* MAIN_FILE
```
NAME = "Pyxel game"
VERSION = "0.1"
DESCRIPTION = "My own Pyxel game."
MAIN_FILE = "main.py"


###########################################
import sys,os
from cx_Freeze import setup,Executable

additional_library = ['numpy.core._methods','numpy.lib.format']
PYTHON_PATH = os.path.dirname(sys.executable)
os.environ['TCL_LIBRARY'] = r'{}\tcl\tcl8.6'.format(PYTHON_PATH)
os.environ['TK_LIBRARY'] = r'{}\tcl\tcl8.6'.format(PYTHON_PATH)

setup(
    name=NAME,
    version=VERSION,
    description=DESCRIPTION,
    executables=[Executable(MAIN_FILE,base = "Win32GUI")],
    options={
            'build_exe': {
                'includes':additional_library,
                'packages':['OpenGL']
                }
            }
    )

```

3. Build `python setup.py build`

4. Check & run your application. It's in the **`build`** folder