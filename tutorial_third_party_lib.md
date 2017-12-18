In this tutorial we will learn how to add a third party dependency to an ESROCOS project and consume messages.

Please make sure a camera device with id 0 (``video0``) is available on your machine.

## Create a Component
If you do not know how to create an ESROCOS component, please have a look into the [previous tutorial](tutorial_component_development).



* Go to the esrocos folder and create a new project ``esrocos_create_project tutorial_camera_capture``, When asked for dependencies, enter ``external/opencv``
* Checkout and install dependencies via ``esrocos_fetch_dependencies``
* Set the language to ``cpp``
* Add a function ``camera`` with a sporadic PI and call it ``capture``
* Also add a dummy function with an RI and connect it to the ``capture`` PI.
* Leave the gui and generate the code skeletons with ``esrocos_generate_skeletons``
* go into newly created camera folder and edit the ``camera.cc`` file

```
#include "camera.h"
#include <opencv2/opencv.hpp>

using namespace cv;

void camera_startup()
{
    /* Write your initialization code here,
       but do not make any call to a required interface. */
}

void camera_PI_capture()
{
    VideoCapture cap(0); // open the default camera
    if(!cap.isOpened())  // check if we succeeded
    
    namedWindow("raw",1);
    namedWindow("edges",2);
    
    Mat frame;
    Mat edges;
    cap >> frame; // get a new frame from camera
    cvtColor(frame, edges, COLOR_BGR2GRAY);
    GaussianBlur(edges, edges, Size(7,7), 1.5, 1.5);
    Canny(edges, edges, 0, 30, 3);
    imshow("raw", frame);    
    imshow("edges", edges);
    if(waitKey(100) >= 0);
}
```

## Add External Dependency

## Digression: External Dependency Handling

## Linking and Building External Libraries

Congratulations, you successfully added an external dependency to an ESROCOS component.

Next tutorial: system integration
