# Project-1 Proposal
## Why This application??
 Many times we are curious about the places our friends visited with this Application we can tell the Landmark in the user uploaded photos or photos from Facebook. The uploaded photo is stored in google cloud storage and then by using the Cloud Vision API we detect the landmark.

In the Application we Use Google cloud Database and the images from Facebook or uploaded using Google SaaS Computer Vision API


### Workflow:
1. User can upload photos from Facebook or from computer
2. Then it will check whether the image is present in the cloud database.if it is not present then it will send to the Google cloud.
3. Google Cloud Vision API will process that image and generate the labels of the landmark.
4. Result page displays the image along with the Landmark present in the image.
### UI Mockup
1. upload photos from a computer or Facebook.

![first screen](https://user-images.githubusercontent.com/41795172/113999050-839cfd80-980e-11eb-887d-e86c46c6bae0.jpg)

2. Displays the image with the name of the landmark.

![Second creen](https://user-images.githubusercontent.com/41795172/113999045-83046700-980e-11eb-8cee-610297147680.jpg)
