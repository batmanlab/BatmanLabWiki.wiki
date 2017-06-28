1. Git clone the development branch of CIP
```
git clone https://github.com/acil-bwh/ChestImagingPlatform.git CIP
cd CIP
git checkout develop
cd ..
```
2. Choose a build location. Example: /pylon1/project_name/user_name
```
Cd /pylon1/project_name/user_name
Mkdir CIPBuild
Cd CIPBuild
```
3. Configure and generate CIP
```
ccmake  /pylon1/project_name/user_name/CIPBuild ./CIP
```
* Check install path in cmake file. Change it to desired install directory
* Recommended install directory: /home/user_name/CIP_Install

4. Compile the code.
```
make
make install
```
* Check /home/user_name/CIP_Install to verify the installation. 

5. Next, we will build Cip-Python
```
Cd /pylon1/project_name/user_name/CIPBuild/CIP-build
make
```
* The build location of cip_python: /pylon1/project_name/user_name/CIPBuild/CIP-build/cip_python
* To enable python import of the cip_python library either add this path to the system path or copy the below directories to local python installation
```
cp -R /pylon1/project_name/user_name/CIPBuild/CIP-build/cip_python /home/user_name/anaconda2/lib/python2.7/site-packages
cp -R /pylon1/project_name/user_name/CIPBuild/CIP-build/Resources /home/user_name/anaconda2/lib/python2.7/site-packages
```
6. Install cip_python dependencies
```
Pip install dicom
Pip install pynrrd
Pip install pydicom
Pip install nipype
```
7. Configure and VTK-Python
```
cd /pylon1/project_name/user_name/CIPBuild/VTKv7-build
ccmake
```
* Check install path in cmake file. Change it to desired install directory
* Recommended install directory: /home/user_name/CIP_Install
* Re-configure VTKv7 to build python wrapping. VTK_WRAP_PYTHON = On
```
make
make install
```
* Check /home/user_name/CIP_Install/bin/vtkpython to verify the installation. 
8. To enable python import, modify the bash file and add below lines.
```
vi /home/user_name/.bashrc
export LD_LIBRARY_PATH="$HOME/CIP_Install/lib:$LD_LIBRARY_PATH"
export LD_LIBRARY_PATH="$HOME/CIP_Install/lib64:$LD_LIBRARY_PATH"
export PYTHONPATH="$HOME/CIP_Install/lib/python2.7/site-packages:$PYTHONPATH"
export PYTHONPATH="$HOME/CIP_Install/bin:$PYTHONPATH"
```

References
* [VTK error](http://stackoverflow.com/questions/28761702/getting-error-glintptr-has-not-been-declared-when-building-vtk-on-linux)