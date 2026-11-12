
# Application Demonstration

## Google Cloud Vision Image Analyzer

This page demonstrates the image labeling functionality of our application deployed on Google App Engine.

### 1. Before Image Analysis

The user opens the application and is presented with a webpage containing an image upload field and an "Analyze Image" button.

The user can select an image from their computer, and the application displays a preview of the selected image.

**Screenshot 1: Application before image analysis**

![Before image analysis](https://github.com/user-attachments/assets/44faf098-2552-4e4f-a581-38cde60bfc6d)

### 2. After Image Analysis

After clicking "Analyze Image," the uploaded image is sent to our Node.js and Express backend, which uses the Google Cloud Vision API to identify image features.

The application then displays a list of detected labels and confidence percentages.

**Screenshot 2: Application after image analysis**

<img width="1009" height="933" alt="image" src="https://github.com/user-attachments/assets/3bcc9666-c7c4-4aa5-9d7f-b2817cda37fc" />

### 3. Example Results

When testing the application with a photograph of a person wearing formal clothing, Google Cloud Vision returned the following labels:

| Detected Label | Confidence |
|---|---|
| Sleeve | 99% |
| Collar | 98% |
| Shoulder | 97% |
| Formal wear | 97% |
| Button | 97% |
| Trousers | 96% |

These results demonstrate that our application successfully communicates with the Google Cloud Vision API and displays its image labeling results.

**Live Application:** https://lab-n3-3.wl.r.appspot.com/
