## Create a project

  ![esrocos_create_project](https://github.com/ESROCOS/esrocos.github.io/blob/master/images/create_component/esrocos_create_project.png)
## Enter dependencies
  ![enter dependencies](https://github.com/ESROCOS/esrocos.github.io/blob/master/images/create_component/esrocos_enter_dependencies.png)
  ![esrocos_create_project](https://github.com/ESROCOS/esrocos.github.io/blob/master/images/create_component/esrocos_created_project.png)
## Artifacts in the new project

  ![esrocos_create_project](https://github.com/ESROCOS/esrocos.github.io/blob/master/images/create_component/esrocos_new_project_dir.png)

  ![esrocos.yml](https://github.com/ESROCOS/esrocos.github.io/blob/master/images/create_component/esrocos_yml.png)

## Fetch dependencies 

``esrocos_fetch_dependencies``
* check out and install dependencies via autoproj
* types will be compiled into dataview.aadl

## Edit project via TASTE-GUI

``esrocos_edit_project``

* taste GUI
* Under dataview to the left all the imported data types
* on the right the canvas, create a function by using the context menu (right click) and choose ``new function``

Various settings can be set for the function, one of the more important being the source language which we will set to C++ (cpp)

  ![create a function](https://github.com/ESROCOS/esrocos.github.io/blob/master/images/create_component/esrocos_function_parameters.png)

A PI is ingoing connection, in this case it is supposed to be called not from external modules but cyclic to drive our system. A cycle length of 100ms is set.

  ![create a function](https://github.com/ESROCOS/esrocos.github.io/blob/master/images/create_component/esrocos_define_driver.png)

* An RI is an outgoing connection. It can be called from within the function and will call the code of the method it is connected to.

![create a function](https://github.com/ESROCOS/esrocos.github.io/blob/master/images/create_component/esrocos_ri.png)

* It can be set to expect a parameter to be passed to the receiving function

## Create dummy functions

* at the moment taste cannot generate skeletons for unconnected Interfaces

## Generate Skeletons


``esrocos_generate_skeletons``

## Pack it for reuse

In this tutorial we will not build the project (as it would fulfill no purpose after all) but pack it to be reused later on.

Rename the module from TASTE-DataView to "MyExported-Dataview" (for instance).

(do the same in the .acn if you kept it)

3) Click on the InterfaceView tab and create a function. e.g. MyFunction

4) Generate the function skeletons and edit the code..

5) Go to the shell and zip it:

$ zip myfunction.zip myfunction/*

6) In the Interface view editor, double-click on the function to edit the properties

7) Right click on Source Text and select the file named "myfunction.zip" that you just created.

8) Create a directory to export the function:

$ mkdir ~/tool-inst/share/components_library/myfunction

9) In the Interface View editor, right click on the function and select Export Functions -> Select the folder you just created
It will ask you for an export name: change the default "interfaceview" with "Myfunction"

10) go to your export folder (~/tool-inst/share/components_library/myfunction) and rename the ASN.1 file:

$ mv DataView.asn MyExportedFunction_DataView.asn
$ taste-update-data-view MyExportedFunction_DataView.asn