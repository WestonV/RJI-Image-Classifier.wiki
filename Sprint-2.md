# Group 17

## General Design

### Deployment Environment and Demo
Our deployment environment can be found [here](http://ec2-54-165-106-189.compute-1.amazonaws.com/).  
Our and [here is our demo](http://ec2-54-165-106-189.compute-1.amazonaws.com/gallery/demo.php) of 100 photos with their score.

### Revised ERD
We have modified our ERD to fit current implementation. It can be viewed below:

### Design Docs
Our design docs have not changed that much, however we have had some newer and more streamlined design ideas.

### Mock-Up Design
Again, our mock-up is our [deployment environment](http://ec2-54-165-106-189.compute-1.amazonaws.com/).

## Coding

### DB creation and schema
Here is our db

### Full working prototype
Full working prototype can be found here.  
-list files added or changed


### Unit Tests
1) First unit test examines file upload type and rejects or accepts based on type.  
 --- we already check for image types and returns an error message if it isn't the correct type.
2) Another unit test will be upload size. We need to find the best practice when it comes to handling size on our server, even if it is just a demo server.  
--- this is something we are currently working on figuring out
3) Downloading scored images

