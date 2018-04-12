Name: Sneha Mishra  
Class ID: 21  
Email: smccr@mail.umkc.edu  
Professor: YugYung Lee  
[MyGitHub](https://github.com/SnehaMishra28/CS5551_SnehaMishra_labassignments/wiki/CS5551_(11_1)_LabAssignment_lab%236) 

Technical Partner: Cameron L'Ecuyer  
Class ID: 17  
Email: cjlth5@mail.umkc.edu  
Professor: YugYung Lee  
[GitHub](https://github.com/camlecuyer/CS5551_11-1_LabAssignments/wiki/Lab-6) 

# Objective: Deploy our course project on public cloud platforms like Heroku.  
* Our project is called Smart Shopping, and is basically an android project. Thus deployment is not possible. 
* I will explain the different features of our App. Also, a YouTube link is provided with the video of running the app in an Android Studio emulator.

# Features
1.   The Smart Shop Android App is designed to help user shop for furnitures online.  
1.   The App provides user to register to the App (we use Firebase Authentication).  
1.   The App allows user to login via Twitter account or registered email account. 
1.   Once the user logs in, the user has the option to use Image recognition for shopping
1.   Image recognition, helps user to select image from the gallery to click image at runtime.
1.   We analyze the selected image using Google Vision APIs.
1.   The user has option to use the image analysis for shopping or skip right to the shopping activity.
1.   The shopping activity allows user to search for a particular product.
1.   The user can use AR (Augmented Reality) to see the selected product in different colors or 3-D view.   

* Source code is available [here](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/tree/master/Project/Increment3/Source/SmartShopping_ShopAnalysisCrashes)  
* YouTube Video for the working App is [here](https://www.youtube.com/watch?v=cuIv47Eokms)

# Steps
## Step 1: Login/ Register User
### We use Firebase for creating Users as well authenticating existing users.  
### Code for log-in Users is:  
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/Login1.png)

![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/Login2.png)

### Code for registering Users is:  
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/Register1.png)

![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/Register2.png)

## Step 2: Image selection for analysis
### Code for selecting image is:  
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/Image1.png) 

![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/Image2.png) 

## Step 3: Image analysis
### We use Google Vision for the image analysis. Google Vision provides list of types of annotation to perform on the image, we will focus mainly on the label detection (related to the image properties). 
### Code for image analysis is:  
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/Image3.png) 

![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/Image4.png) 

# Results  
### Output 1: Login Page 
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/OutputLogin.png) 

### Output 2: Twitter Login Page 
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/OutputTwitterLogin.png) 

### Output 3: Register Page  
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/OutputRegister.png)

### Output 4: Image Analysis Home Page 
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/OutputImagePage.png) 

### Output 5: Image Analysis Result 
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/OutputImageAnalysis.png)
 

### Output 6: Firebase Sign-in Method 
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/OutputFirebaseSigninMethod.png) 

### Output 7: Firebase Updated User List
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/Project/Increment3/Documents/OutputFirebaseUserList.png)  

# References 
1. https://cloud.google.com/vision/docs/
1. https://stackoverflow.com/questions/35476182/updating-google-play-services-in-emulator
1. https://stackoverflow.com/questions/45500934/error-fix-the-version-conflict-google-services-plugin
1. https://groups.google.com/forum/#!topic/Android-ndk/vfMfld5FY7A
1. https://developer.android.com/studio/build/gradle-plugin-3-0-0-migration.html?utm_source=android-studio#annotationProcessor_config