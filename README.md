# 3D Laser Scanner

A computer vision-based 3D scanning system that uses laser line triangulation to reconstruct 3D point clouds from 2D video footage.

## Overview

This project implements a structured light 3D scanner using a laser line projector and a calibrated camera. The system processes video frames to detect laser lines and reconstructs 3D geometry through line-plane intersection calculations.

## Features

- **Camera Calibration**: Custom chessboard pattern detection and camera intrinsic parameter estimation
- **Laser Line Detection**: HSV-based color filtering to isolate laser projections
- **3D Reconstruction**: Ray-plane intersection for accurate depth recovery
- **Reference Pattern Detection**: Automatic fiducial marker recognition for plane estimation
- **Point Cloud Generation**: Exports colored 3D point clouds in PLY format

## Setup

### Requirements

- Python 3.x
- OpenCV
- NumPy
- Open3D

### Installation (Google Colab)

The notebook is designed to run in Google Colab and includes all necessary setup:

```python
!pip install open3d
```

All dependencies are automatically installed when you run the first cell.

## Usage

### 1. Camera Calibration

Before scanning, calibrate your camera using the custom chessboard pattern:

1. Capture 50+ images of the calibration pattern from different angles
2. Place images in `calibration_images/` directory
3. Run the calibration process to generate `intrinsics.xml`

### 2. 3D Scanning

1. Set up two rectangular reference patterns (one vertical, one horizontal)
2. Record video while sweeping a laser line across your object
3. Process the video to generate a 3D point cloud

The scanner automatically:
- Detects reference rectangles in the first frame
- Estimates laser plane positions from reference points
- Computes 3D coordinates via ray-plane intersection
- Colors points using the original frame data

## Project Structure

- **utils.py**: Core geometric functions (plane fitting, ray-plane intersection, homography utilities)
- **cameraCalibrator.py**: Camera calibration pipeline with custom pattern detection
- **scanner.py**: Main 3D reconstruction pipeline
- **Unit Tests**: Math verification for geometric calculations

## Technical Details

### Calibration Pattern

Uses a custom rectangular border with an internal chessboard pattern featuring:
- 4 outer corner points
- Inner chessboard corners for precise calibration
- XY orientation markers

### 3D Reconstruction Pipeline

1. **Pattern Detection**: Locates reference rectangles using contour analysis
2. **Plane Estimation**: Computes 3D planes from homography decomposition
3. **Laser Detection**: HSV thresholding isolates laser line pixels
4. **3D Point Calculation**: Intersects camera rays with estimated laser plane
5. **Color Mapping**: Projects 3D points back to original frame for color extraction

### Key Algorithms

- Homography-based plane recovery
- Least-squares plane fitting
- Corner subpixel refinement
- Lens distortion correction

## Output

The scanner generates:
- **output.ply**: Colored 3D point cloud (viewable in MeshLab, CloudCompare, etc.)
- **intrinsics.xml**: Camera calibration parameters

## Testing

The notebook includes unit tests for:
- Ray creation and transformation
- Plane fitting accuracy
- Ray-plane intersection calculations

Run these to verify the mathematical foundations before scanning.

## Notes

- Designed for Google Colab with `cv2_imshow` patching for image display
- Includes pause/resume controls during video processing (press 'p'/'c')
- Press 'q' to quit processing early
- Best results with consistent lighting and a bright, narrow laser line

## Future Improvements

- Multi-laser scanning for faster capture
- Mesh reconstruction from point clouds
- Real-time scanning visualization
- Automatic reference pattern generation

## License

This project is provided as-is for educational and research purposes.
