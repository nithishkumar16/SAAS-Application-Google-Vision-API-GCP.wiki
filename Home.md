# CS 651: Web Systems, Fall 2024 
## Exercise using Software as a Service: Google Cloud Vision API
## Group 5 - Nithish Kumar Venkatesan, Sailesh Kumar Kishorekumar Lekha

## AI Image Label Detection
Application URL: https://saas-assignment-439507.uc.r.appspot.com/

How to create the application: https://nithishkumar16.github.io/SAAS-Application-Google-Vision-API-GCP/setup.html

## Overview:
This project utilizes the Google Cloud Vision API to analyze images uploaded by users and detect labels that describe the contents of the image. Built with Node.js, the application processes images through an intuitive web interface. After uploading, the images are analyzed by the Vision API, which returns labels such as objects, scenes, and more, along with confidence scores. The application is deployed on Google App Engine, ensuring automatic scalability, efficient request handling, and seamless integration with Google Cloud's AI services, making it highly reliable for cloud-based image analysis without needing persistent storage.


## Source code:
#### Server.js (Node.js + Express):

<div align="left">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/661de8a5-0eb8-489f-bb64-680029980162">
</div>

#### Form (index.html):
<div align="left">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/fbc117c2-3121-41ba-8e4f-3694baaf16ab">
</div>

#### Deploying app to google app engine (gcloud app deply):
<div align="left">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/4cbb0d19-2894-4ac5-bdc1-91b75bfc1212">
</div>

#### Google vision API:
<div align="left">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/878cb0cf-9b62-4d57-90f7-c510e834c808">
</div>

#### Displaying Google Vision API Detected Labels on form:
<div align="left">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/c2c27607-4fa0-4c36-8a13-46afbea64488">
</div>



## Output:

#### Form Display:
<div align="left">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/50fc2216-2031-4ac3-ac46-873db96561cd">
</div>


#### Form Output with Image preview:
<div align="left">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/09ab29d4-f70f-4a86-a1bd-9983d81cef39">
</div>
<div align="left">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/c75d7176-0bbb-4833-9e6d-6ddaf9dac416">
</div>



#### Google Cloud Platform (App Engine Dashboard):
<div align="left">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/70d5e034-be07-4bdb-bf8e-4914bd3b581c">
</div>

## Explanation of Code:
1.	Set up the Node.js project by creating a directory, initializing it, and installing the necessary dependencies for Express, Multer, and Google Cloud Vision API.
2.	Write the backend code to handle image uploads, process images with the Google Cloud Vision API, and return detected labels as a response.
3.	Create a frontend with an HTML form for image uploads and JavaScript to display the detected labels.
4.	Configure Google App Engine by creating an app.yaml file to specify the runtime and deployment settings.
5.	Deploy to Google App Engine using the Google Cloud SDK and access the live application via the provided URL.

## State of system: Fully Working





