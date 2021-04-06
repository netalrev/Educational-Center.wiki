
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
Manage Users
### Actors:
Administrator	
### Pre-Condition: 
Signed in as an administrator
### Basic Flow:
1. The administrator will enter the manage user area.  
2. The administrator will choose if he would like to delete user or pick one application to review   
3.a (Delete) Choose a user from the list to remove  
3.b (Confirmation application) Viewing the list, the administrator will pick one application to review   
4.b After reviewing the application manually, the administrator approves the application by pressing the button at the bottom of the page.  
5.b After approved, the user's status in the data-base will change from "pending" to "approved".  
### Alternate Flow:  
4.b After reviewing the application, the administrator denies the application by pressing the button at the bottom of the page, after pressing the button the administrator will provide the reason for the denial.  
5.b After denied, the user's status in the data-base will change from "pending" to "denied".
### Exceptions Flow:  
3.b There are no applications to review.
### Post Condition:
(a) The user will be removed from the database.  
(b) The user's status in the data-base has been updated accordingly, if approved he'll be able to register to courses. If denied, will receive an e-mail with the denial reason.
***