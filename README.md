# Trashsorter 3000

Trashsorter 3000 is a browser-based garbage classification demo. It uses a webcam and an image-classification model hosted on Teachable Machine to identify items presented to the camera.

Created in collaboration with [Matthew Buzzetti](https://github.com/MatthewBuzzetti).

## Run locally

1. Make sure Python is installed.
2. From the project folder, start a local web server:

   ```powershell
   py -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000) in a browser.
4. Allow the page to use the webcam and present an item to the camera.

The page loads p5.js, ml5.js, and the trained model from external URLs, so an internet connection is required. Camera access may be blocked when the page is opened directly as a file; use `localhost` or another secure origin instead.

## How it works

- `index.html` loads the page libraries and the sketch.
- `sketch.js` captures webcam video and runs the image classifier. It displays predictions with confidence of at least 90%, then classifies again after five seconds.
- `style.css` styles the page and uses `backgroundimgcity.png` as its background.
- `p5.serialport.js` is included for serial communication.

## Serial communication

Serial communication is not configured yet: `portName` in `sketch.js` is empty, and the sketch does not currently send a classification to a device. Set the correct port and add the desired output mapping before using it with hardware.
