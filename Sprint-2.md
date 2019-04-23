# Group 17

## Deployment Environment and Demo
Our deployment environment can be found [here](http://ec2-54-165-106-189.compute-1.amazonaws.com/).  
Our and [here is our demo](http://ec2-54-165-106-189.compute-1.amazonaws.com/gallery/demo.php) of 100 photos with their score.

## General Design

### Functional Requirements Clarification
We were never able to meet with Ed McCain from RJI, so we will still have to wait before we can clarify further implementation specifics. However, we do strongly believe that our current implementation aligns with what Ed had described for us to do when we did meet with him some time ago.

### Revised ERD
We have modified our ERD to fit current implementation. It can be viewed below: ![Sprint 2 ERD](https://github.com/WestonV/RJI-Image-Classifier/blob/master/Sprint2/Sprint2ERDrevised.jpg)

### Design Docs
As far as design documentation goes, we have not had that much change since Sprint 1. 
1) Upload Use Case
   - The upload use case hasn't changed. We've made a lot of progress in this regard, and have almost finished it. As we detail below, we are currently stuck on getting the ranking algorithm to run on the photos once they've been uploaded, but we think we have found a solution to this. Our solution is to run an executable command using php. The executable command will run a shell script that runs the algorithm on the image directory. We believe this is the correct solution and will be working on its implementation immediately.
   - What we still need a solution to is handling the scores from the algorithm's output. We think we have two possible solutions.
     1) The first solution is to have the algorithm write directly to our DB and input the scores that way. This will require us to modify a python file inside the algorithm.
     2) The second way would be to have the executable command print to a JSON file, which we then parse and display the scores that way.
2) Download Use Case
   - The only thing that's changed about our download use case is that we want to give the user an option to download exactly what photos they want. Whether it's photos that scored in a range of X<Y<Z or simply photos with scores > X. This will be done using php/html/js. However, this is also a future implementation idea that is not of high priority.
3) User Interaction Use Case
   - We've kept everything the same except we have decided not to implement the function that allows people to edit or alter scores of a photo. We think that allowing them to alter scores of a photo defeats the purpose of this system. Our goal is to help them sort through 1,000s of photos. The score ultimately doesn't determine if a user will like that photo or not, it is just there as a tool to guide them. 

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


