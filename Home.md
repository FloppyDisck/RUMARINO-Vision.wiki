## What is this project?

Usually edge computing based projects are monolithic, which means if the developers don't create an edge case for every possible scenario the program will most likely fail and halt the system in question. This is why module based systems are so popular, if developed correctly, when one module fails it can potentially restart while the rest of the system operates without it.

This is what this project is. An parallel module based system that allows to be configured without any programming, allowing its users to integrate once and leave to run.

## Overview  

The program is built around three modules:
* Camera Module - Which acts as a wrapper for the Zed Stereoscopic camera SDK with the capacity to convert the image output into the standard OpenCV image format and be able to record the feed uninterrupted
* AI Pipeline module - The pipeline provides modularity to easily swap in and swap out features of the detection algorithm. Some modules contains a wrapper for a modified Darknet, an open source neural network, and can also record its output feed uninterrupted
* API - a solution to give external programs the capacity to interface with the executable and be able to get live detection data from it
