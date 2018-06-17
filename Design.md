Explanation Of Design
=========================

The Find Doctors Application is tool meant for people and patients mainly. It helps people find doctors easily,according to their requirements,find their information, their place of work, office hours, book appointment with them and do a whole lot of things which makes the life of patients easy.

Class Diagram
==============

![](https://github.com/Priyaranjan1993/WebDev-Project/blob/master/Images/Class%20Diagram.jpeg)

The class diagram consists of mainly 7 entities and 1 enumeration.
1. The User entity consists the of main user information that is necessary for a person to be recognized by the system.
   It has certain methods which help in creating a user, retrieving user passwords and verify user credentials.

2.The Doctor entity is a subclass of User entity which only contain information related to a doctor and contain method to 
  update it.

3. The Admin entity is also a subclass of User entity which contain methods to delete and block a user.

4. The Customer entity contain the detailed information of a User and is the subclass of User entity. It contains methods 
   to update the Customer information.

5. The Records entity has many to one relationship with User entity meaning one User can have 0 or any records. It 
   maintains the medical record of the User and has methods to create,update and delete records. 

6. The Search entity also maintains many to one relationship with User entity meaning one User can have many search 
   records. This entity keeps track of the search of the user and helps him to save any doctor's details while searching.

7. The Appointment entity maintains many to one relationship with Customer entity meaning one Customer can have many 
   appointments. It keeps the information of the patient requesting the appointment and also doctor's information of whose 
   time is requested.

8. The Category enumeration contain the category type of the doctor which is required while the doctor is registrating 
   himself for the application.  

Sequence Diagram
==================
![](https://github.com/Priyaranjan1993/WebDev-Project/blob/master/Images/Sequence%20Diagram.jpeg)