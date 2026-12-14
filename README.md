# Synthetic aerial traffic imagery with CARLA

These Python scripts capture overhead views of simulated traffic for evaluating object detectors. You can vary the camera height, weather and traffic density to compare scenes under different conditions.

The scripts project the 3D bounding boxes of vehicles and pedestrians into the camera image. They use semantic segmentation to filter the boxes, then save the images and annotations together. Labels come from the simulator.

## Where to start

- [Refactoredv2](Refactoredv2/) contains the capture script and configuration described below.
- [Refactored](Refactored/) contains the earlier implementation, including additional logic for static objects.

## Run a capture

Use a dedicated [CARLA](https://carla.org/) 0.9.15 server on `localhost:2000`. The script clears existing actors and enables synchronous simulation. The supplied Conda environment records the original Linux setup.

**Back up previous captures first.** Starting the script clears the image, video and annotation directories under `out/`, even if the simulator connection fails.

```bash
cd Refactoredv2
conda env create -f environment.yml
conda activate conda-env
python BoundingBoxes_half.py
```

In [config.yaml](Refactoredv2/config.yaml), the default camera looks straight down from a height of 60 m. The run requests 30 vehicles at sunset and exports up to 100 frames. Adjust `camera.z`, `carla.weather` or `traffic.vehicles` to change the scene. Choose a valid `run.cam_index` for the loaded map.

## Output

Use the frame ID to match each RGB image with its annotations. The boxed image lets you check the projected boxes visually.

| Directory under `Refactoredv2/out/` | Contents |
| --- | --- |
| `images/rgb/` | Original RGB frames |
| `images/seg/` | Semantic segmentation images |
| `images/boxed/` | RGB previews with bounding boxes |
| `annotations_voc/` | Pascal VOC XML files containing class names and box coordinates |

## File guide

| File | Role |
| --- | --- |
| [BoundingBoxes_half.py](Refactoredv2/BoundingBoxes_half.py) | Runs the simulation, spawns traffic and selects frames for export. |
| [bbox_camera.py](Refactoredv2/bbox_camera.py) | Creates the RGB and segmentation cameras and receives their frames. |
| [bbox_detection.py](Refactoredv2/bbox_detection.py) | Projects 3D coordinates into the image and filters boxes using segmentation. |
| [bbox_labels.py](Refactoredv2/bbox_labels.py) | Writes the Pascal VOC annotations. |
| [bbox_config.py](Refactoredv2/bbox_config.py) | Loads settings, defines class names and prepares output folders. |
| [bbox_carla.py](Refactoredv2/bbox_carla.py) | Connects to CARLA, configures simulation timing and removes actors. |
| [timing.py](Refactoredv2/timing.py) | Provides a helper for timing functions. |
| [environment.yml](Refactoredv2/environment.yml) | Lists the Python and Conda dependencies. |
