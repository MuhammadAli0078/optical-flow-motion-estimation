# Optical flow and motion estimation

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MuhammadAli0078/optical-flow-motion-estimation/blob/main/optical_flow_motion_estimation.ipynb)

Takes two consecutive frames from a video and measures how things moved between them, using several classic methods. Template matching, a least-squares Lucas-Kanade solver and Horn-Schunck are written out step by step. OpenCV's own Lucas-Kanade and Farneback functions run on the same frames for comparison.

![Dense motion vectors from Farneback optical flow](images/dense_motion_vectors.png)

## Methods and results

The test video is a short corridor clip (368 x 496 pixels, 30 frames per second). Results are for frames 30 and 31.

| Method | Written by hand | Result |
|---|---|---|
| Template matching, SSD and SAD | Yes | Both find a shift of (2, 0) pixels |
| Frame differencing | No | 1.66% of pixels changed |
| Lucas-Kanade on one 11 x 11 window | Yes | (0.7, -0.4) pixels at full resolution |
| Pyramidal Lucas-Kanade | No | 124 corners tracked, 7 moved more than 1.5 pixels |
| Farneback dense flow | No | Mean 1.39 pixels, maximum 25.6 |
| Horn-Schunck dense flow | Yes | Flow fields for three smoothness values (1, 10, 50) |

![Horn-Schunck result](images/horn_schunck.png)

## The aperture problem

One section picks a window on a straight edge and compares the motion from the dense flow with what the window alone can measure. In this run the edge moved about 1 pixel along its own direction (in the quarter-size image the notebook uses here). The window saw almost none of it, because a straight edge sliding along itself looks the same before and after.

![Aperture problem](images/aperture_problem.png)

## Run it

The video is not included. Put your own clip next to the notebook as `cvvideo.mp4`, or upload one when Colab asks.

```bash
pip install -r requirements.txt
jupyter notebook optical_flow_motion_estimation.ipynb
```

## Limits

The template box sits mostly on blank wall, where many positions match about equally well, so the (2, 0) shift is a weak estimate. For a new video, move the box by changing `TX`, `TY`, `TW` and `TH`.
