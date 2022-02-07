# Installing VS Code
1.   Get the VS Code installer from their official page: [VS Code Download Page](https://code.visualstudio.com/). For this guide, I used Stable Build for Windows (x64) but you may use the one that fits you best. 
![](https://github.com/kingd0mz/install-python-wiki/blob/main/vscode.png)

2. Run the file. You may keep all defaults.

3. Open the newly installed software to check if installation is successful.

# Installing Python
1.   Get the Python installer from their official page: [Python Download Page](https://www.python.org/downloads). For this guide, I used Python 3.9 but you may use later versions as well. 
![](https://github.com/kingd0mz/install-python-wiki/blob/main/Python%20Download%20Page.png)

2. Run the file. Check "Install launcher for all users..." and "Add Python 3.x to PATH...". Also take note of the location where Python is installed.
![](https://github.com/kingd0mz/install-python-wiki/blob/main/python%20setup.png)

3. Open your terminal. This can be done through your IDE or opening the Command Prompt: Win + R --> cmd

4. Type "python". If it proceeds to open python, Python is installed and configured correctly. Else if you encounter an error such as "Python is not recognized as an internal or external command", proceed to configuring your environment variables.

5. Type "pip". If it proceeds to open pip, Pip is installed and configured correctly. Else if you encounter an error such as "Pip is not recognized as an internal or external command", proceed to configuring your environment variables.

# Configuring your environment variables

1. Go to search bar and type python. Click open file location.
![](https://github.com/kingd0mz/install-python-wiki/blob/main/search.png)

2. Copy the address where Python.exe is located (the folder path)
![](https://github.com/kingd0mz/install-python-wiki/blob/main/folder.png)

3. Win + R --> sysdm.cpl
![](https://github.com/kingd0mz/install-python-wiki/blob/main/sysdmcpl.png)

4. Advanced --> Environment Variables
![](https://github.com/kingd0mz/install-python-wiki/blob/main/system-properties.png)

5. User Variables --> PATH
![](https://github.com/kingd0mz/install-python-wiki/blob/main/path.png)

6. Add New --> (Put the folder path here then move it to the top)
7. OK --> Save.
8. Restart VS Code to let it detect python.