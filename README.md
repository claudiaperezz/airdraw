# AirDraw

Draw in the air with your hand and see the line appear on the video. The app starts locked: to unlock it, you show a sequence of fingers to the webcam and then a square.

![Python](https://img.shields.io/badge/Python-3.9%20to%203.12-3776AB?logo=python&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-computer%20vision-5C3EE8?logo=opencv) ![MediaPipe](https://img.shields.io/badge/MediaPipe-hand%20landmarks-0097A7)

![The app is unlocked with finger signs and a square, and then a hand draws a red line in the air](docs/airdraw.gif)

## What happens when you run it

1. **Calibration.** The program studies photos of a chessboard to estimate the properties of the camera lens.
2. **Finger code.** Show 3, 2, 1 and 5 fingers, in that order, holding each one for about a second. A wrong number starts the sequence again.
3. **Square.** Hold up something square, on paper or on your phone. It has to be recognised in 8 frames in a row.
4. **Drawing.** Move your hand, and a red line follows its highest point.

Press `q` to quit.

## How it works

```mermaid
flowchart LR
    A[Chessboard photos] --> B[Camera calibration]
    B --> D[Finger code]
    C[Webcam] --> D
    D --> E[Square check]
    E --> F[Skin segmentation]
    F --> G[Kalman filter]
    G --> H[Line on the video]
```

| Step | Technique | File |
|---|---|---|
| Calibrate the camera | Chessboard corners refined to subpixel accuracy, then `cv2.calibrateCamera` | [`calibration.py`](src/calibration.py) |
| Count fingers | MediaPipe hand landmarks: a finger is up when its tip is above its middle joint | [`seguridad.py`](src/seguridad.py) |
| Recognise the square | Canny edges, then contours with four corners and similar sides | [`seguridad.py`](src/seguridad.py) |
| Find the hand | Skin colour in the YCrCb space, cleaned with blur, erosion and dilation | [`tracker.py`](src/tracker.py) |
| Smooth the line | Kalman filter that follows position and speed, and keeps predicting if the hand is lost | [`tracker_kalman.py`](src/tracker_kalman.py) |
| Put it all together | Main loop, change of mode and frames per second on screen | [`main.py`](src/main.py) |

With the photos in this repository, the calibration finds the chessboard in 8 of 15 images and reaches a reprojection error of 0.67 pixels.

## Run it

You need a webcam and Python 3.9 to 3.12.

```bash
git clone https://github.com/claudiaperezz/airdraw.git
cd airdraw
pip install mediapipe==0.10.21 opencv-python imageio colorama
python src/main.py
```

Keep that MediaPipe version: the latest release no longer includes the hand module that this code uses.

- To check only the camera, run `python src/test.py`.
- To calibrate your own camera, replace the photos in `data/calibration_chess/` and run `python src/calibration.py`. The board needs 7 × 7 inner corners.
- To change the finger code, edit `SECUENCIA` in `src/seguridad.py`.

## What is in the repository

| Path | Content |
|---|---|
| `src/` | The code |
| `data/calibration_chess/` | Chessboard photos |
| `data/calibrated/` | Calibration result |
| `data/demo/` | Demo videos, screenshots and slides |
| `diagrama_bloques.drawio` | Block diagram |
| `informe_vision.pdf` | Project report, in Spanish |

## Limits and next steps

- The hand is found by skin colour, so it works best with even light and a plain background. Other objects of a similar colour can confuse it.
- The calibration is calculated and shown, but the live video is not yet corrected with it.
- The finger code is a demonstration of visual unlocking, not real security.
- Next, we would like to add gestures to change colour or erase, and a model that recognises what has been drawn.

## About

Final project for the Computer Vision course, by a team of two, in the degree in Mathematical Engineering and Artificial Intelligence at Comillas ICAI.
