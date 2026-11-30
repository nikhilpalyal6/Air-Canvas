# Air Canvas with YOLO11-Pose

An interactive, webcam-based air-drawing project built in a Jupyter/Google Colab notebook. It fine-tunes an Ultralytics YOLO11 pose model to detect 21 hand keypoints, then uses fingertip gestures to draw on a virtual canvas. An optional 45-second bubble-pop game uses the same hand tracking.

## Features

- Fine-tunes and validates `yolo11n-pose.pt` on Ultralytics' `hand-keypoints.yaml` dataset.
- Tracks a hand's 21 keypoints from webcam frames.
- Draws in the air with the index finger, with selectable colors and a clear action.
- Includes an optional bubble-pop game controlled by the index fingertip.

## Requirements

- Python 3.10 or newer (the notebook was developed with Python 3.12).
- Jupyter Notebook or Google Colab. The webcam implementation uses `google.colab.output.eval_js`, so the application cells currently require Google Colab.
- A webcam and a browser that can grant camera access.
- For training, an NVIDIA GPU with a compatible CUDA/PyTorch setup is recommended. CPU inference may be slow.

The notebook installs Ultralytics in its first code cell. Other imports include OpenCV, NumPy, PyTorch, and IPython; Colab supplies the `google.colab` module.

## Getting started

1. Open `air_canvas.ipynb` in Google Colab (or a local Jupyter environment for model training only).
2. Run the setup and training cells in order. Training downloads the pretrained YOLO11 pose weights and the hand-keypoints dataset, then saves the fine-tuned weights under `air_canvas/hand_pose/weights/best.pt`.
3. Run the application setup cells to start the air-drawing canvas. Allow webcam access when prompted and use the on-screen stop button or interrupt the cell to finish.
4. Optionally run the final section for the 45-second bubble-pop game.

The notebook expects the trained `best.pt` weights from the training section. If you already have compatible trained weights, update the model-loading cell to point to them.

## Controls

- Move the index fingertip to draw.
- Use the on-screen color toolbar to select a color or clear the canvas.
- In the optional game, touch bubbles with the index fingertip to pop them.

## Notes

- Training and first-time model/dataset downloads can take time and require internet access.
- Webcam frames are passed between the browser and notebook runtime for processing. Use a trusted runtime and review the notebook code before granting camera permission.
- Dataset, training outputs, downloaded weights, and notebook outputs are not required to run from source and should not be committed.
- This repository does not yet declare a license. Add a `LICENSE` file before presenting the project as open source; without one, others do not receive permission to reuse it by default.

## Project file

- `air_canvas.ipynb` — model training, evaluation, air drawing, and the optional bubble-pop game.
