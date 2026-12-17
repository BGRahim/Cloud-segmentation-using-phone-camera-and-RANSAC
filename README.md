# 3D Reconstruction from Phone Photos

A Jupyter notebook (`Cloudseg_RANSAC_Phone.ipynb`) that builds coloured 3D point clouds from photos taken with a phone camera.

## Pipeline
1. Calibrate the camera with chessboard photos and undistort the images.
2. Detect RootSIFT features (after CLAHE contrast enhancement) and match them between every pair of photos.
3. Run RANSAC with the 5-point algorithm, then recover each camera pose from the Essential matrix.
4. Triangulate with the mid-point method.
5. Add cameras one at a time using Umeyama registration inside RANSAC.
6. Refine cameras and points with bundle adjustment, remove outliers and save the cloud.

## Setup
The saved run used Python 3.14.2.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

## Input data
Set `BASE_DIR` in the first code cell to your project folder.

```
BASE_DIR/
├── references_camera_calib/   # chessboard photos
├── scene_1/                   # photos of object 1
├── scene_2/                   # photos of object 2
└── scene_3/                   # photos of object 3
```

- Photos must be `.jpg`, `.jpeg` or `.png` (convert HEIC first).
- The chessboard has 19 × 13 inner corners; change `PATTERN_SIZE` for another board.
- Calibration needs at least 5 photos where the board is detected.

## Photo requirements
The project needs **three objects**, one in each of the folders `scene_1`, `scene_2` and `scene_3` inside the project folder.

For each object:
- Upload **at least 10 photos** to its folder.
- Move around the object and take each photo with a rotation of about **5–10 degrees** around it compared to the previous one, so that neighbouring photos overlap strongly.
- Keep the object in the frame, well lit and sharp. Textured surfaces give better results than plain or shiny ones.
- Use the same phone, orientation and resolution as for the calibration photos, and keep the zoom fixed.

## Run
Open the notebook and choose *Restart Kernel and Run All*.

**Warning:** each run deletes the previous calibration results and scene results before writing new ones.

## Output (in `BASE_DIR/outputs/`)
| File | Content |
|---|---|
| `camera_params.npz` | Camera matrix, distortion, image size, RMS error |
| `calib_*.jpg` | Calibration checks |
| `scene_N/` | Step-by-step visualisations |
| `scene_N.ply` | Coloured point cloud |
| `scene_N.html` | Interactive 3D view (needs internet to load Plotly) |

## Main settings
| Name | Default | Meaning |
|---|---|---|
| `WORK_WIDTH` | 2000 | Image width used for reconstruction |
| `RATIO` | 0.8 | Lowe's ratio test |
| `F_THRESHOLD` | 1.5 px | RANSAC inlier distance |
| `RANSAC_ITERATIONS` | 1000 | Tries per image pair |
| `MIN_INLIERS` | 25 | Minimum inliers to keep a pair |
| `MAX_REPROJ` | 3.0 px | Final reprojection limit |
| `MIN_ANGLE` | 2.0° | Minimum angle between rays |

## Results from the saved run
- Calibration: RMS reprojection error of 0.681 px.
- `scene_1`: only 3 of 20 cameras registered, giving 40 points. More overlap and more surface texture would likely help.

## License
All rights reserved. You may view this project, but using, copying or modifying it needs my written permission. See [LICENSE](LICENSE).
