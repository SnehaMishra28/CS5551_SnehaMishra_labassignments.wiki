Name: Sneha Mishra  
Class ID: 21  
Email: smccr@mail.umkc.edu  
Professor: YugYung Lee  
[MyGitHub](https://github.com/SnehaMishra28/CS5551_SnehaMishra_labassignments/wiki/CS5551_(11_1)_LabAssignment_lab%235) 

Technical Partner: Cameron L'Ecuyer  
Class ID: 17  
Email: cjlth5@mail.umkc.edu  
Professor: YugYung Lee  
[GitHub](https://github.com/camlecuyer/CS5551_11-1_LabAssignments/wiki/Lab-5) 

# Objective  
Create a client-server application using MEAN stack, which has Login and Registration Page with a Home page. 

# Features  
1.   Login page for the existing user and the registration page for new users.
1.   MongoDB collections related to our project which demonstrates create/update/delete operations.
1.   Use custom REST services for CRUD operation in MongoDB. 
1.   Use of useful node module related to our project.  

# Steps
## Step 1: Setup Node/Express Server.  
### In package.json file has all of the dependencies.
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab5/Documents/1.png) 

### server.js file will start express server, setup routes and export the server.
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab5/Documents/2.png) 

## Step 2: Setup MongoDB/Mongoose for database.  
Listen on port and console log a message to ensure you can see in the terminal when your server is up.
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab5/Documents/3.png) 


## Step 3: Build out front-end with AngularJS. 
app.js file is the main rendering module which will have dependencies on other view modules. 
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab5/Documents/4.png)  

signin.html
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab5/Documents/5.png)  

signup.html
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab5/Documents/6.png)  

auth.js
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab5/Documents/7.png)


# Results  
### Output 1:
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/LabAssignments/Lab5/Documents/8.png)  

# References 
1. http://jasonwatmore.com/post/2015/12/09/mean-stack-user-registration-and-login-example-tutorial
1. https://medium.com/@alibhatti99/how-to-make-a-front-end-application-using-the-mean-stack-535e1622860c