<html>
<body>
<!--StartFragment--><h1><span>Application Demonstration</span></h1><h2><span>Google Cloud Vision Image Analyzer</span></h2><p><span>This page demonstrates the image labeling functionality of our application deployed on Google App Engine.</span></p><h3><span>1. Before Image Analysis</span></h3><p><span>The user opens the application and is presented with a webpage containing an image upload field and an "Analyze Image" button.</span></p><p><span>The user can select an image from their computer, and the application displays a preview of the selected image.</span></p><p><strong><span>Screenshot 1: Application before image analysis</span></strong></p><p><span><img width="1520" height="726" alt="image" src="https://github.com/user-attachments/assets/6fe8e280-9594-4f13-aba8-a8b497ebf924" /></span></p><h3><span>2. After Image Analysis</span></h3><p><span>After clicking "Analyze Image," the uploaded image is sent to our Node.js and Express backend, which uses the Google Cloud Vision API to identify image features.</span></p><p><span>The application then displays a list of detected labels and confidence percentages.</span></p><p><strong><span>Screenshot 2: Application after image analysis</span></strong></p><p><span><img width="1009" height="931" alt="image" src="https://github.com/user-attachments/assets/6bb73c48-4211-45ff-8ae2-b731ba266f55" /></span></p><h3><span>3. Example Results</span></h3><p><span>When testing the application with a photograph of a person wearing formal clothing, Google Cloud Vision returned the following labels:</span></p>

| Detected Label | Confidence |
|---|---|
| Sleeve | 99% |
| Collar | 98% |
| Shoulder | 97% |
| Formal wear | 97% |
| Button | 97% |
| Trousers | 96% |


<p><span>These results demonstrate that our application successfully communicates with the Google Cloud Vision API and displays its image labeling results.</span></p><p><strong><span>Live Application:</span></strong><span> </span><a href="https://lab-n3-3.wl.r.appspot.com/"><span>https://lab-n3-3.wl.r.appspot.com/</span></a></p><!--EndFragment-->
</body>
</html>