# High Level Context Diagram

<img width="3000" height="800" alt="hlacv2" src="https://github.com/user-attachments/assets/f374b508-f8f4-40e9-aef9-fd873f6a8318" />

# User Personas

## Admin User

The Admin User’s primary goal is to create a household and onboard members quickly, then keep chores and expenses organized in a way that feels fair, transparent, and easy to follow. They reduce conflict by setting clear rules, maintaining visibility into balances and responsibilities, and stepping in when disputes happen. In the app, the Admin sets up the household name, defaults, and rules, invites or removes members, approves join requests, and assigns roles. They create chore categories, define recurring schedules, assignments, and rotations, and also configure expense categories, splitting rules, and default payment methods. The Admin regularly reviews the household dashboard to monitor balances, overdue chores, and pending approvals, and resolves issues by editing or voiding incorrect expenses, reassigning chores, and correcting history with a clear reason. They also configure notifications such as overdue reminders, payment nudges, and upcoming deadline alerts. 
From a permissions perspective, the Admin has full access to household settings and member roles, can create, edit, or delete household-wide chore and expense rules, can override assignments and close or reopen chores, can approve, reject, or flag suspicious or duplicate expenses, and has visibility into the household activity log showing who changed what and when.

## Roommates
The Roommate’s primary goal is to join a household quickly and manage shared living responsibilities without confusion or conflict. They want their share of expenses to be accurate and easy to pay on time, and they want chores to be assigned fairly with clear due dates so everyone contributes equally. In the app, a roommate joins the household through an invite link or code, keeps their profile updated, and regularly checks their personal dashboard to see balances owed, upcoming chores, and deadlines. They contribute to household finances by adding shared expenses when needed, choosing the split type (equal, custom, or percentage), viewing the real-time “who owes whom” summary, and marking payments as paid. On the chores side, they create or accept assigned chores, update progress, complete chores by due dates, and request reassignment if they are unavailable. They stay coordinated through group and private chat, and may optionally upload proof of payment or chore completion as a future enhancement. 
In terms of permissions, roommates can view the household dashboard, manage their own expenses if allowed by household rules, mark their own payments as paid, update the status of chores assigned to them, request chore reassignment, and send or receive messages, but they cannot change household-wide rules, manage member roles, or remove other members, as those controls are reserved for the Admin.

# Epics

## User & Account Management

Users can register for an account with a username and password. They can log in to the application using their account and also reset their passwords if they forget their credentials. Users can also create/edit their profile and add a profile picture. Users may also deactivate their account temporarily or permanently delete their account.

* As a new user, I want to register for an account using my email and password so that I can start using the app
* As an existing user, I want to log in so that I can see my chores and balances
* As a user, I want to be able to reset my password so that I can change it if I ever forget my credentials
* As a user, I want to create and maintain a profile so that my roommates know who I am
* As a user, I want to log out securely so that no one else can access my account on a shared device
* As a user, I want to deactivate my account so that I can temporarily stop using the app without losing my data
* As a user, I want to delete my account, so that I can permanently remove my data if needed
* As a user, I want to be able to register and log in with an existing Social Account so that login is convenient
* As a user, I want to set up MFA so that my account is secure

## Household Creation and Management

Admin users can create and manage a household. General users (roommates) can join households through invites and view other roommates and their profiles.

## Expense Tracking & Splitting

Users can add shared expenses and split them evenly or in a custom way amongst roommates.

## Chore Management

Users can create household tasks and assign them to roommates. They can also track the tasks for completion. 

## Shared Calendar and Scheduling

Users can view and manage chores, payments, and events through a shared calendar that they can all view. It helps users to allocate their time better with other commitments.

## Messaging (Private & Group)

Users can communicate through private and group messaging within their household. It helps them interact between each other about the chores, payments and other issues.

## Notifications & Reminders

Users are notified about any new payments, pending chores and other important updates. 

## Dashboard & Insights

Users can use the dashboard to view a brief summary about all the balances, tasks and pending chores. 

## Settings & Preferences

Users can use the settings to change their preferences and account settings. It helps in personalisation for all the users.
