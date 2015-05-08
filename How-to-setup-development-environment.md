1. Clone this repository
1. If you are using Mac or Linux install mono (http://www.mono-project.com/) 
1. Run ``build.sh`` (on Mac or Linux) or ``build.cmd`` (on Windows) from command line
1. Open ``src/core`` folder in separate Atom window, press ``Cmd+Shift+P`` (on Mac) or ``Ctrl+Shift+P`` (on Windows or Linux) and select ``Update package dependencies: Update``. It is necessary to install package dependencies specified in ``package.json``
1. To register the package in Atom, you should run from command line following command:  
    ``apm develop core <full path to src/core folder>``  
    _todo: do it in ``build.fsx``_  
    _todo: rename the package to something like FSharp.Atom.Core_  
1. Type ``atom -d`` in command line to run Atom in development mode. If you open any F# file errors panel in the bottom should appear.   

### Useful links:
* [Creating Atom Packages](https://atom.io/docs/v0.64.0/creating-a-package)