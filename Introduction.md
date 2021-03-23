# Welcome to the Object-Detection-using-Google-SAAS-CV-API wiki!

**IMAGE DETECTION-**

Image Detection is a computer technology that processes the image and detects objects in it. If you just need to locate the items in the image, for example, find out the number of objects in the image, you should use Image Detection.

**IMAGE CLASSIFICATION-**

It is a process of labeling objects in the image – sorting them by certain classes. For example, if we have a dataset of 10 images with 5 dogs and 5 cats, we can use the image classification technique to distinguish between cats and dogs. It is a more advanced version of Image Detection.

**IMAGE RECOGNITION-**

Image recognition is the ability of AI to detect the object, classify, and recognize it. The last step is close to the human level of image processing. The best example of image recognition solutions is face recognition in our smartphone. 

Goal- In this application user can retrieve photos from Facebook. The retrieved photos will be stored in the Google Datastore and by sending it through Google SaaS Computer Vision API, labels will be generated. And with the help of the Image recognition technique, we can identify the objects in an image.

**APPLICATION DESIGN**

1. From the Facebook app, the user can retrieve photos.
2. The retrieved photos without any URL will be directly stored in Google Datastore.
3. And the remaining photos will be sent to Google SaaS Computer Vision API and the resultant output will be stored in a data structure hash.
4. The hash will also be stored in Google Datastore.
5. The result page displays all the class labels and objects in the Image.

 
**INTERFACE MOCKUP-**

Facebook Login-

![login](https://user-images.githubusercontent.com/41795172/112119695-d756e800-8b7a-11eb-879a-8e9793bb00f1.png)

Retrieving User Photos-

![retrieve](https://user-images.githubusercontent.com/41795172/112119692-d756e800-8b7a-11eb-9f80-e9a1ab2c6371.png)

Output-

![output](https://user-images.githubusercontent.com/41795172/112119690-d6be5180-8b7a-11eb-8026-ea60d61d2364.png)