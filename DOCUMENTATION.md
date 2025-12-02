# Section 1 — Execution Instructions

This section documents how to download, unzip, open, and run the Android application from the Canvas project submission.

---

## Screenshot 1.1 — Canvas Zip Upload (Project 2 Submission)
This screenshot shows my Android project ZIP file uploaded to Canvas.

![Canvas Upload](https://github.com/niazanas8/sidewalk-detection-android/blob/main/images/CANVAS%20UPLOAD.png)

---

## Screenshot 1.2 — Unzipped “temp” Folder Directory
After downloading the ZIP from Canvas, I unzipped it into a folder named **temp**.
The directory structure of the Android Studio project is shown below.

![Temp Directory](https://github.com/niazanas8/sidewalk-detection-android/blob/main/images/TEMP%20FOLDER%20UNZIPPED.png)

---

## Screenshot 1.3 — Opening the Project in Android Studio
Steps:
1. Open Android Studio
2. Click **Open Existing Project**
3. Select the **temp** folder
4. Allow Gradle to sync

![Android Studio Open](https://github.com/niazanas8/sidewalk-detection-android/blob/main/images/Android%20Studio%20open.png)

---

## Screenshot 1.4 — Running the Application
Steps to run:
1. Click **Run ▶**
2. Select emulator or device
3. Grant camera and storage permissions
4. Capture or load image
5. App displays object detection, OCR text, and narration

![App Running](https://github.com/niazanas8/sidewalk-detection-android/blob/main/images/RUNNING%201.png)
![App Running](https://github.com/niazanas8/sidewalk-detection-android/blob/main/images/RUNNING%202.png)
![App Running](https://github.com/niazanas8/sidewalk-detection-android/blob/main/images/RUNNING%203.png)
![App Running](https://github.com/niazanas8/sidewalk-detection-android/blob/main/images/RUNNING%204.png)


# Section 2 — Code Description

This section describes the structure of the Android project and explains the purpose of each major file.  
The project follows standard Android Studio organization, with core logic inside the package  
`com.cs663.visionassist`.

---

## 📁 **1. Java Source Code (`com.cs663.visionassist`)**

### **MainActivity.java**
- Entry point of the application.
- Handles the UI buttons (“Capture”, “Play Again”, “Retake Photo”).
- Manages camera input and routes images to the `ObjectDetector` and `OCRProcessor`.
- Displays real-time detection overlays and text narration.

### **ObjectDetector.java**
- Loads and runs the **EfficientDet-Lite0 TFLite model**.
- Performs object detection inference on bitmap images.
- Returns bounding boxes, class labels, and confidence scores.

### **OCRProcessor.java**
- Uses Google ML Kit Text Recognition.
- Extracts text from images (street names, signs, speed limits, etc.).
- Passes recognized text to the `NarrationGenerator`.

### **ImageProcessor.java**
- Handles image pre-processing: scaling, rotation, bitmap conversion.
- Ensures images match the input size expected by the TFLite model.

### **Detection.java**
- Data model for holding detection results (bounding box, score, label).
- Used internally by the detection pipeline.

### **ProcessingResult.java**
- Combines object detection + OCR text results.
- Bundles them for display in `ResultsActivity`.

### **ResultsActivity.java**
- Displays the UI screen after detection completes.
- Shows bounding boxes over the input image, OCR text, and narration summary.

### **NarrationGenerator.java**
- Converts detection results into short, accessible English messages.
- Examples:
  - “Stop sign ahead.”
  - “Bench on left.”
  - “Speed limit is 35.”
- Ensures narration is ≤ 10–12 words as required.

### **GeminiHelper.java**
- Integrates Google Gemini API for enhanced narration.
- Builds prompts, handles API calls, parses responses.
- Falls back to local narration if Gemini API key is missing.

### **SpatialAnalyzer.java**
- Determines whether an object is on the left, right, or front.
- Used by the `NarrationGenerator` for directional descriptions.

---

## 📁 **2. Assets (`app/src/main/assets/`)**

### **efficientdet_lite0.tflite**
- TensorFlow Lite object detection model used by the app.
- Detects common sidewalk features: stop signs, benches, poles, speed limit signs, people, etc.

### **labels.txt**
- Contains the label map for the model (class names in order).
- Used to convert detection results from index → text.

---

## 📁 **3. XML Layout Files (`app/src/main/res/layout/`)**

### **activity_main.xml**
- Layout for the camera screen.
- Contains:
  - Camera preview
  - Capture and Gallery buttons
  - Progress indicator

### **activity_results.xml**
- Layout for the results screen.
- Shows:
  - Input image
  - Bounding boxes
  - OCR text output
  - Narration text
  - “Play Again” / “Retake Photo” buttons

---

## 📁 **4. Drawable Resources (`res/drawable/`)**
- Icons and graphic resources (e.g., app launcher icon).

---

## 📁 **5. Values Resources (`res/values/`)**

### **colors.xml**
- Defines theme colors (primary purple button color, backgrounds, etc.)

### **strings.xml**
- App text strings.

### **themes.xml**
- App Material theme styles (light/dark).

---

## 📁 **6. Gradle Scripts**

### **build.gradle (Module: app)**
- Includes dependencies:
  - ML Kit Text Recognition
  - TensorFlow Lite Support
  - CameraX
  - Retrofit/OkHttp for Gemini API

### **build.gradle (Project)**
- Configures project-wide build settings.

### **settings.gradle**
- Registers the `app` module for Gradle builds.

### **gradle-wrapper.properties**
- Defines Gradle version.

---

## 📁 **7. Android Manifest (`AndroidManifest.xml`)**
- Declares permissions:
  - Camera  
  - Internet  
  - Storage  
- Defines app activities (`MainActivity`, `ResultsActivity`).

---

# Summary

The code follows a modular architecture:

- **MainActivity** handles input.  
- **ObjectDetector + OCRProcessor** perform inference.  
- **ProcessingResult** unifies outputs.  
- **ResultsActivity** displays results.  
- **NarrationGenerator + GeminiHelper** create spoken feedback.  
- **EfficientDet-Lite0 + ML Kit** provide detection and OCR.

This structure makes the system maintainable, testable, and optimized for real-time performance on mobile devices.



# Section 3 — Testing

This section demonstrates the Android application running on an emulator/device.  
Screenshots show the starting interface, image selection/capture, and the resulting detection/OCR/narration output.

---

## Section 3.1 — Starting the Application

### Screenshot 3.1a — App Icon and Launch Screen

The following screenshot shows the application successfully launched on a Pixel 6 emulator:

**FIGURE 3.1a:**  
![Launch Screen](https://github.com/niazanas8/sidewalk-detection-android/blob/main/images/RUNNING%201.png)



---

## Section 3.2 — Using the Application

The user may either (1) capture an image with the camera or (2) select an image from the gallery.  
The screenshots below show typical usage.

---

### Screenshot 3.2a — Active Image Loaded into App

The user has selected or captured an image.  
This screenshot shows the image inside the app before detection is finalized.

**FIGURE 3.2a:**  
![Active Image](https://github.com/niazanas8/sidewalk-detection-android/blob/main/images/images%20inside%20.png)



---

### Screenshot 3.2b — Detection + OCR + Narration Output

The app performs:

- EfficientDet-Lite0 object detection  
- ML Kit OCR text extraction  
- Narration generation (local or Gemini-based)

The screenshot below shows bounding boxes, OCR overlays, and a generated narration message.

**FIGURE 3.2b:**  
![Results Output](https://github.com/niazanas8/sidewalk-detection-android/blob/main/images/RUNNING%203.png)



---

# Summary of App Behavior During Testing

- The app successfully loads and processes images.  
- TFLite model inference runs smoothly on-device.  
- OCR extracts text accurately for street signs and instructions.  
- Narration generator provides clear, concise guidance.  
- Emulator/device performance is stable and real-time.  


# Section 4 — Comments

Overall, the application performs reliably across a wide variety of sidewalk scenarios.  
Below are comments regarding system performance and known limitations:

- OCR accuracy is very strong on clear, high-contrast text (STOP, WALK, SPEED LIMIT signs) but may misread stylized fonts or blurred text.
- Object detection works well for common sidewalk objects (signs, benches, hydrants, bikes, people).  
- Narration is consistently clear and under 12 words as required.
- Running on emulator is slightly slower than a real device, but still functional.
- Occasional false positives can occur in highly cluttered images.
- If internet/Gemini API is not available, narration gracefully falls back to local generation.
- Camera image brightness can affect OCR; using Gallery images improves stability.

There are no critical bugs preventing normal operation.  
The application meets all functional requirements of the project.


# Section 5 — YouTube URL

https://youtu.be/MVTOBppKHaY?si=EnxOnzMi5M5k6SES


