# Design and Planning

# Document Revision History

- `Rev. 1.0 2022-10-29` - Initial version
- `Rev. 1.1 2022-11-12` - Revised at Sprint 3
- `Rev. 1.2 2022-11-26` - Sprint 4
- `Rev. 1.3 2022-12-09` - Sprint 5

# 1. System Architecture

![https://user-images.githubusercontent.com/55076957/201513787-27f5a803-1406-42df-bbae-1ee706008c3b.png](https://user-images.githubusercontent.com/55076957/201513787-27f5a803-1406-42df-bbae-1ee706008c3b.png)

# 2. Functionality

Except for Sign In and Sign Up page, there is a side bar with 'Home', 'Projects', 'Targets', and 'History' category, and a Logout button, along with an icon with the name of the user logged in.

### 1. SignIn Page

- Show
    - logo of the app.
    - input boxes of email and password.
    - login and signup buttons
- If user clicks
    - login button and the information is right, it redirects to main page. If not, error message pops up and says wrong email or password was written.
    - sign up button, user is redirected to sign up page.

### 2. SignUp Page

- Show
    - inputs for username, email address, password and password confirm.
    - cancel and signup buttons
- If user clicks
    - cancel button, redirect to sign in page.
    - confirm button
        - If email & username duplicates are checked, inputs are not empty and pw is checked, user is registered.
        - Else, error message pops up and says the reason user cannot register.

### 3. Sidebar

- Show
    - the logo
    - 6 menu items:
        - user settings
        - projects
        - targets
        - messages
        - history
    - a logout button
- If user clicks
    - the logo, redirect to home page
    - a menu item, redirect to each dedicated pages
    - the logout button, log user out of the service and redirect to signin page

### 4. Main Page (Home)

- Show
    - the sidebar
    - a send notification button
    - overview of user activity
        - 4 widgets
            - the number of projects
            - the total notification requests
            - the successful notification requests made today
            - the failed notification requests made today
        - a bar-line chart that shows total successful, failed and pending requests made today hourly
        - and additional statistics
            - the success rate of requests made today
            - the project with the most requests made today
            - the most used channel today
            - the most active time (hour) today
            - and the title of the most recently failed request today
    - analytics
        - a bar-line chart that shows number of notifications made per day, per week and per month, on user choice
        - a pie chart that shows the percentages of successful, failed and pending notification results
- If user clicks
    - send notification button, show multi-step form for sending notification
    - the “ALL” menu, show analytics of all notifications
    - the “BY PROJECT” menu, show menu of projects with its name, and show analytics by each project on click
    - the “BY TYPE” menu, show menu of the 4 types of notifications we provide, and show analytics by each type on click
    - the type menu within the analytics bar-line chart, user can select between daily, weekly and monthly analytics
    - the + or - icon inside the charts, zoom in and out within the chart showing smaller range of time, but larger bars
    - the hand icon inside the charts, switch to panning mode
    - the home icon inside the charts, show original view of the chart
- If user hovers mouse over
    - a bar on the overview chart, show number of successes, failures, upcoming and total notification requests made on the dedicated time

### 5. Project List Page

- Show
    - the sidebar
    - created projects until now either in a table with the following information
        - project name
        - project type
        - most recently sent notification
        - and an icon
- If user clicks
    - new project button, create project modal pops up above the page.
    - a certain project, user is redirected to the project detail page.
    - the icon and then the edit item, user can edit project name
    - the icon and then the delete item, user can delete project

### 6. Create Project Modal

- Show
    - input box for project name.
    - dropdown menu to select the type for the new project.
    - confirm button
- If user clicks
    - dropdown menu, show the types of project user can use for the new project (Individual or Organization).
    - confirm button:
        - with information filled, redirect to the new project’s detail page.
        - with a black field, alert is shown with error message
    - click outside of modal, return to the project list page.

### 7. Project Detail Page

- Show
    - the sidebar
    - project name, type, created date time, and updated date time.
    - notification list with:
        - status of the sent notifications (success/failure).
        - title and related data (notification type, message and rrule)
        - an icon
- If user clicks
    - new reservation button, show multi-step form for sending notification.
    - icon of each notification, show detailed information of the reserved notification:
        - status, created time, sent/failed time

### 8. Multi-Step Form (Modal)

1. Step 1 (Notification Type)
    - Show
        - Status Bar: Step 1
        - Select (dropdown): notification type
        - Back and Next buttons
    - If user clicks:
        - Back button, close multi-step form
        - Next button after choosing notification type, go to step 2
        - Next button without choosing notification type, show error message
2. Step 2 (Message)
    - Show
        - Import button
        - Create button
        - Input boxes for chosen type:
            - Slack: Name, Channel, Message
            - Email: Name, Title, Message
            - SMS: Name, Message
            - Webhook: Name, JSON Message
        - Confirm button
        - Back and Next buttons
    - If user clicks
        - Import button, user can choose from pre-created messages. if user chooses a message, they are shown in the input boxes
        - Create button, input boxes become active, and user can fill the boxes
        - Back button, go back to step 1
        - Confirm button, with empty input box(es), show error message
        - Confirm button with all boxes filled, message is created and next button becomes active
        - Next button with all boxes filled (and confirmed in create mode) go to step 3
3. Step 3 (Target)
    - Show
        - Add Now button
        - Selected users box
        - Select box
        - Back and Next buttons
    - If user clicks
        - Add Now button, a modal appears with input fields and a confirm button. User can create a target in this modal
        - Select box, a multi-select menu appears with all the pre-created targets. User can select which target(s) to send notification to
        - A box within the selected users box, clicked target is removed from the box
        - Back button, go back to step 2
        - Next button with empty selected users, show error message
        - Next button with 1 or more targets selected
4. Step 4 (Reservation)
    - Show
    - If user clicks

### 9. Target List Page

- Show
    - the sidebar
    - 4 tabs: Slack, email, webhook and sms
    - list of targets and information of each target depending on the type of notification
        - Slack: Target Name, API-token
        - Email: Target Name, Email-address
        - SMS: Target Name, Phone number and country code
        - Webhook: Target Name, URL and authorization
    - New Target button
- If user clicks
    - a certain target's 3 dot icon, user can either delete or edit the target
    - any tab, show the list of targets of each chosen type
    - new target button, show create target modal.

### 10. Create Target Modal

- Show
    - input boxes for notification type and target name
    - confirm button
- If user clicks
    - notification type input box, dropdown menu for the 4 types are shown, and when user chooses one of 4 types, chosen type is shown in the box, along with additional input boxes for the chosen type
    - confirm button with empty box(es), error message is shown
    - confirm button with incorrect inputs (eg. not a phone number), error message is shown
    - confirm button with all boxes filled correctly, create target and close modal
    - outside the modal, close modal

### 11. History List Page

- Show
    - the sidebar
    - list of sent notifications according to their status (success / failure / pending), project, notification type, target and created date-time. By default, show all sent notifications by default.
- If user clicks
    - any of: Project, Type, Target or Status, filter option menu is shown, and user can set filters for each column

### 12. Message List page

- Show
    - the sidebar
    - 4 tabs: Slack, email, webhook and sms
    - list of targets and information of each target depending on the type of notification
        - Slack: Message Name, Channel, Message
        - Email: Message Name, Title, Message
        - SMS: Message Name, Message
        - Webhook: Message Name, Request Body(JSON; key and value)
    - New Message button
- If user clicks
    - a certain message’s 3 dot icon, user can either delete or edit the message
    - any tab, show the list of messages of each chosen type
    - new message button, create message modal pops up above the page.

### 13. Message Create Modal

- Show
    - dropdown menu to select the notification type
    - input box for contents of the message.
- If user clicks
    - select notification type button, show the 4 types of notification
    - confirm button with empty input box(es), show error message
    - confirm button with incorrect input (eg. not JSON), show error message
    - confirm button with all fields filled correctly, create message and close modal
    - click outside of modal, close modal.

# 3. Design Details

## 1. Frontend Details

### 1. View

![https://user-images.githubusercontent.com/55076957/198818776-41ca7cfb-8704-479a-9aa6-92d9a9f066b4.jpg](https://user-images.githubusercontent.com/55076957/198818776-41ca7cfb-8704-479a-9aa6-92d9a9f066b4.jpg)

### 2. Components

![https://user-images.githubusercontent.com/55076957/198818792-cef98b93-f9f2-49e5-9f7e-ec469ffa3e3d.PNG](https://user-images.githubusercontent.com/55076957/198818792-cef98b93-f9f2-49e5-9f7e-ec469ffa3e3d.PNG)

### 3. Dependencies

![https://user-images.githubusercontent.com/55076957/198818795-598160bc-933f-47db-9903-92e28e18803c.PNG](https://user-images.githubusercontent.com/55076957/198818795-598160bc-933f-47db-9903-92e28e18803c.PNG)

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

![https://user-images.githubusercontent.com/55076957/204077452-ac61dd02-8e3e-4019-8fb4-5c19b606b094.png](https://user-images.githubusercontent.com/55076957/204077452-ac61dd02-8e3e-4019-8fb4-5c19b606b094.png)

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

# 4. Implementation Plan

| Sprint | Page | Feature | Difficulty Level | Time | Person | Challenge |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | - | Complete backend setup. (models, urls, etc.) | 4 | 90 | 황인성 |  |
| 2 | - | Complete frontend setup. (dir settings, redux, etc.) | 4 | 90 | 황인성 |  |
| 2 | Sign In | Finish Sign In Page Functions | 4 | 30 | 정승원 |  |
| 2 | Sign Up | Finish Sign Up Page Functions | 4 | 30 | 정승원 |  |
| 3 | Sign In | Finish Page Design | 1 | 20 | 정승원 |  |
| 3 | Sign Up | Finish Page Design | 1 | 20 | 정승원 |  |
| 3 | SideBar | Finish Sidebar Functions and Design (button redirects, etc.) | 3 | 75 | 정승원 |  |
| 3 | Main Page | Complete project table, recent list and upcoming list | 3 | 120 | 정승원 |  |
| 3 | ProjectsList | Finish ProjectsList Page Functions | 2 | 60 | 이재영 |  |
| 3 | ProjectsDetails | Finish ProjectsDetails Page Functions | 2 | 60 | 이재영 |  |
| 3 | TargetsList | Finish TargetsList Page Functions | 2 | 60 | 이재영 |  |
| 3 | CreateProject | Finish CreateProject Alert Functions and Design | 3 | 75 | 김기태 |  |
| 3 | CreateTarget | Finish CreateTarget Alert Functions and Design | 3 | 75 | 김기태 |  |
| 4 | Main Page | Complete project table's view toggle | 4 | 90 | 정승원 |  |
| 4 | CreateMessage | CreateMessage Modal Function for Slack and Design | 4 | 110 | 이재영 |  |
| 4 | Message Page | Finish Tab-based Message Page Function and Design | 3 | 80 | 이재영 |  |
| 4 | SideBar | Add Sidebar Logo, User Tab (design only) and Tab Item Hover action | 3 | 80 | 정승원 |  |
| 4 | Login | Finish Frontend and Backend Tokenization (User state, Project State, Notification State) | 4 | 100 | 황인성 |  |
| 4 | Backend Reconstruction | Reconstruct Backend Table with Notification Group | 4 | 120 | 황인성, 이재영 |  |
| 4 | CreateNotification | Finish Adding Notification on Backend | 4 | 120 | 이재영, 김기태 |  |
| 4 | MultiStepForm | Finish MultiStep Function and Design (Test Required) | 4 | 100 | 이재영, 김기태 |  |
| 5 | CreateMessage | Finish CreateMessage Modal Function for remaining types and Design | 3 | 100 | 이재영 |  |
| 5 | Main Page | Complete Analysis Chart and Finish Design | 5 | 90 | 정승원 |  |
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