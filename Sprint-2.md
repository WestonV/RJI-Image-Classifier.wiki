# Group 17

## General Design

### Deployment Environment and Demo
Our deployment environment can be found [here](http://ec2-54-165-106-189.compute-1.amazonaws.com/).  
Our and [here is our demo](http://ec2-54-165-106-189.compute-1.amazonaws.com/gallery/demo.php) of 100 photos with their score.

### Revised ERD
We have modified our ERD to fit current implementation. It can be viewed below: ![Sprint 2 ERD](https://github.com/WestonV/RJI-Image-Classifier/blob/master/Sprint2/Sprint2ERDrevised.jpg)

### Design Docs
Our design docs have not changed that much, however we have had some newer and more streamlined design ideas.

### Mock-Up Design
Again, our mock-up is our [deployment environment](http://ec2-54-165-106-189.compute-1.amazonaws.com/).

## Coding

### DB creation and schema
Here is [our db creation and schema](../blob/master/Sprint2/sprint2.sql).

### Full working prototype
Full working prototype can be found [here](../blob/master/html).  
+ Added upload.php to facilitate uploading photos to the server.
+ Added a gallery directory which contains code for displaying the photos, including...
+ Added uploads.php to display all images the user uploaded to the server
+ Added demo.php to display all images in the demo directory on the server
+ Added download.php to facilitate downloading of user uploaded photos.
+ Added downloadDemo.php to facilitate downloading of demo photos. 

### Unit Tests
1) First unit test examines file upload type and rejects or accepts based on type.  
 --- we already check for image types and returns an error message if it isn't the correct type.
2) Another unit test will be upload size. We need to find the best practice when it comes to handling size on our server, even if it is just a demo server.  
--- this is something we are currently working on figuring out
3) After downloading scored images, we want to make sure the downloaded folder stays in the prearranged makeup. Furthermore, we want to make sure the limits we set on their download options are in place. For example, if they want to download only photos that are X score and above. 

### Technical Issues
1) We were unable to get the ranking algorithm running on uploaded files at this time due to trouble getting PHP to execute the script. Once we can solve this issue, we have the work in place to record the score and display the images just as they are in the demo. We tried using the PHP functions shell_exec and exec, but they were not playing nice with the docker script that runs the ranking algorithm. During office hours, we learned from another group that they were able to get PHP working with the script and were able to alter the script to input data directly into the database, so we would like to replicate this success on our end. 
2) Another issue that will come up soon is that the ranking script is particular in the files it will accept. For example, we tried to run the program on a folder full of .JPG files and it wouldn't work, but when those files were renamed to .jpg it would. Most of Sprint 3 will most likely see us wrestling with the algorithm as much of the website work is completed. 
3) Downloading is currently limited to downloading the entire contents of the gallery as selecting photos to keep and toss is not yet implemented due to time constraints, though it is in the works. We will also look into adding the photo score to the photo at download time as a tag so the user can keep a record of the rank.


