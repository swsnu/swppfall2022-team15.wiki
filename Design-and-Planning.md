# Document Revision History

# System Architecture

# Functionality
Except for Sign In and Sign Up page, there is a side bar with 'Home', 'Projects', 'Targets', 'Templates' and 'History' category, and a Logout button.

1. SignIn Page 
- Show 
	logo of the app.
	input boxes of email and password.
- If user clicks 
	login button and the information is right, it redirects to main page. If not, alert pops up and says wrong email or password was written.
	sign up link, user is redirected to sign up page.

2. SignUp Page
- Show inputs for username, email address, password and password confrim.
- If user clicks 
	cancel button, redirect to sign in page.
	confirm button
		- If email & username dups are checked, inputs are not empty and pw is checked, user is registered
		- Else, alert pops up and says the reason user cannot register

3. Main Page
- Show side bar, current projects, upcoming notifications, recently sent notifications and their success/failure pie chart.
- If user clicks
	a certain tab from the side bar, user is redirected to its respective page. 
	a certain project folder, user is redirected to the respective project detail page.
	project create button, user is redirected to create project page.

4. Create Project Page
- Show 
	input box for project name.
	dropdown menu to select the type for the new project.
- If user clicks 
	select project type button, show the types of project user can use for the new project. 
	confirm button, redirect to the previous page, whether its main page or project list page.
	cancle button, redirect to the previous page, whether its main page or project list page.

5. Project List Page
- Show
	created projects until now either in a table or by folder icons. By default, show the projects using folder icons. 
- If user clicks 
	toggle view button, user can choose how the projects are displayed.
	new project button, user is redirected to create project page.
	a certain project, user is redirected to the project detail page.
	edit button, user can change the project's name or its type.

6. Project Detail Page
- Show
	project name, type, created date time, and updated date time.
	notification list where 
		user can check status of the sent notifications (success/failure).
		users can check its title and related data (notification, type, template, created date time, update date time, reserve date time)
- If user clicks
	new notification button, user is redirected to create notification page.
	3 dot button of each notification, user can either edit or delete the notification.
	
	
7. Create Notification Page
- Show
	input boxes for title, target and content of the notification
- If user clicks	
	select notification type button, show the types of notification user can use for the new notification.
	select template button, show the types of template user can use, and set the template if user chooses a certain template.
	reserve button, show reservation time for the new notification.
	confirm button, redirect to the project detail page with new notification added to the notification list
	cancle button, redirect to the project detail page.
	
8. Target List Page
- Show
	target users until now in a table. The table consists of target's name, email and the related data.
- If user clicks
	a certain target's 3 dot button, user can either delete or edit its contents. 
	new target button, user is redirected to create target page.
	
9. Create Target Page
- Show 
	input boxes for target's name, email and data.
- If user clicks
	confirm button, redirect to the target list page with new target added to the target list.
	cancle button, redirect to the target list page.
	
10. History List Page
- Show
	list of sent notifications until now according to their status (success / failure). By default, show all sent notifications by default.
The list of sent notifications where user can check status of the sent notifications (success/failure), notification's target user, type and the related data(template, created date time, update date time, reserve date time). 
-If user clicks
	success button, show successfully sent notifications if the toggle button is on and vice versa. Same applies to the fail toggle button.

11. Template List Page
- Show
	- list of templates that can be used for notifications.
- If user clicks
	- preview button, show what sample notification according to that template would look like.

# Design Details
## Frontend Details
### View

