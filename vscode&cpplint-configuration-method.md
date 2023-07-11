Using cpplint requires a python environment.   
You can search for cpplint in the extended plug-in library of Visual Studio Code, and there is a Windows environment configuration tutorial in the plug-in.  

## linux

## Windows
Anaconda3 downloads:
- [Official website](https://www.anaconda.com/download) 
- [Quark network disk](https://pan.quark.cn/s/a4424570c894)

Find the Anaconda Powershell prompt in the start menu, install cpplint open the anaconda Prompt, run the following command:  
`pip install cpplint`   
After the installation is complete, enter the above command again, and you can see the address of cpplint installation.  
Save the installation address of cpplint  

check the install result by the installation address of cpplint, example:  
`dir c:\ProgramData\Anaconda2\Scripts\cpplint.exe`  


## VSCode Settings

## Extension Settings
* cpplint.cpplintPath: set cpplint executable path, path on windows should like c:\\ProgramData\\Anaconda2\\Scripts\\cpplint.exe
* cpplint.lintMode: set cpplint mode, avialable value are single and workspace
* cpplint.lineLength: set line length strict, default is 80 characters
* cpplint.excludes: set exclude rules, which is related path and shell globbing is preforming, abosluted path is supported right now
* cpplint.filters: set filters, only error messages whose category names pass the filters will be printed
* cpplint.root: set the root directory used for deriving header guard CPP variables
* cpplint.repository: set top level directory of the repository, used to derive the header guard CPP variable
* cpplint.extensions: set the allowed file extensions that cpplint will check
* cpplint.languages: set the allowed vscode language identifiers that cpplint will check (Currently only on single file mode)
* cpplint.headers: set the allowed header extensions that cpplint will consider to be header files
* cpplint.verbose: verbose level, errors with lower verbosity levels have lower confidence and are more likely to be false positives  

## VSCode Settings
![image](https://github.com/Aliang98/LaglessDesk/assets/55448368/dddaa55e-a5b5-4dcd-bac5-d2d471b626d5)  

Modify Cpplint Path to your local path:  

## This Project
cpplint.verbose: level 0
