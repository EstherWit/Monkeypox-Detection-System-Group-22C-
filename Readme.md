# Monkey Pox Detector

An Android app that looks at a photo of a skin lesion and says whether it resembles monkeypox (mpox). It was built by Group 22C as our final-year project in Information Technology at the University of Energy and Natural Resources (UENR), Ghana.

The app is for learning and early screening support only. It does not diagnose anything. If you think you have mpox, see a health worker.

## What it does

1. You pick a photo from your gallery or take one with the camera.
2. The app runs the photo through a TensorFlow Lite model stored on the phone. The result is one of three labels: **Monkey Pox**, **Not Monkey Pox** or **Wrong Image**.
3. The result is saved in **Saved Reports** with the photo, the date and the time.
4. The app then asks the DeepSeek API for a short plain-language explanation of the result, the common symptoms, how it spreads and when to seek medical help.

The classification itself works offline. The explanation needs an internet connection. Only the predicted label is sent to DeepSeek.

## How the classifier works

- The photo is resized to the model's input size and its pixel values are scaled to the 0 to 1 range.
- The model returns one score for each of the three labels, and the app shows the highest one.
- The model file is `app/src/main/assets/Monkeypoxmodel.tflite` (about 2 MB) and the labels are in `labels.txt` next to it.

## Built with

- Kotlin, Android Studio, minimum Android version 7.0 (API 24)
- TensorFlow Lite 2.17 for the on-device model
- OkHttp for the calls to the DeepSeek API
- Gson for saving reports on the device

## Running the project

1. Clone the repository and open it in Android Studio.
2. Let Gradle sync.
3. Add your own DeepSeek API key: [add: the exact place the key goes once it is set up, and do not commit the key itself]
4. Run the app on a phone or an emulator.

