# Requirements and Specifications

# **Document Revision History**

- `Rev. 1.0 2022-10-15` - initial version
- `Rev. 1.1 2022-11-04` - after mid presentation
- `Rev. 1.2 2022-11-26` - Sprint 4
- `Rev. 1.3 2022-12-09` - Sprint 5

# 1. **Project Abstract**

- NotiManager is a web service built to help users send notifications to more significant numbers of targets conveniently. Our service is looking to provide our customers with a reliable and easy-to-use notification system.
- More specifically, our service is a universal notification system that allows customers to send web push, emails, webhooks, and such to external targets at any time on their demand using multiple protocols for server environments. We will also implement a dead letter queue as storage for messages that failed to be delivered.
- In addition, we also provide two additional features that directly help our customers build their content. We are to implement a feature that suggests texts, where our customers can get help while writing messages as an option to complete a sentence with a single click, simplifying the creation problem into selection.
- Finally, we show data analysis results to our customers. When our customers use templates from our suggestions, their users’ replies will be collected by our APIs. Using the data collected, we will show stats to our customers that are potentially very useful to them.

# 2. **Customers**

- NotiManager is available for anybody who needs to send messages to many recipients.
- In detail, this includes, but is not limited to:
    - Businesses that require their employees to stay connected to their teams
    - Small teams working on B2C products with their resources put on business features
    - Schools and Universities to keep their staff and students informed with updated information
    - Individuals who are looking to promote something to the public

# 3. **Competitive Landscape**

- Following the trend of rapid growth in the software industry, we have found that there are numerous notification systems already in service *(OneSignal, LeanPlum, Pushbots)*. However, these services are specialized to certain types of customers, and certain types of target recipients. Also, as a customer, because there are so many types on the market, it is difficult for them to find the very best system that suits their needs. Our product aims to unify these into one service so that it is easier for customers to find and use a universal, but simple and reliable notification system. Our customers will only need to choose their desired type of message and target with a few clicks. Another advantage of a universal system is that it can become the foundation for newer ideas and developments. For example, we can work with people who constantly build new templates for our customers to use.
- Plus, although notification itself is a must-have feature, it isn’t the main concern for businesses. Their interest lies heavier on other factors such as reliability, efficiency, and reusability. Our goal is to satisfy the interests of our customers by improving reliability and suggesting templates through the features we have mentioned above. Ultimately building an efficient system responsible for multiple issues that are brought up by the customers.

# 4. User Stories

## 4-1. Authorization

### 4-1-1. Sign Up (Create Account)

<img width="300" alt="image" src="[https://user-images.githubusercontent.com/35989106/201512694-9a23924d-0e29-47d9-8148-927cdaf2cc06.png](https://user-images.githubusercontent.com/35989106/201512694-9a23924d-0e29-47d9-8148-927cdaf2cc06.png)">

- **Actors**: Users who want to join our service
- **Precondition**: The user has not created his/her account yet
- **Trigger**: User clicks `Sign Up` button on the Login page
- **Scenario**:
    - Sign Up:
        1. The user is directed to the Login page
        2. The user clicks `Sign Up` on the Login page and is redirected to the Sign-Up page
        3. The page displays Username, Email, Password, and Password-Confirm forms, as well as the `Confirm` and `Cancel` buttons
        4. The user fills up the required fields: Username, Email, Password, and Password-Confirm
        5. The user clicks the `Sign Up` button
- **Exceptions**
    - The user does not fill out all the required fields
    - User filled email or username is already registered to the service
    - Password and Password-Confirm fields do not match
- **Acceptance Test**:
    - If email and username are not already registered in the service, a new user account must be generated
    - The user should be redirected to the login page

### 4-1-2. Sign In (Login)

<img width="300" alt="image" src="[https://user-images.githubusercontent.com/35989106/201512582-7d5be85a-87b0-4fff-9015-6b78bf4ec29b.png](https://user-images.githubusercontent.com/35989106/201512582-7d5be85a-87b0-4fff-9015-6b78bf4ec29b.png)">

- **Actors**: Users already signed up for the service
- **Precondition**: The user has already created his/her account in the past
- **Trigger**: The user clicks `Login` button on the Login page.
- **Scenario**:
    - Sign In:
        1. The user is directed to the Login page
        2. The page displays Username and Password forms, as well as the `Sign up` , `Confirm` and `Cancel` buttons
        3. The user fills up the required fields: Username and Password
        4. The user clicks the `Login` button
- **Exceptions:**
    - The user does not fill out the fields
    - The user fills in an incorrect id or password
- **Acceptance Test**:
    - If the user fills in the correct id and password combination, the user successfully logs in and is redirected to the main page

## 4-2. Main Page

### 4-2-1. View Main Page

<img width="1000" alt="image" src="[https://user-images.githubusercontent.com/35989106/201513307-d4263756-f5cd-49ed-a397-ccc6dcf61e58.png](https://user-images.githubusercontent.com/35989106/201513307-d4263756-f5cd-49ed-a397-ccc6dcf61e58.png)">
<img width="1000" alt="image" src="[https://user-images.githubusercontent.com/55076957/204077626-bc9e5651-b857-4030-aa9c-fd6c36381ad9.png](https://user-images.githubusercontent.com/55076957/204077626-bc9e5651-b857-4030-aa9c-fd6c36381ad9.png)">
<img width="1000" alt="image" src="[https://user-images.githubusercontent.com/55076957/204077624-7ff070ec-36ec-4072-9a4b-4cc114929757.png](https://user-images.githubusercontent.com/55076957/204077624-7ff070ec-36ec-4072-9a4b-4cc114929757.png)">

- **Actors**: Users
- **Precondition**: The user must be logged in
- **Triggers**:
    - The user successfully logs in
    - The user clicks the `Home` button on the sidebar
- **Scenario**:
    - Main Page:
        1. The page displays:
            - App logo, `User`, `Home`, `Projects` , `Targets`, `Messages`, `Templates` , `History`, `logout` buttons on the sidebar
            - Table of projects and view toggle button
            - List of upcoming notifications
            - Simplified analysis of notifications in the past
            - List of recently sent notifications
- **Exceptions**:
    - None
- **Acceptance Test:**
    - The sidebar with buttons, the projects table, the list of upcoming notifications, the simple analysis, and the list of recent history are displayed correctly

### 4-2-2. MultiStep Form Page

<img width="1000" alt="image" src="[https://user-images.githubusercontent.com/55076957/204078263-9b45bce1-578f-4397-babe-60c4e27edf44.png](https://user-images.githubusercontent.com/55076957/204078263-9b45bce1-578f-4397-babe-60c4e27edf44.png)">
<img width="1000" alt="image" src="[https://user-images.githubusercontent.com/55076957/204078313-6783f0b7-c856-4695-aacb-7e02f704c2b4.png](https://user-images.githubusercontent.com/55076957/204078313-6783f0b7-c856-4695-aacb-7e02f704c2b4.png)">
<img width="1000" alt="image" src="[https://user-images.githubusercontent.com/55076957/204078325-c0cc356d-38f8-457c-968a-ea95bfd3adfc.png](https://user-images.githubusercontent.com/55076957/204078325-c0cc356d-38f8-457c-968a-ea95bfd3adfc.png)">

- **Actors**: Users
- **Precondition**: The user must be logged in and have created 1 or more projects
- **Triggers**:
    - The user successfully logs in
    - The user clicks the `New Notification` button on one of the projects
- **Scenario**:
    - MultiStep Form Page:
        1. The page displays:
            - Message, target user, notification create page for each stage and, show each create page's required fields
                - Stage #1 Create Message
                - Stage #2 Create Target User
                - Stage #3 Create Notification
            - Back button and next button
- **Exceptions**:
    - The user does not provide input for the required fields
- **Acceptance Test:**
    - The stage steppers, back button, next(finish) button, respective create pages are displayed correctly

## 4-3. Projects

### 4-3-1. Create Project

<img width="860" alt="image" src="[https://user-images.githubusercontent.com/35989106/201512762-d85d3c05-aeb2-42ba-a48b-61fa4ea4e557.png](https://user-images.githubusercontent.com/35989106/201512762-d85d3c05-aeb2-42ba-a48b-61fa4ea4e557.png)">

- **Actors**: Users
- **Precondition**: The user must be logged in
- **Triggers**:
    - The user clicks the `New Project` button on the projects page
    - The user clicks the `New Project` button (*or the plus button depending on the design*) on main page
- **Scenario**:
    - Create Project:
        1. The page displays Name, ProjectType fields, and the `CONFIRM` button
        2. The user fills up the required fields: Name and Project Type
        3. The user clicks the `CONFIRM` button
- **Exceptions**:
    - The user does not select the required fields
    - The user already created a project with the same name filled up in the Name field
- **Acceptance Test**:
    - A new project with the name entered is created

### 4-3-2. View Projects

<img width="1000" alt="image" src="[https://user-images.githubusercontent.com/35989106/201512787-ead46cb2-cf1e-471e-90fd-fcfc9777e4b5.png](https://user-images.githubusercontent.com/35989106/201512787-ead46cb2-cf1e-471e-90fd-fcfc9777e4b5.png)">

- **Actors**: Users
- **Precondition**: The user must be logged in and have created 1 or more projects
- **Trigger**: The user clicks `Projects` button on the sidebar
- **Scenario**:
    - View Projects:
        1. The page displays a list of projects with its name, type of project (type of target users), and the most recently sent notification
- **Exception**:
    - The user has no projects created yet
- **Acceptance Test:**
    - The list is displayed correctly

### 4-3-3. View Project Detail (Notification History)

<img width="1000" alt="image" src="[https://user-images.githubusercontent.com/35989106/201512837-cd11feb0-efb7-4a82-b5b1-b5d88a4fe164.png](https://user-images.githubusercontent.com/35989106/201512837-cd11feb0-efb7-4a82-b5b1-b5d88a4fe164.png)">

- **Actors**: Users
- **Precondition**: The user must be logged in and have created 1 or more projects
- **Trigger**: User clicks project name link
- **Scenario**:
    - View Project Detail:
        1. The page displays:
            - The list of sent (past) notifications
                - Id, Type, Status, Message, Reserved At
            - The list of reserved (future) notifications
                - Fields are identical
            - The `Create Notification` button
- **Exceptions**:
    - The user has no notifications sent in the past
    - The user has no notifications reserved
- **Acceptance Test**:
    - The page is displayed correctly

### 4-3-4. Create New Notification

<img width="1000" alt="image" src="[https://user-images.githubusercontent.com/35989106/201512827-3afa967e-4e74-4b54-8728-1db4eac7104e.png](https://user-images.githubusercontent.com/35989106/201512827-3afa967e-4e74-4b54-8728-1db4eac7104e.png)">
( More fields and steps should be added including TargetUser / Message Creation )

- **Actors**: Users who want to send notifications
- **Precondition**: The user must be logged in and have created 1 or more projects
- **Trigger**: The user clicks on the `New Notification` button on the project detail page
- **Scenario**:
    - Create New Notification:
        1. The page displays
            - Notification type, target user, and message fields
            - Content fields (depends on the template chosen)
            - `CONFIRM` button
        2. The user selects the notification type
        3. The user selects the target user
        4. The user selects message
- **Exceptions**
    - The user does not select the required fields
- **Acceptance Test**:
    - A new notification with entered data is created
    - Notification enters queue
    - Notification will be sent at the scheduled time
    - Depending on the project type, the notification must vary

## 4-4. Targets

### 4-4-1. View and Manage Target User List

<img width="1000" alt="image" src="[https://user-images.githubusercontent.com/35989106/201512868-0433556b-334f-4d83-a3c8-88930f5437c3.png](https://user-images.githubusercontent.com/35989106/201512868-0433556b-334f-4d83-a3c8-88930f5437c3.png)">

<img width="801" alt="image" src="[https://user-images.githubusercontent.com/35989106/201512889-af23d049-7e10-410e-bcd7-c9e5c2ba2d35.png](https://user-images.githubusercontent.com/35989106/201512889-af23d049-7e10-410e-bcd7-c9e5c2ba2d35.png)">

- **Actors**: Users
- **Precondition**: The user must be logged in and have created 1 or more projects
- **Trigger**: User clicks `Targets`button on the sidebar
- **Scenarios**:
    - View Target User List:
        1. The page displays a list of target users with sending types. The target user has the data required for sending according to the sending type
    - Delete existing users in the list:
        1. The user checks the checkboxes of the users he/she wants to remove from the list
        2. The user clicks `Delete` button
    - Add new user(s) to the list:
        1. The user clicks `Add` button
        2. The page displays an alert with fields
        3. The user fills in information about the user(s) he/she wants to add. (sending type, name, target address)
        4. The user clicks `Confirm` button within the alert
- **Exceptions**:
    - The user clicks the delete button without any checkboxes checked
    - The user does not fill up the required fields in the add user(s) alert
- **Acceptance Test**:
    - The target user list is displayed correctly
    - The target user is deleted successfully (DB and page)
    - The target user is added successfully (DB and page)

## 4-5. History

### 4-5-1. View All Notification Histories

- **Actors**: Users
- **Precondition**: The user must be logged in and have created 1 or more projects
- **Triggers**: The user clicks on the `History` button on the sidebar
- **Scenario**:
    - View Project Detail:
        1. The page displays:
            - The list of sent (past) notifications
                - Success/Failure, Project Name, Title, Targets, Content, Date/Time
            - The list of reserved (future) notifications
                - Title, Project Name, Targets, Content, Date/Time
- **Exceptions**:
    - The user has had no notifications sent in the past
    - The user has no notifications reserved
- **Acceptance Test:**
    - The page is displayed correctly

## 4-6. Messages

### 4-6-1. View and Manage Message List

<img width="1439" alt="Message Page Tabs" src="[https://user-images.githubusercontent.com/55076957/204076830-f8648379-0ff6-463b-91e7-db9f584cb6ee.png](https://user-images.githubusercontent.com/55076957/204076830-f8648379-0ff6-463b-91e7-db9f584cb6ee.png)">

<img width="1440" alt="MessageCreateModal Type" src="[https://user-images.githubusercontent.com/55076957/204076838-04d991be-bed5-48af-a1ef-b114c579abc3.png](https://user-images.githubusercontent.com/55076957/204076838-04d991be-bed5-48af-a1ef-b114c579abc3.png)">

<img width="1439" alt="MessageCreateModal HelperText" src="[https://user-images.githubusercontent.com/55076957/204076843-fcb961f1-464d-4b71-a69b-79c56dac7c96.png](https://user-images.githubusercontent.com/55076957/204076843-fcb961f1-464d-4b71-a69b-79c56dac7c96.png)">

- **Actors**: Users
- **Precondition**: The user must be logged in
- **Trigger**: User clicks `Messages`button on the sidebar
- **Scenarios**:
    - View Messages List:
        1. The page displays a list of messages and their related data according to its respective notification type.
    - Delete existing messages in the list:
        1. The user checks the checkboxes of the messages he/she wants to remove from the list
        2. The user clicks `Delete` button
    - Add new user(s) to the list:
        1. The user clicks `New Messages` button
        2. The page first displays MessageCreate modal to choose type of the notification which then user clicks.
        3. According to the chosen type of notification, different MessageCreate Modal is created where user inputs the required fields
        4. The user clicks `Confirm` button of the modal
- **Exceptions**:
    - The user clicks the delete button without any checkboxes checked
    - The user does not fill up the required fields in the MessageCreate modal
- **Acceptance Test**:
    - The messages list is displayed correctly
    - The message is deleted successfully (DB and page)
    - The message is added successfully (DB and page)

# 5. User Interface Requirements

1. Login Page:
    - Email/Username Form
    - Password Form
    - Login Button
    - Sign Up Button
2. Sign Up Page:
    - Email Form
    - Username Form
    - Password Form
    - Password Confirm Form
    - Sign Up Button
3. Background:
    1. Sidebar
        - Home Button
        - Projects Button
        - Targets Button
        - Templates Button
        - History Button
    2. Separate Pages:
        1. Main Page (Home)
            - Projects Table
            - New Project Button
            - Recent Notifications List
            - Upcoming Notifications List
            - Simplified Analysis Chart
        2. Projects Page
            1. Projects Main Page
                - Projects Table
                - New Project Button
            2. Project Details Page
                - Sent Notifications List
                - Reserved Notifications List
                - New Notification Button
        3. Targets Page
            - Target Users List
            - Add Target(s) Button
            - Remove Target(s) Button
        4. Templates Page
            - Templates List
            - Filter Button
        5. History Page
            - Sent Notifications List

Figure 1. User Interface Draft (created with Miro)

![https://user-images.githubusercontent.com/55076957/199636551-c89404cf-5e19-4193-a8fa-4bf8862dad30.jpg](https://user-images.githubusercontent.com/55076957/199636551-c89404cf-5e19-4193-a8fa-4bf8862dad30.jpg)