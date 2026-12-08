# Droplet Analysis

A Python-based program for detecting, tracking, and characterizing droplets in dense emulsions undergoing planar extensional flow using high-speed experimental video data. 

## Description
The repository is organized into three processing pipelines: 
### 1. Droplet Detection and Tracking (sam2_folder_for_video_prediction/):
This project uses Meta's Segment Anything Model 2 (SAM2) to identify individual droplets at every 50th frame, generate segmentation masks, and track their movement across subsequent frames. 
From these segmentation masks, the program extracts geometric data such as droplet area, perimeter, centroid, and solidity.
### 2. Error Detection (heuristics_for_error_detection/):
A collection of heuristic quality-control algorithms evaluates the segmentation masks to exclude erroneous or out-of-focus objects detected by the SAM2 pipeline.
### 3. Curvature Analysis (droplet_analyses_claude/):
The program uses a curvature-contour length parameterization in order to describe the dynamics of droplet contours. This includes a smoothing pipeline and a Fourier decomposition of the curvature-contour length data to further reduce the dimensionality of the problem. 

## Getting Started

### Dependencies

* Recommended system: Python 3.10-3.12, Linux environment, Git
* NVIDIA GPU with CUDA support for SAM2
* CUDA-compatible PyTorch Installation
* FFmpeg for video frame extraction 
* Exact required RAM, GPU memory, and disk space requirements have not been established

### Installing
1. Download and extract the repository ZIP file from GitHub. Navigate to the repository in your IDE using `cd droplet-analysis-main`
2. Recommended step: Create a Python virtual environment to download libraries and dependencies to:
`python -m venv .venv`. Activate the virtual environment at the start of each new terminal session using `source .venv/bin/activate`
3. In the virtual environment, install the PyTorch version compatible with your system. ([Installation guide](https://pytorch.org/get-started/locally/))
5. In the virtual environment, install remaining dependencies using: `pip install -r requirements.txt`. Requirements.txt automatically installs SAM2, so Git is required. 
6. Install FFmpeg:
   ```
   sudo apt update
   sudo apt install ffmpeg
   ```
7. Download the SAM2 model checkpoints [sam2.1_hiera_tiny.pt](https://dl.fbaipublicfiles.com/segment_anything_2/092824/sam2.1_hiera_tiny.pt) & [sam2.1_hiera_large.pt](https://dl.fbaipublicfiles.com/segment_anything_2/092824/sam2.1_hiera_large.pt).
8. Recommended step: Create a directory for the checkpoints within the repository's root directory `mkdir -p checkpoints` and move the downloaded .pt files in.

### Executing program
#### 0. Activate virtual environment
`source .venv/bin/activate`
#### 1. Extract video frames
Open the directory for the first pipeline: `cd sam2_folder_for_video_prediction`  
Extract frames from experimental video: `bash extract_frames.sh /path/to/frames /path/to/video.avi`  
Or extract frames from multiple videos: `bash extract_frames.sh /path/to/frames video1.avi video2.avi`  
The extracted frames are saved as numbered JPEG images in a separate subdirectory for each video.<br>
#### 2. Generate initial droplet segmentation masks. 
Update the parameters in main() function of `script_for_initial_predictions.py` 
* aviFiles: path to experimental video data 
* outputDirectory: location to store initial predictions
* sam2_checkpoint: path to SAM2 model checkpoints (see Step 8 of Installing)
* model_cfg: corresponding SAM2 model configuration 
* n: frame sampling interval (default set to 50)

Execute the script: `python script_for_initial_predictions.py`  
This outputs pickle files containing RLE masks, which are used in Step 3. 

#### 3. Detect, track, and measure droplets
`consolidated_droplet_workflow.py` combines droplet segmentation, tracking, geometric feature extraction, and visualization.  
Obtain a config.yaml file using: `python consolidated_droplet_workflow.py --save_config_template template_config.yaml`. Processing settings can be changed in this file, and the following file paths must be changed. 
```
paths:
  video_dir: /path/to/extracted/jpeg/frames
  pkl_dir: /path/to/initial/predictions
  output_dir: /path/to/analysis/results
```
If running multiple videos, use generate_configs.py with the template_config file to generate config files for each video.  
Execute the script: `python consolidated_droplet_workflow.py --config path/to/config/file`  
A general overview of this script's operations:  
* Loads initial droplet segmentation masks
* Initializes the SAM2 video predictor
* Divides the video into processing windows
* Propagates the droplet masks across consecutive frames
* Merges overlapping prompts and reconstructs consistent droplet identities
* Extracts geometric features from each droplet mask
* Generates an annotated visualization of the droplets

The main output is: blob_features.parquet.  
This contains droplet information across video frames, such as trajectory data, geometric properties, and segmentation mask information. 
#### 4. Perform error detection
Open the directory for the second pipeline: `cd ../heuristics_for_error_detection`  
Execute the error detection pipeline using the Parquet file from step 3 and the image frames from step 1. 
```
python droplet_analysis_pipeline.py \
    --input /path/to/blob_features.parquet \
    --image-dir /path/to/frames/video \
    --output-dir /path/to/analysis_output \
    --pixel-to-micron 2.46
```
A general overview of this script's operations:
* Removes trajectories that are below minimum geometric or duration requirements
* Evaluates image sharpness, contrast, and edge gradients for each droplet
* Applies filtering criteria to identify poorly focused or unreliable droplets
* Evaluates consistency, focus stability, area variation, and potential occlusion or breakup events.

The main outputs are: `filtered_conservative.parquet`, `filtered_balanced.parquet`, and `final_filtered_droplets.parquet`. The conservative file uses stricter quality criteria, and the balanced file uses less restrictive criteria. The final file is a copy of the conservative dataset.   <br>
For experiments involving multiple videos, `consolidate_parquet.py` can be used to combine datasets.
#### 5. Perform curvature analysis  
Open the directory for the third pipeline: `cd ../droplet_analyses_claude`  
Execute the curvature analysis pipeline using the filtered droplet parquet file from step 4. 
```
python spectral_curvature_processor.py \
    /path/to/analysis_output/final_filtered_droplets.parquet \
    --output /path/to/analysis_output/curvature_results.h5
    --lambda-cut 16.0 \
    --n-resample 64 \
    --pixel-size 2.46 \
    --frame-rate 800 \
    --workers 12
```
Parameter reference:  
* lambda-cut: spectral smoothing cutoff wavelength (micrometers)
* n-resample: number of uniformly spaced contour samples
* pixel-size: spatial calibration (micrometers/pixel)
* frame-rate: experimental frame rate (fps)
* workers: number of parallel processing workers  

These parameters should be changed according to computational resources and experimental conditions.  <br>
The main output is: `curvature_results.h5`  
This file contains time-resolved information on each droplet trajectory, including frame numbers, time vectors, local curvature distributions, Fourier mode amplitudes and phases, equivalent droplet radii, droplet areas and perimeters, centroid positions, and orientation measurements. 

## Workflow Overview

```mermaid
flowchart TD
    A([Experimental video])

    A --> B["1. Frame Extraction<br/>extract_frames.sh"]
    A --> C["2. Initial Mask Generation<br/>script_for_initial_predictions.py"]

    B --> D([JPEG images])
    C --> E([Initial segmentation masks])

    D --> F["3. Droplet Detection and Tracking<br/>consolidated_droplet_workflow.py"]
    E --> F

    F --> G([blob_features.parquet])

    G --> H["4. Error Detection<br/>droplet_analysis_pipeline.py"]
    D --> H

    H --> I([final_filtered_droplets.parquet])

    I --> J["5. Spectral Curvature Analysis<br/>spectral_curvature_processor.py"]

    J --> K([curvature_results.h5])

    classDef script fill:#ddf4ff,stroke:#54aeff,color:#24292f
    classDef data fill:#f6f8fa,stroke:#8c959f,color:#24292f

    class B,C,F,H,J script
    class A,D,E,G,I,K data
```
## Things to add to this File
* Clarify how to make the config files
* Address limitations of the repository (especially which values and file paths are hard coded)
* Computational resource requirements 
