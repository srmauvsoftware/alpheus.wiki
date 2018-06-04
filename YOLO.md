## YOLO

[YOLO](https://github.com/pushkalkatara/alpheus/tree/yolo) branch of the repository contains all the assets and components required to train a [YOLOv3](https://pjreddie.com/darknet/yolo/) real-time object-detection system that the AUV would use to detect objects underwater.

For our dataset, we mixed BeaverAUV's open sourced [dataset](https://github.com/beaverauv/robosub_transdec_dataset) that contains around 1700 images of relevant underwater objects with our [own](https://drive.google.com/drive/u/0/folders/0Bytn4MXYDAa9d3lKaDJMd1BrSTg). We have also extracted frames from Youtube [videos](https://docs.google.com/spreadsheets/d/1XosYk72TpEXuv6kvLoXbJbrDuLyMfzIVFro1v-iv9pQ/edit#gid=0) of AUV competitions for a more diverse dataset.   

The Pascal-VOC based image annotations provided by the BeaverAUV dataset had to be converted to YOLO's format (as shown below) using python scripts that parse XML annotations and map the corresponding values.
 
![[category number] [object center in X] [object center in Y] [object width in X] [object width in Y]](https://timebutt.github.io/static/content/images/2017/05/screen11.PNG) 

_[category number] [object center in X] [object center in Y] [object width in X] [object width in Y]_

