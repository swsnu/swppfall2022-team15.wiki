# Document Revision History
- `Rev. 1.0 2022-10-29` - Initial version
- `Rev. 1.1 2022-11-12` - Revised at Sprint 3
  - Edited project create page
  - Add message list page and message create modal. 

# 1. System Architecture
![System Architecture (Sprint 3)](https://user-images.githubusercontent.com/55076957/201513787-27f5a803-1406-42df-bbae-1ee706008c3b.png)


# 2. Functionality
Except for Sign In and Sign Up page, there is a side bar with 'Home', 'Projects', 'Targets', 'Templates' and 'History' category, and a Logout button.

### 1. SignIn Page 
- Show 
	- logo of the app.
	- input boxes of email and password.
- If user clicks 
	- login button and the information is right, it redirects to main page. If not, error message pops up and says wrong email or password was written.
	- sign up button, user is redirected to sign up page.

### 2. SignUp Page
- Show 
	- inputs for username, email address, password and password confrim.
- If user clicks 
	- cancel button, redirect to sign in page.
	- confirm button
		- If email & username dups are checked, inputs are not empty and pw is checked, user is registered.
		- Else, error message pops up and says the reason user cannot register.

### 3. Main Page
- Show 
	- side bar, current projects, upcoming notifications, recently sent notifications and their success/failure pie chart.
- If user clicks
	- a certain tab from the side bar, user is redirected to its respective page. 
	- a certain project folder, user is redirected to the respective project detail page.
	- project create button, create project modal pops up above the page.

### 4. Project List Page
- Show 
	- created projects until now either in a table or by folder icons. By default, show the projects using folder icons. 
- If user clicks 
	- toggle view button, user can choose how the projects are displayed.
	- new project button, create project modal pops up above the page.
	- a certain project, user is redirected to the project detail page.
	- edit button, user can change the project's name or its type.

### 5. Create Project Modal
- Show 
	- input box for project name.
	- dropdown menu to select the type for the new project.
- If user clicks 
	- dropdwon menu, show the types of project user can use for the new project (Individual or Organization). 
	- confirm button, redirect to the previous page, whether its main page or project list page.
	- click outside of modal, return to the previous page, whether its main page or project list page.

### 6. Project Detail Page
- Show
	- project name, type, created date time, and updated date time.
	- notification list where 
		- user can check status of the sent notifications (success/failure).
		- users can check its title and related data (notification, type, template, created date time, update date time, reserve date time)
- If user clicks
	- new notification button, user is redirected to create notification page.
	- 3 dot button of each notification, user can either edit or delete the notification.
	
### 7. Create Notification Page
- Show 
	- input boxes for title, target and content of the notification
- If user clicks	
	- select notification type button, show the types of notification user can use for the new notification.
	- select template button, show the types of template user can use, and set the template if user chooses a certain template.
	- reserve button, show reservation time for the new notification.
	- confirm button, redirect to the project detail page with new notification added to the notification list
	- cancel button, redirect to the project detail page.
	
### 8. Target List Page
- Show
	- target users until now in a table. The table consists of target's name, email and the related data.
- If user clicks
	- a certain target's 3 dot button, user can either delete or edit its contents. 
	- new target button, user is redirected to create target page.
	
### 9. Create Target Page
- Show 
	- input boxes for target's name, email and data.
- If user clicks
	- confirm button, redirect to the target list page with new target added to the target list.
	- cancel button, redirect to the target list page.
	
### 10. History List Page
- Show
	- list of sent notifications until now according to their status (success / failure). By default, show all sent notifications by default.
	- list of sent notifications where user can check status of the sent notifications (success/failure), notification's target user, type and the related data(template, created date time, update date time, reserve date time). 
- If user clicks 
	- success button, show successfully sent notifications if the toggle button is on and, vice versa. Same applies to the fail toggle button.

### 11. Template List Page
- Show
	- list of templates that can be used for notifications.
- If user clicks
	- preview button, show what sample notification according to that template would look like.

### 12. Message List page
- Show
	- list of messages that were used for given projects.
- If user clicks
	- new message button, create message modal pops up above the page.

### 13. Message Create Modal
- Show 
	- dropdown menu to select the type for the new project.
	- input box for contents of the message.
- If user clicks 
	- select project type button, show the types of project user can use for the new message. 
	- confirm button, redirect to message list page.
	- click outside of modal, return to message list page.

# 3. Design Details
## 1. Frontend Details
### 1. View
![View](https://user-images.githubusercontent.com/55076957/198818776-41ca7cfb-8704-479a-9aa6-92d9a9f066b4.jpg)

### 2. Components
![Components](https://user-images.githubusercontent.com/55076957/198818792-cef98b93-f9f2-49e5-9f7e-ec469ffa3e3d.PNG)

### 3. Dependencies
![Dependencies](https://user-images.githubusercontent.com/55076957/198818795-598160bc-933f-47db-9903-92e28e18803c.PNG)

### 4. Algorithms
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

## 2. Backend Details
### 1. E-R Diagram
![ERD](https://user-images.githubusercontent.com/55076957/204077452-ac61dd02-8e3e-4019-8fb4-5c19b606b094.png)

### 2. Path Table
| Method | Path | Description |
| --- | --- | --- |
| GET | /api/notification/ |  |
| POST | /api/notification/ |  |
| GET | /api/notification/{id}/ |  |
| PUT | /api/notification/{id}/ |  |
| PATCH | /api/notification/{id}/ |  |
| DELETE | /api/notification/{id}/ |  |
| GET | /api/notificationlog/ |  |
| GET | /api/project/ |  |
| POST | /api/project/ |  |
| GET | /api/project/{id}/ |  |
| PUT | /api/project/{id}/ |  |
| PATCH | /api/project/{id}/ |  |
| DELETE | /api/project/{id}/ |  |
| POST | /api/signin |  |
| POST | /api/signup |  |
| GET | /api/target/ |  |
| POST | /api/target/ |  |
| DELETE | /api/target/{id}/ |  |
| GET | /api/template/ |  |

### 3. Path Details
---

### [GET]/api/notification/

### Responses

- 200

`application/json`

```
{
  id: integer
  reserved_at: string
  status: string
  type: string
  created_at: string
  updated_at: string
  message: integer
  project: integer
}[]

```

---

### [POST]/api/notification/

### RequestBody

- application/json

```
{
  id: integer
  reserved_at: string
  status: string
  type: string
  message: integer
  project: integer
}

```

### Responses

- 201

`application/json`

```
{
  id: integer
  reserved_at: string
  status: string
  type: string
  created_at: string
  updated_at: string
  message: {
      content: string
      title: title
  }
  project: integer
}

```

---

### [GET]api/notification/{id}/

### Responses

- 200

`application/json`

```
{
  id: integer
  reserved_at: string
  status: string
  type: string
  message: {
      content: string
      title: string
  }
  project: integer
}

```

---

### [DELETE]/api/notification/{id}/

### Responses

- 200

---

### [GET]/api/notification/upcoming

### Responses

- 200

`application/json`

```
{
  id: integer
  reserved_at: string
  status: string
  type: string
  created_at: string
  updated_at: string
  message: {
      content: string
      title: title
  }
  project: integer
}[]

```

---

### [GET]/api/notification/upcoming

### Responses

- 200

`application/json`

```
    {
  id: integer
  reserved_at: string
  status: string
  type: string
  created_at: string
  updated_at: string
  message: {
      content: string
      title: title
  }
  project: integer

    }[]

```

---

### [GET]/api/notificationlog/

### Responses

- 200

`application/json`

```
{
  id: integer
  status: string
  created_at: string
  updated_at: string
  reservation: integer
  target: integer
}[]

```

---

### [GET]/api/project/

### Responses

- 200

`application/json`

```
{
  id: integer
  name: string
  project_type: string
  created_at: string
  updated_at: string
  user: integer
}[]

```

---

### [POST]/api/project/

### RequestBody

- application/json

```
{
  name: string
  project_type: string
}

```

### Responses

- 201

`application/json`

```
{
  id: integer
  name: string
  project_type: string
  created_at: string
  updated_at: string
  user: integer
}

```

---

### [GET]/api/project/{id}/

### Responses

- 200

`application/json`

```
{
  id: integer
  name: string
  project_type: string
  created_at: string
  updated_at: string
  user: integer
}

```

---

### [PUT]/api/project/{id}/

### RequestBody

- application/json

```
{
  id: integer
  name: string
  project_type: string
  created_at: string
  updated_at: string
  user: integer
}

```

### Responses

- 200

`application/json`

```
{
  id: integer
  name: string
  project_type: string
  created_at: string
  updated_at: string
  user: integer
}

```

---

### [DELETE]/api/project/{id}/

### Responses

- 200

---

### [POST]/api/signin

### RequestBody

- application/json

```
{
  email: string
  password: string
}

```

### Responses

- 200

---

### [POST]/api/signup

### RequestBody

- application/json

```
{
  email: string
  password: string
  username: string
}

```

### Responses

- 201

---

### [GET]/api/target/

### Responses

- 200

`application/json`

```
{
    id: integer
    username: string
    email: string
    data: object
}[]

```

---

### [POST]/api/target/

### RequestBody

- application/json

```
{
    username: string
    email: string
    data: object
}

```

### Responses

- 201

`application/json`

```
{
    username: string
    email: string
    data: {}
}

```

---

### [DELETE]/api/target/{id}/

### Responses

- 200

---

### [GET]/api/template/

### Responses

- 200

`application/json`

```
{
  id: integer
  title: string
  content: string
}[]

```

# 4. Implementation Plan
| Sprint | Page | Feature | Difficulty Level | Time | Person | Challenge |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | - | Complete backend setup. (models, urls, etc.) | 4 | 90 |  |  |
| 2 | - | Complete frontend setup. (dir settings, redux, etc.) | 4 | 90 |  |  |
| 2 | Sign In | Finish Sign In Page Functions | 4 | 30 |  |  |
| 2 | Sign Up | Finish Sign Up Page Functions | 4 | 30 |  |  |
| 3 | Sign In | Finish Page Design | 1 | 20 |  |  |
| 3 | Sign Up | Finish Page Design | 1 | 20 |  |  |
| 3 | SideBar | Finish Sidebar Functions and Design (button redirects, etc.) | 3 | 75 |  |  |
| 3 | Main Page | Complete project table, recent list and upcoming list | 3 | 120 |  |  |
| 3 | ProjectsList | Finish ProjectsList Page Functions | 2 | 60 |  |  |
| 3 | ProjectsDetails | Finish ProjectsDetails Page Functions | 2 | 60 |  |  |
| 3 | TargetsList | Finish TargetsList Page Functions | 2 | 60 |  |  |
| 3 | CreateProject | Finish CreateProject Alert Functions and Design | 3 | 75 |  |  |
| 3 | CreateTarget | Finish CreateTarget Alert Functions and Design | 3 | 75 |  |  |
| 3 | TemplatesList | Finish TemplatesList Functions and Design | 2 | 45 |  |  |
| 4 | Main Page | Complete project table's view toggle | 4 | 90 |  |  |
| 4 | CreateMessage | CreateMessage Modal Function for Slack and Design | 4 | 110 |  |  |
| 4 | Message Page | Finish Tab-based Message Page Function and Design | 3 | 80 |  |   | 
| 4 | SideBar | Add Sidebar Logo, User Tab (design only) and Tab Item Hover action | 3 | 80 |  |  |
| 4 | Login | Finish Frontend and Backend Tokenization (User state, Project State, Notification State) | 4 | 100 |  |  |
| 4 | Backend Reconstruction | Reconstruct Backend Table with Notification Group | 4 | 120 |  |  |
| 4 | CreateNotification | Finish Adding Notification on Backend | 4 | 120 |  |  |
| 4 | MultiStepForm | Finish MultiStep Function and Design (Test Required) | 4 | 100 |  |  |
| 5 | CreateMessage | Finish CreateMessage Modal Function for remaining types and Design | 3 | 100 |  |  |
| 5 | Main Page | Complete Analysis Chart and Finish Design | 5 | 90 |  |  |
| 5 | Templates Page | Finish Templates Page Functions and Design | 4 | 120 |  |  |
| 5 | HistoryList Page | Finish HistoryList Page Functions and Design | 3 | 90 |  |  |

# 5. Testing Plan
## 1. Unit Testing
We will use Jest and React-Testing-Library for frontend unit testing. We are going to develop our service’s frontend using React, and by implementing appropriate testing codes, the testing tools will automatically test all units and show coverage.
We are going to use Python unit testing tool and Django’s TestCase class to test backend.
Our test coverage goal is 90%
## 2. Functional Testing
Every API will be tested using Jest and React-Testing-Library for frontend using mock data, and Python unit test for backend, also using mock data.
In sprint 3, we are going to test registration, sign in and templates.
In sprint 4, we are going to test posting, editing and deleting projects, notifications and targets.
## 3. Acceptance & Integration testing
We are going to use travis CI for integration testing.
All user stories written in the Requirements and Specification document must be tested using Travis CI.