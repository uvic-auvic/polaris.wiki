This page explains the basics of OpenCV. For a more advanced features, check out __________

## Installation
We will be using OpenCV 3 in Ubuntu 16.04. A good installation tutorial can be found at [Install OpenCV 3.4.4](https://www.learnopencv.com/install-opencv-3-4-4-on-ubuntu-16-04/). Currently there is no fast way to install OpenCV. If you find a better tutorial feel free to use it as long as its for OpenCV 3.

Depending on the installation tutorial used, you may have to include parameters while compiling: g++ -std=c++11 file_name.cpp -o file_name \`pkg-config opencv --cflags --libs\`
## Display Input
OpenCV contains tools used for image processing. Input can be taken from either a live video feed or from a saved video/image. For video input, each frame is processed separately.

The following takes a live video feed and displays it.

```c++
#include "opencv2/videoio.hpp"
#include "opencv2/highgui.hpp"

int main(int argc, char** argv)
{
    cv::VideoCapture src(0);
    cv::Mat frame;

    while(src.read(frame))
    {
        cv::imshow("Window", frame);
        cv::waitKey(30);
    }
    return 0;
}
```
* `cv::VideoCapture src(0)` takes video input from 0 and stores its reference in src. 0 refers to the default camera on the device, normally a webcam. Use src("path_to_file") to take input from a saved file.
* `cv::Mat frame`. Mat is an OpenCV data type used to store a single image. For more information on Mat, visit [Mat - The Basic Image Container](https://docs.opencv.org/2.4.13.7/doc/tutorials/core/mat_the_basic_image_container/mat_the_basic_image_container.html).
* `src.read(frame)` stores the current frame, taken from the video input src, and stores it in the variable frame. read() return true if src is taking video input, false if not.
* `imshow("Window", frame)` displays frame in a pop-up window. The parameter "Window" is just the name of the window and is used to differentiate different windows. Options for editing the display window can be found at [User Interface](https://docs.opencv.org/2.4/modules/highgui/doc/user_interface.html?highlight=namedwindow).
* `cv::waitKey(30)`. Delay, measured in milliseconds.


