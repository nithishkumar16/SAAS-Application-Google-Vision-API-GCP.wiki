# CS 651: Web Systems, Fall 2024 
## Exercise using Software as a Service: Google Cloud Vision API
## Group 5 - Nithish Kumar Venkatesan, Sailesh Kumar Kishorekumar Lekha

## AI Image Label Detection: https://saas-assignment-439507.uc.r.appspot.com/

## Overview:
This project utilizes the Google Cloud Vision API to analyze images uploaded by users and detect labels that describe the contents of the image. Built with Node.js, the application processes images through an intuitive web interface. After uploading, the images are analyzed by the Vision API, which returns labels such as objects, scenes, and more, along with confidence scores. The application is deployed on Google App Engine, ensuring automatic scalability, efficient request handling, and seamless integration with Google Cloud's AI services, making it highly reliable for cloud-based image analysis without needing persistent storage.


## Source code:

•	Server.js (Node.js + Express):
•	Form (index.html):
•       Deploying app to google app engine (gcloud app deply):
•       Google vision API:
•       Google vision API:
•       Google vision API:
•       Google vision API:
•       Google vision API:


## Technology Stack:
1.	Google Vision API
	•	Official Documentation: [Google Vision API](https://cloud.google.com/vision/docs)
	•	API Key Setup: [Get Started with Vision API](https://cloud.google.com/vision/docs/setup)
2.	Facial Expression Detection (Face Detection)
	•	Documentation: [Google Vision API - Face Detection](https://cloud.google.com/vision/docs/detecting-faces)
3.	Label Detection (Text Detection for Product Info)
	•	Documentation: [Google Vision API - Text Detection (OCR)](https://cloud.google.com/vision/docs/ocr)
4.	Logo Detection
	•	Documentation: [Google Vision API - Logo Detection](https://cloud.google.com/vision/docs/detecting-logos)
5.	Google Cloud Firestore/Datastore
	•	Firestore Documentation: [Google Firestore Documentation](https://cloud.google.com/firestore/docs)
6.	React (Frontend)
7.	Google Cloud Platform: Service (PaaS) to deploy the backend and frontend, ensuring scalability and easy cloud management.
	•	Google Cloud Run: [Cloud Run Documentation](https://cloud.google.com/run/docs)
	•	Google App Engine (GAE): [GAE Documentation](https://cloud.google.com/appengine/docs)
By using these technologies, we can seamlessly integrate the Google Vision API for behavior analytics, deploy your solution on the cloud, and provide real-time insights on customer behavior.

## Output: 
The output of SmartLens AI 2.0 will provide real-time insights by analyzing customer photos using the Google Vision API. It detects facial expressions (joy, anger, surprise) to assess customer emotions, extracts text from product labels for product interaction insights and identifies brand logos for brand visibility metrics. These results are stored in Firestore or Datastore, enabling retailers to analyze customer behavior, optimize product placements, and improve marketing strategies based on real-time data.

## Interface: 
Login with Facebook:
<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/acecc139-2346-4745-b5f4-cb73e2fc6318">
</div>

User Interface for importing image from Facebook and output of application:
<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/a3c23d31-b994-496e-ad42-6d58525e3be6">
</div>

## Working UML:  
<div align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/aa369789-4bda-4101-acda-2b102d9c7935">
</div>









