Name: Sneha Mishra  
Class ID: 21  
Email: smccr@mail.umkc.edu  
Professor: YugYung Lee  
[MyGitHub](https://github.com/SnehaMishra28/CS5551_SnehaMishra_labassignments/wiki/CS5551_(11_1)_LabAssignment_lab%233) 

Technical Partner: Cameron L'Ecuyer  
Class ID: 17  
Email: cjlth5@mail.umkc.edu  
Professor: YugYung Lee  
[GitHub](https://github.com/camlecuyer/CS5551_ICP_LEcuyer/wiki/ICP_Tutorial_3) 

# Objective  
### Create android application with the following features:  
1. Login and Registration Activities  
1. Home Activity  
1. Use any of Firebase cloud services like Real-time storage  
1. Use any of the smart phone hardware features like Camera  

# Features
1. Login Feature is implemented
1. Sign-up feature is implemented
1. Home Page is created
1. Storage of User Information in the Firebase Database is implemented
1. transitions from one activity to other


# Steps
## Step 1: Firebase Part  
### Create a Firebase Project 
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/firebaseRegister.png)
### Add new Project
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/firebaseProjectCreation.png)
### Update Project's Info
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/updateProjectInfo.png)
### Add Android App to this project
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/addingAndroidToFirebaseApp.png)


## Step 2: Android Part  
### Add Firebase Dependencies - App level as well as Project level
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/firebaseDependencies.png)
### Add the Google-Json services to the App
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/getGoogleJsonFile.png)
### Fetch the SHA-1 for the App
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/sha1.png)
### Update the Project with the App's SHA-1 data
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/addingAndroidToFirebaseApp.png)
### Code Snippet of Register Activity
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/registerActivity.png)

### Code Snippet of Login Activity
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/loginActivity.png)

### Code Snippet of Home Activity
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/homeActivity.png)


## Step 3:  
### Set-Up Sign In Method for the project
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/setUpSignInMethod.png)

![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/signMethodAuth.png)


### Update the Authentication Providers for the project
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/enableLoginProviders.png)

### Database of the Firebase project
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/addedUserList.png)


# Results  
### Output 1: Register User  
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/output1.png)

### Output 2: Home page of the App  
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/output4.png)

### Output 3: Updated Firebase registered User list
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab3/Documents/updatedDatabaseUserList.png)  

# References 
1. https://firebase.google.com/docs/auth/android/start/
1. https://www.youtube.com/watch?v=mv-NslL31sk