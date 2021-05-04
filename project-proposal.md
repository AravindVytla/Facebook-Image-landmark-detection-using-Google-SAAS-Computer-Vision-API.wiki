# Project-1 Proposal
## Why This application??
 Its just a fun app Many times we are curious about what atmosphere suits best with the existing picture, with this Application we can suggest the atmospheric picture with respect to the user uploaded photos or photos from Facebook. The uploaded photo is stored in google cloud storage and then by using the Cloud Vision API we can Detect image properties.

In the Application we Use Google cloud Database and the images from Facebook or uploaded using Google SaaS Computer Vision API


### Workflow:
1. User can upload photos from Facebook or from computer
2. Then it will check whether the image is present in the cloud database. if it is not present then it will send to the Google cloud.
3. Google Cloud Vision API will process that image and generate image properties(dominant colour).
4. Result page displays the image with another suitable atmospheric image (depends on dominant colour).

### UI Mockup
1. upload photos from a computer or Facebook.

![first screen](https://user-images.githubusercontent.com/41795172/113999050-839cfd80-980e-11eb-887d-e86c46c6bae0.jpg)

2. Displays the image with another suitable atmospheric image (depends on dominant colour).

![Second creen](https://user-images.githubusercontent.com/41795172/113999045-83046700-980e-11eb-8cee-610297147680.jpg)
