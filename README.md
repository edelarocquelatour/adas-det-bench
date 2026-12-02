# Object Detection Model Comparison for ADAS

> 🚧 **Work in progress.** The benchmark pipeline is not implemented yet: the commands and results table below describe the target, not the current state. See [Progress](#progress).

This project aims to compare YOLOv8, RF-DETR and SAM2 for object detection (pedestrians, vehicles) in an ADAS context, with optimization for an edge device (Raspberry Pi 4 or Jetson Nano). Data comes from KITTI and from synthetic sequences generated with the CARLA simulator.

## Progress
- [x] Synthetic data generation with CARLA (`src/carlaset.py`): ego vehicle on autopilot with an RGB camera, a semantic segmentation camera (CityScapes palette) and collision, lane invasion and obstacle sensors
- [ ] KITTI / CARLA preprocessing (`src/preprocessing.py`)
- [ ] YOLOv8, RF-DETR, SAM2 inference (`src/inference.py`)
- [ ] Evaluation: mAP, latency, memory (`src/evaluate.py`)
- [ ] Edge optimization: ONNX export, INT8 quantization (`src/optimize.py`)
- [ ] Inference on Raspberry Pi / Jetson (`setup_edge.md`)
- [ ] Results visualization and demo (`src/visualize.py`)

## CARLA data generation (available)
![RGB camera (left) and CityScapes semantic segmentation (right) in CARLA](docs/demo/carla_rgb_seg.gif)

*Left: the ego vehicle's RGB camera. Right: the semantic segmentation camera at the same instant (CityScapes palette).*

With a CARLA server running on `localhost:2000` (see [Downloads](#downloads)):
```bash
python src/carlaset.py
```
RGB frames are written to `tutorial/output/` and segmentation masks to `tutorial/new_sem_output/`. These folders are not version-controlled (several GB): run the script to generate your own sequences.

## Downloads
### 1. CARLA simulator (required for `carlaset.py`)
1. Download a packaged release (Windows `.zip` or Linux `.tar.gz`, ~20 GB once extracted) from the [CARLA releases page](https://github.com/carla-simulator/carla/releases), for example 0.9.15.
2. Extract the archive, then start the server:
   - Windows: `CarlaUE4.exe`
   - Linux: `./CarlaUE4.sh`
3. Install the Python client **matching the server version**:
   ```bash
   pip install carla==0.9.15
   ```
   If no wheel exists for your Python version, install the one shipped in the archive: `pip install PythonAPI/carla/dist/carla-*.whl`.

Requirements: a dedicated GPU with at least 6 GB of VRAM is recommended.

### 2. KITTI dataset (for upcoming steps)
1. Create an account on the [KITTI website](https://www.cvlibs.net/datasets/kitti/eval_object.php?obj_benchmark=2d) (free registration, non-commercial use).
2. Download from the *2D Object Detection* page:
   - `data_object_image_2.zip`: left color images (~12 GB)
   - `data_object_label_2.zip`: annotations (~5 MB)
3. Extract into `data/raw/kitti/`:
   ```
   data/raw/kitti/
   ├── training/image_2/   training/label_2/
   └── testing/image_2/
   ```

### 3. Model weights (for upcoming steps)
| Model   | Installation | Weights |
|---------|--------------|---------|
| YOLOv8  | `pip install ultralytics` | Downloaded automatically on the first call to `YOLO("yolov8n.pt")` |
| RF-DETR | `pip install rfdetr` | Downloaded automatically when `RFDETRBase()` is first instantiated |
| SAM2    | `git clone https://github.com/facebookresearch/sam2 && cd sam2 && pip install -e .` | `cd checkpoints && ./download_ckpts.sh` (or via Hugging Face: `facebook/sam2-hiera-tiny`) |

## Planned usage
These scripts are not implemented yet:
- Preprocessing: `python src/preprocessing.py --dataset kitti`
- Inference: `python src/inference.py --model yolo --input data/raw/sample.jpg`
- Edge inference: `python src/edge_inference.py --model yolo --camera usb`
- Evaluation: `python src/evaluate.py --models all`

## Results
Coming soon. The table will be filled with real measurements once evaluation is implemented.

| Model    | mAP@0.5 | Inference time (ms) | Memory (MB) | FPS (Edge) |
|----------|---------|---------------------|-------------|------------|
| YOLOv8n  | —       | —                   | —           | —          |
| RF-DETR  | —       | —                   | —           | —          |
| SAM2     | —       | —                   | —           | —          |

## License
MIT
