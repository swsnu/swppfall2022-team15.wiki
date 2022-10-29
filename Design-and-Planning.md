# Document Revision History

# System Architecture

# Functionality
Except for Sign In and Sign Up page, there is a side bar with 'Home', 'Projects', 'Targets', 'Templates' and 'History' category, and a Logout button.

## SignIn Page 
- Show 
	- logo of the app.
	- input boxes of email and password.
- If user clicks 
	- login button and the information is right, it redirects to main page. If not, alert pops up and says wrong email or password was written.
	- sign up link, user is redirected to sign up page.

## SignUp Page
- Show inputs for username, email address, password and password confrim.
- If user clicks 
	- cancel button, redirect to sign in page.
	- confirm button
		- If email & username dups are checked, inputs are not empty and pw is checked, user is registered
		- Else, alert pops up and says the reason user cannot register

## Main Page
- Show side bar, current projects, upcoming notifications, recently sent notifications and their success/failure pie chart.
- If user clicks
	- a certain tab from the side bar, user is redirected to its respective page. 
	- a certain project folder, user is redirected to the respective project detail page.
	- project create button, user is redirected to create project page.

## Create Project Page
- Show 
	- input box for project name.
	- dropdown menu to select the type for the new project.
- If user clicks 
	- select project type button, show the types of project user can use for the new project. 
	- confirm button, redirect to the previous page, whether its main page or project list page.
	- cancel button, redirect to the previous page, whether its main page or project list page.

## Project List Page
- Show created projects until now either in a table or by folder icons. By default, show the projects using folder icons. 
- If user clicks 
	- toggle view button, user can choose how the projects are displayed.
	- new project button, user is redirected to create project page.
	- a certain project, user is redirected to the project detail page.
	- edit button, user can change the project's name or its type.

## Project Detail Page
- Show
	- project name, type, created date time, and updated date time.
	- notification list where 
		- user can check status of the sent notifications (success/failure).
		- users can check its title and related data (notification, type, template, created date time, update date time, reserve date time)
- If user clicks
	- new notification button, user is redirected to create notification page.
	- 3 dot button of each notification, user can either edit or delete the notification.
	
## Create Notification Page
- Show input boxes for title, target and content of the notification
- If user clicks	
	- select notification type button, show the types of notification user can use for the new notification.
	- select template button, show the types of template user can use, and set the template if user chooses a certain template.
	- reserve button, show reservation time for the new notification.
	- confirm button, redirect to the project detail page with new notification added to the notification list
	- cancel button, redirect to the project detail page.
	
## Target List Page
- Show
	- target users until now in a table. The table consists of target's name, email and the related data.
- If user clicks
	- a certain target's 3 dot button, user can either delete or edit its contents. 
	- new target button, user is redirected to create target page.
	
## Create Target Page
- Show 
	- input boxes for target's name, email and data.
- If user clicks
	- confirm button, redirect to the target list page with new target added to the target list.
	- cancel button, redirect to the target list page.
	
## History List Page
- Show
	- list of sent notifications until now according to their status (success / failure). By default, show all sent notifications by default.
The list of sent notifications where user can check status of the sent notifications (success/failure), notification's target user, type and the related data(template, created date time, update date time, reserve date time). 
-If user clicks success button, show successfully sent notifications if the toggle button is on and, vice versa. Same applies to the fail toggle button.

## Template List Page
- Show
	- list of templates that can be used for notifications.
- If user clicks
	- preview button, show what sample notification according to that template would look like.

# Design Details
## Frontend Details
### View
![View](https://user-images.githubusercontent.com/55076957/198818776-41ca7cfb-8704-479a-9aa6-92d9a9f066b4.jpg)

### Components
![Components](https://user-images.githubusercontent.com/55076957/198818792-cef98b93-f9f2-49e5-9f7e-ec469ffa3e3d.PNG)

### Dependencies
![Dependencies](https://user-images.githubusercontent.com/55076957/198818795-598160bc-933f-47db-9903-92e28e18803c.PNG)

### Algorithms
- Components
    1. Sign Up
        - onConfirmClicked(): Submit inputs
        - onCancelClicked(): Redirect to Sign In Page
    2. Sign In
        - onSignUpClicked(): Redirect to Sign Up Page
        - onConfirmClicked(): Submit inputs
    3. SideBar
        - onHomeClicked(): Redirect to Main Page
        - onProjectsClicked(): Redirect to ProjectsList Page
        - onTargetsClicked(): Redirect to TargetsList Page
        - onTemplatesClicked(): Redirect to TemplatesList Page
        - onHistoryClicked(): Redirect to HistoryList Page
        - onLogOutClicked(): Call backend LogOut api, and redirect to Sign In Page
    4. Main Page
        - onCreateClicked(): Show CreateProject alert
        - onProjectClicked(): Redirect to corresponding project’s NotificationList Page
    5. ProjectList Page
        - onCreateClicked(): Show CreateProject alert
        - onToggleClicked(): If current view is list, switch to table view, otherwise switch to list view
        - onProjectClicked(): If a project is clicked, redirect to project detail page.
        - onEditClicked(): Change the project's name or its type.
    6. CreateProject Alert
        - onSelectProjectTypeClicked(): Show drop down menu of the projects the user has
        - onConfirmClicked(): Post new project based on the inputs
        - onCancelClicked(): Close alert
    7. TargetsList Page
        - onCreateClicked(): Show CreateTarget alert
    8. CreateTarget Alert
        - onConfirmClicked(): Post new target based on the inputs
        - onCancelClicked(): Close alert
    9. CreateNotification Page
        - onConfirmClicked(): Post new notification based on the inputs
        - onCancelClicked(): Redirect to NotificationList Page
        - onSelectNotificationTypeClicked(): Show drop down menu of the notification types available
        - onSelectTemplateClicked(): Show drop down menu of the templates the user can choose from
        - onReserveClicked(): Show calendar and time picker
    10. HistoryList Page
        - onSuccessClicked(): Toggle success
        - onFailClicked(): Toggle fail
        - If both success and fail are true, show all notifications
        - If success is true and fail is false, only show successfully sent notifications
        - If success is false and fail is true, only show failed notifications
- SubComponents
    1. Notification
        - onDeleteClicked(): Show alert asking the user to confirm delete, and if user confirms, delete notification and cancel all corresponding reservations
        - onEditClicked(): Show alert, and if user confirms with any changes(change in reservation date/time, sending type, message), save changes on the notification
    2. ProjectDetail
        - onEditDeleteClicked(): Show alert, and if user confirms with any changes(change in project name and/or type), save changes on the project.
        - onCreateClicked(): Redirect to create notification page.
    3. TargetDetail
        - onDeleteClicked(): Show alert asking the user to confirm delete, and if user confirms, delete target
        - onEditClicked(): Show alert, and if user confirms with any changes(change in target name, email or data), save changes on the target
    4. Template
        - onPreviewClicked(): show what sample notification according to that template would look like

## Backend Details
### E-R Diagram
![ERD](https://user-images.githubusercontent.com/55076957/198818865-3af6a462-3ff9-4acc-a880-8e9c0948287b.png)

### Path Table

### Path Details
