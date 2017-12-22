## Create a project
After installig ESROCOS, step into the esrocos workspace and source the environment script to provide access to the ESROCOS workflow tools ``. env.sh``. Then call ``esrocos_create_project`` with the argument "tutorial_driver" to create your first esrocos component. 

  ![esrocos_create_project](https://github.com/ESROCOS/esrocos.github.io/blob/master/images/create_component/esrocos_create_project.png)

## Enter dependencies

The ESROCOS project creation workflow starts with an interactive dialogue questioning for some information about you and the project. Most important however is the information on other packages the new project should depend on. For this tutorial our project depends on one package: ``types/base`` provides the most central ESROCOS data types needed for every ESROCOS development.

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

There will be a new folder ``driver`` with automatically generated ``driver.cc`` and ``driver.h``. Also another one for the test function but we can ignore that at this point. The header file normally needs no manipulation.

We edit the code of driver.cc to call the RI method defined in the header:

```
#include "driver.h"

void driver_startup()
{
    /* Write your initialization code here,
       but do not make any call to a required interface. */
}

void driver_PI_trigger()
{
  driver_RI_trigger_out();    
}

```

## Pack it for reuse

In this tutorial we will not build the project (as it would fulfill no purpose after all) but pack it to be reused later on.

1) Step out of the fucnction directory into the project folder and pack the source folder: 
``zip driver.zip driver/*``

2) Create a directory to export the function to:
``mkdir ~/tool-inst/share/components_library/tutorial_driver``

Go back to edit mode via ``esrocos_edit_project``:

3) In the Interface view editor, double-click on the function to edit the properties, right click on Source Text and select the file named "driver.zip" that you just created.

4) In the Interface View editor, right click on the function and select Export Functions -> Select the folder you just created. It will ask you for an export name: change the default "interfaceview" with "tutorial_driver"

go to your export folder ``cd ~/tool-inst/share/components_library/tutorial_driver`` remove the auto-generated dataview aadl file and generate a new one:

```
rm tutorial_driver_dv.aadl
taste-update-data-view tutorial_driver.asn
```

Congratulations, you developed a driver component and exported it on your system so it can be reused in future system integration.