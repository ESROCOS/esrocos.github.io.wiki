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

## Generate Skeletons

## Build Project

## Pack it for reuse