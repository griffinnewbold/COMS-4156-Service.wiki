We had to provide a preliminary proposal for our project. This was made up of 4 parts the latter three of which are relevant. These last three parts described what our service planned to do, the different client apps that could potentially use our service, and how we planned to test our service. The answers we provided are below: <br><br>

Part 2: 

Our team plans to develop a document management/processing system. We of course would use persistent storage to host any document that a client uses our service to send to us in general any client that uses our service would be able to register users, establish ‘networks’ (think clusters of users) and of course upload and manage documents. When we say manage we do not mean to say edit the document, this service is NOT a text editor (that would be an app anyway) the backend of a client app would be able to send HTTP requests and see up to the three previous versions of a document, access document usage statistics, generate comparisons summaries between two versions of a document and potentially other things of that nature. Clients will also be able to share documents between the different users of their app. To summarize at this point in time our document management/processing system will allow clients to do the following:

* Register users
* Upload Documents
* Download Documents
* Update Documents
* Potentially Delete Documents
* Share Documents to other registered users in their network 
* Retrieve up to the 3 previous versions of a document
* See Document Statistics such as how many people can see a document, how many words are on the document etc
* Generate a summary of differences between two versions of the same document



Part 3:

There are multiple clients that can use our service that meet the target audiences mentioned in lecture. The following describe two client apps that could use our service and serve a potential target audience:

1. Patient Portal: Doctors and Patients would be registered users within a network and patients would be able to download documents uploaded by their doctors and vice versa, doctors would be able to see previous versions of patient sensitive documents to keep track of medication changes and other important information. 
 
2. Education Platform: Teachers and students would be registered users within a network. Teachers would be able to upload their lesson plans, and homework assignments to share to the students, students would be able to host their notes and complete the homework assigned by their teacher. Depending on assignment specifications students will be able to submit and see multiple submissions  

Part 4:

In order to test the functionality of our service we can test the RestAPI we develop using Postman, for the individual subroutines we can use [JUnit](https://junit.org/junit5/) for the unit testing. We can test our service as a whole by running our API from Postman and watching the changes of the database as the operations are conducted to make sure any changes that occur are within our design specifications and that there are no surprises. Since our service will have generic registration built-in we don’t need clients to test since we can make our own to mimic what any client app would do at the bare bones level.