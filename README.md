# Trashsorter 3000

Trashsorter 3000 is a browser-based garbage classification demo. It uses a webcam and an image-classification model hosted on Teachable Machine to identify items presented to the camera.

Created in collaboration with [Matthew Buzzetti](https://github.com/MatthewBuzzetti).

## Project overview

Trashsorter 3000 gives users a simple, visual demonstration of how machine learning can help sort waste. By holding an item in front of a webcam, a visitor can see the trained model classify it and receive a prediction in the browser. It is intended as an accessible introductory tool for classrooms, demonstrations, makerspaces, and anyone interested in exploring computer vision and recycling-related concepts.

The project's main value is that it makes image classification tangible: visitors do not need to train or configure a model themselves, and the result appears alongside a live webcam view. The project could also serve as a starting point for a more complete recycling assistant or a physical sorting system.

## Purpose and context

Trashsorter 3000 was created as a collaborative exercise in building a small, end-to-end AI application with p5.js, ml5.js, and Google's Teachable Machine. It demonstrates how a custom-trained image model can be connected to a webcam, presented through a user-friendly page, and used to provide real-time feedback.

The project also explores a possible future connection to hardware through the included p5.serialport library. Serial support is currently only a framework for that idea: no serial port is configured and the sketch does not send classification results to a physical device.

## Other details

- The browser title, page content, and visual style give the demo a playful "city sanitation" theme.
- The model is hosted externally, so internet access is required to load the model and libraries.
- A prediction is shown only when the model is at least 90% confident; otherwise, the current result is left unchanged.
- When a result is returned, the sketch waits five seconds before requesting another classification.
- Webcam access works best when the page is served through `localhost` or another secure origin. Opening `index.html` directly as a file may prevent camera access.
- The project is most useful as a learning and demonstration prototype; local recycling rules vary, and model predictions should not be treated as authoritative waste-sorting instructions.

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
