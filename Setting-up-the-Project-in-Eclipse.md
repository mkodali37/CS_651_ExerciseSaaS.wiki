Create a new project in Eclipse:

![](https://github.com/mkodali37/CS_651_ExerciseSaaS/blob/main/images/Create%20New%20project%20in%20eclipse.png)

![](https://github.com/mkodali37/CS_651_ExerciseSaaS/blob/main/images/Project%20Name%20and%20check%20Maven.PNG)


Setting up the Environment Variables: Provide authentication credentials to your application code by setting the environment variable "GOOGLE_APPLICATION_CREDENTIALS". "exer-saas-f87af75c5202.json" is the JSON file that gets downloaded when we create a key in google cloud console.

![](https://github.com/mkodali37/CS_651_ExerciseSaaS/blob/main/images/set%20Env%20variable.PNG)

After this, we need to add the required dependencies un the POM.xml file. 

Browse and Upload image: index.jsp file contains the required code when it gives us the option to browse the image and upload.

Blob Store services : It allows you to manage the creation and serving of large, immutable blobs to users.

Labels.jsp will give the final output after vision API performs its task and returns the labels for the uploaded image.

Finally, Deploy the project to Google App Engine:

![](https://github.com/mkodali37/CS_651_ExerciseSaaS/blob/main/images/Deploy%20to%20GAE.png)

 