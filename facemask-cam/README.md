# facemask-cam

**A phone camera that shows a mask or a drawn character instead of your face.**

![The drawn character at rest, turning and smiling](images/facemask-cam.png)

## What is facemask-cam?

For videos and calls without showing your face. The phone is only the camera, and the PC does all the work.

**Made with:** Python, MediaPipe, OBS

## Features

- The mask or character follows your head, eyes and mouth
- Works as a normal webcam in other programs
- Character mode for OBS sends no camera picture
- If the face is lost, the picture is hidden, not shown
- No app needed on the phone

## How to use it

1. Connect the phone by USB.
2. Start the mask camera:

   ```bash
   ./run_usb.sh --preview
   ```
3. Or the drawn character:

   ```bash
   ./run_char2d.sh
   ```
4. Choose **FaceMaskCam** as the camera, or add the page in OBS.

---

[← All tools](../README.md)
