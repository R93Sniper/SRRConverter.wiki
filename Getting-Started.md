In order to use this program, there are a set of pre-requisites to get started. You can do this in a standard environment or a virtual environment (VENV). For the sake of simplciity, we are going to assume usage in a virtual environment using Anaconda. If you are not using Anaconda, adjust accordingly.

# Pre-Requisites
### Step 1: Installing Anaconda and setting up a VENV </br>
Get an [Anaconda Distribution](https://www.anaconda.com/download) for your system alongside Navigator. Once installed, create a VENV with Navigator with a name that's easy to remember. For this page we will assume the usage of `SRRC` as our VENV name. 

### Step 2: Ensure you have the correct version of Python
This project was built with Python version 3.10.18 and requires it to run. When setting up your environment, ensure that you have Python 3.10.18 installed. If you are using Anaconda, you can specify that version during install. If you are not, you can go to the [Official Python Download Page](https://www.python.org/downloads/) to get 3.10.18 under the "Specific Releases" subsection.

### Step 3: Install FBX SDK
To export files to FBX, you need the Autodesk 2020.3.7 [Python FBX SDK](https://aps.autodesk.com/developer/overview/fbx-sdk) ([Win](https://damassets.autodesk.net/content/dam/autodesk/www/files/fbx202037_fbxpythonsdk_win.exe)) ([Linux](https://damassets.autodesk.net/content/dam/autodesk/www/files/fbx202037_fbxpythonsdk_linux.tar.gz)), which will provide a wheel file (.whl) to install. You can install the whl file with `pip install path\to\your_package.whl` in your environment


# Running the program
Once all the Pre-Requisites are cleared, you can start running the program. The program can be run in two different modes: Command Line and User Interface. Command Line is fully featured and allows batch conversion of file types. The User Interface is easier to use and allows batch and single file conversion as well as selecting an input/output directory outside of the program's directory, but is updated after the CLI version and may be missing features.


### Command Line
Run the file `BatchConvert.py` in the main directory. Any files you wish to convert **must** be in the `Input` folder and their subdirectories per type, and converted files will be placed in the `Output` folder and its subdirectories. The program will ask you what file types you want to convert from and to, as well as some related information (such as including a debug log or not). Once you have made your selection, the program will run and convert your files, informing you of any issues along the way. Once complete, the program will stop running. You can invoke the program again if you want to do more conversions

### GUI
Run the file `gui.py` in the main directory. There are some fields for you to select your input and output directory, and some checkboxes for if you want logs to be generated or if you want to do a Single Conversion vs a Batch Conversion. Click the export button to run the program. There's a progress bar, but smaller conversions tend to be fast enough that the progress bar doesn't seem to do anything. Larger Conversions will be more visible however.