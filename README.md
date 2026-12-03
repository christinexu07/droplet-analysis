# Droplet Analysis

A Python-based program for detecting, tracking, and characterizing dense emulsion droplets in planar extensional flows from high-speed experimental video data. 

## Description
The Repository is organized into three processing piplines: 
### 1. Droplet Detection and Tracking (sam2_folder_for_video_prediction/):
This project uses Meta's Segment Anything Model 2 (SAM2) to identify individual droplets at certain frame intervals, generate segmentation masks, and track their movement across many frames. 
From the segmentation masks, the program can extract geometric data such as droplet area, perimeter, centroid, solidity, etc. 
### 2. Error Detection (heuristics_for_error_detection/):
A collection of heuristic quality-control algorithms evaluate output masks to avoid inclusion of erroneous or out-of-focus objects detected by the SAM2 pipeline.
### 3. Curvature Analysis (droplet_analyses_claude/):

## Getting Started

### Dependencies

* Describe any prerequisites, libraries, OS version, etc., needed before installing program.
* ex. Windows 10

### Installing

* How/where to download your program
* Any modifications needed to be made to files/folders

### Executing program

* How to run the program
* Step-by-step bullets
```
code blocks for commands
