# Code Explanation and Deployment

## 1. Project Overview

Our application uses the Google Cloud Vision API to analyze uploaded images and display detected labels with confidence percentages.

The frontend uses HTML, CSS, and JavaScript, while the backend uses Node.js and Express. The application is hosted on Google App Engine.

## 2. Backend Implementation

The backend is written in `index.js` using Node.js and Express.

- **Express:** Handles HTTP requests and serves the website.
- **Multer:** Processes uploaded images and temporarily stores them in memory, with a 10 MB file size limit.
- **Google Cloud Vision:** Analyzes uploaded images using the `labelDetection()` method.

When a user uploads an image, the `/analyze` endpoint receives it and sends the image data to Google Cloud Vision. The API returns detected labels and confidence scores.

The backend converts those scores into percentages and sends the results to the frontend as JSON. It also handles errors if an upload or analysis fails.

## 3. Frontend Implementation

The frontend is contained in `public/index.html`.

Users can select an image, view a preview, and click **Analyze Image**.

JavaScript sends the image to the backend using `fetch()` and `FormData`. Once the analysis finishes, the webpage displays the detected labels and their confidence percentages.

CSS is used to create a simple, organized interface.

## 4. Google App Engine Deployment

The application was deployed using Google App Engine Standard Environment.

**Configuration:**
- Google Cloud Project: `lab-n3-3`
- Region: `us-west2`
- Runtime: Node.js 22

The `app.yaml` file specifies the Node.js runtime, while `package.json` defines the startup command as `node index.js`.

We enabled the Google Cloud Vision API and configured authentication using Google Cloud CLI.

The following commands were used for deployment:

```bash
gcloud config set project lab-n3-3
gcloud app create --project=lab-n3-3
gcloud app deploy --project=lab-n3-3
gcloud app browse --project=lab-n3-3
```

## 5. Testing and Results

We tested the application locally and after deployment to Google App Engine.

When uploading a photograph of a person wearing formal clothing, the application successfully identified labels such as Sleeve, Collar, Shoulder, and Formal wear.

The results confirmed that image uploading, backend processing, Google Cloud Vision integration, and frontend display were functioning correctly.

**Live Application:** https://lab-n3-3.wl.r.appspot.com/

**GitHub Repository:** https://github.com/nicoSavaides/cs651-exercise-saas