## Configuration File

The configuration file contains three modules that must be setup, they each have different variables that will be described below.

### Pipeline
The pipeline module is meant for building and setting the order of various video processing modules
```json
"module": "pipeline"
```
Now the video processing pipeline must be built with other modules that are mentioned in the next section
```json
"pipeline": []
```
To record the output of the video processing pipeline the _record_ parameter must be set to true, the save path must be given and the output video framerate must be stated (this must be hard coded since videos cannot have variable framerate)
```json
"record": true,
"outpath": "/path/to/save/file.avi",
"fps": 15,
```

### Pipeline Sub-modules
The modules that are used to build the image processing and object detection pipelines

#### Darknet
Module for initializing the yolov3 object detection library given the model folder path and the detection confidence percentage 
```json
"module": "darknet",
"model": "/path/to/model",
"confidence": 60
```

#### Image Processing
Module for writing pipeline output information on top of the output image (the one that gets recorded on the pipeline module)
```json
"module": "visual obj",
"color": [0, 255, 0],
"thickness": 4
```
This module is perfect for debugging.

### ZED Camera
The camera module is for setting up the camera along with all of the supported parameters
```json
"module": "ZED"
```
#### Live Video
The live video feed must always include input resolution and framerate
```json
"resolution": "1080",
"fps": 30,
```
Supported framerate resolutions are the following
```json
"VGA"
"720"
"1080"
"2k"
```
If you want to record the video stream the following must be included in the module
```json
"record": true,
"outpath": "/path/to/save/file.svo"
```
#### Prerecorded Video
Prerecorded videos ignore every other parameter but the following two, these parameters can be ignored if the _prerecorded_ keyword is false
```json
"prerecorded": true,
"inpath": "/path/to/recording.svo",
```

### Server
The server module is for setting up, well, the server
```json
"module": "HTTP",
"ip": "0.0.0.0",
"port": 8080
```

