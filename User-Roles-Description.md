**ROLE 1: Anonymous User **
This user can go to the application homepage, search doctors according to his requirements using the various fields available to him. He could search through doctors and look for their information and details.

**ROLE 2: Logged In User  (Patient)**
This user can go to the application homepage, search doctors according to his requirements using the various fields available to him. He could search through doctors and look for their information and details. In addition to it, he can create appointments with the doctor. His status of appointment will be available to him in his profile page. He can upload his relevant medical documents in his profile page which can be seen by doctors who will get his appointment request. 

**ROLE 3: Logged In User (Doctor) **
This user can manage all the appointments he receives from his patients. He can cancel, reject or approve appointments requested. In addition to this, he can also search for doctors in his homepage and find their info but he won't be able to book any appointments since he is logged in as a doctor. Any manipulation in his personal information is managed by external API. The application has no part in manipulating his personal information. Therefore, the doctor doesn't have any profile page.

**ROLE 4: Admin **
This user can update his profile when he logs in to the application. He can go to admin page thereafter. He can create user and can also create appointments for existing users with doctors that are registered with the application. He can update user information and delete any user. He can see all user's data. He can also list,update and delete any user's appointment and has the privilege to list and delete any medical document of the user.