***
### Name:
Manage Users
### Actors:
Administrator	
### Pre-Condition: 
Signed in as an administrator
### Basic Flow:
1. The administrator will enter the manage user area.  
2. The administrator will choose if he would like to delete user or pick one application to review.  
3. (Delete) Choose a user from the list to remove.         
(Confirmation application) Viewing the list, the administrator will pick one application to review.    
4. (Confirmation application) After reviewing the application manually, the administrator approves the application by pressing the button at the bottom of the page.  
5. (Confirmation application) After approved, the user's status in the data-base will change from "pending" to "approved".  
### Alternate Flow:  
4: (Confirmation application) After reviewing the application, the administrator denies the application by pressing the button at the bottom of the page, after pressing the button the administrator will provide the reason for the denial.   
5: (Confirmation application) After denied, the user's status in the data-base will change from "pending" to "denied".
### Exceptions Flow:  
3: (Confirmation application) There are no applications to review.
### Post Condition:
(Delete) The user will be removed from the database.  
(Confirmation application) The user's status in the data-base has been updated accordingly, if approved he'll be able to register to courses. If denied, will receive an e-mail with the denial reason.
***
### Name:
Manage Activities
### Actors:
Administrator	
### Pre-Condition: 
Signed in as an administrator and there is at-least one pending activity applications or there is a pending user application for activity registration 
### Basic Flow:
1. The administrator will enter the pending applications area.
2. Viewing the list, the administrator will pick one application to review.
3. After reviewing the application manually, the administrator approves the application by pressing the button at the bottom of the page.
4. After approved, the application's status in the data-base will change from "pending" to "approved".
5. (For activity applications) After the data-base update, the activity now is visible to all approved users and they may register to the activity.
6. (For activity applications) The contact supplier will be notified that his activity has been approved.  
(For users applications) The user will be notified that his applying has been approved.
### Alternate Flow:
3: After reviewing the application, the administrator denies the application by pressing the button at the bottom of the page, after pressing the button the administrator will provide the reason for the denial.  
4: After denied, the application's status in the data-base will change from "pending" to "denied".  
6: (For activity applications) The contact supplier will receive a message notifying him that his activity has been denied.
(For users applications) The user will receive a message notifying him that his activity registration has been denied.
### Exceptions Flow:
2: There are no applications to review.
### Post Condition:
1: (For activity applications) If the application was approved, it is now visible to all approved users, and they may now register.  
(For users applications) If the application was approved, the user will be registered to the activity.  
2: (For activity applications) If the application was denied, it will not be visible and the supplier will be notified.
(For users applications) If the application was denied, the user will not be registered to the activity.
***
### Name:
Manage Own Activities
### Actors:
Content supplier	
### Pre-Condition: 
Signed in as an Content supplier.
### Basic Flow:
1. The content supplier will enter the “Manage My Activities” page.
2. (For adding content) The content supplier will fill all required information about the content, such as name, description, image, time, etc.  
(For editing content) The content supplier will change the information about the content, such as name, description, image, time, etc.
(For deleting content) The content supplier will choose the activity he would like to remove and press the delete button
3. (For adding/editing content) After approved, the content status for the content supplier will change from "pending" to "approved" and will be available for all users.
### Alternate Flow:
3: If denied, the content status will be now “denied”.
### Exceptions Flow:
--
### Post Condition:
(For adding/editing content) After approved, the content will be visible to all registered users. if didn't approved it will not become visible.  
(For deleting) The content will remove from the database, and will not be visible to all registered users.
***
### Name:
Activity Attendance Report
### Actors:
Content suppliers	
### Pre-Condition: 
Registered and logged-in as a content supplier, there’s at-least one finished activity to sum up and report.
### Basic Flow:
1. The content supplier enters the finished activities section.  
2. The system will show a list of all the content supplier’s finished activities.  
3. The content supplier will choose the relevant activity to fill its attendance report.  
4. The content supplier will fill the attendance report.  
5. The supplier clicks the save button to save the attendance report.  
6. The system will save the data and store it in the data-base.  
7. The content of the attendance report will reflect at the profiles of the users who registered to the activity.  
### Alternate Flow:
2 & 3: There’re no finished activities.
### Exceptions Flow:
2: There is no done activities for the supplier.
### Post Condition:
All the updates from the attendance report are visible to the users who registered to the activity.
***
### Name:
Search Activity
### Actors:
Users
### Pre-Condition: 
Registered and logged in as an approved user.
### Basic Flow:
1. The user enters the activities section.
2. The activities catalogue will display to the user.
3. The user enters a key-word to search related activities.
4. The system will show a list of all the activities related to the searched key-word.
5. The system will display a list of all key-word related activities.
### Alternate Flow:
3: The user enters a specific course name.
4: The system will display a list with the desired course on top (If there’s one), and other related courses.  
If no activities matches the searched key-word, notify the users.
### Exceptions Flow:
--
### Post Condition:
A list of all activities that matches the searched key-word is displayed  to the user.
***
### Name:
Manage Activity Participation
### Actors:
Users
### Pre-Condition: 
Signed in as a user, there are activities in the catalogue.
### Basic Flow:
1. The user will pick an activity from the activity’s catalogue and press the register button.
(If registered, the button will become to unregister button for cancel the registration).
2. The user will be requested to confirm his desire to register to the activity.
3. After confirming, the user will get a message that he's been added to the pending list for the activity.
### Alternate Flow:
--
### Exceptions Flow:
--
### Post Condition:
If registered, the user will receive a message notifying him that his registration is pending.
***