# Overview

* 
*

# Video Outline
Demo Video -> [linkTBD](https://youtube.com)
## Challenges
My most difficult challenge when implementing this project were:
* Produce an image that matches the output display's resolution by cropping/downsampling using Bi-Linear Algorithms.
* Optimizing the image acquisition to reach the maximum framerate of the camera by cutting out delays and timeouts. 
* Optimizing the LED Matrix for visual fidelity and resolution by effective pixel separation and diffusion. 
## Lessons Learned
The most important topics I learned from this project were:
* YUV and RGB Color science, image downsampling with Bi-Linear Algorithms
* Capturing Images using the V4L2 APIs.
* Debugging WiFi driver on Buildroot using Kernel Logs.
* Accessing Hardware Registers using mmap to map physical address to virtual address space of the process. 
* Device Trees and how they describe the hardware setup to the Kernel. 
* Setting up multiple VLANs and enabling routing on OpenWRT.