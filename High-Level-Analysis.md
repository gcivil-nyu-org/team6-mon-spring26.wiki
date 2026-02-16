# High Level Context Diagram

<img width="3000" height="800" alt="hlacv2" src="https://github.com/user-attachments/assets/f374b508-f8f4-40e9-aef9-fd873f6a8318" />

# User Personas

## Admin User

### Primary Goals, Key Responsibilities, Key Actions in the App

* Create a household and onboard members quickly
* Keep chores and expenses organized, fair, and transparent
* Reduce conflicts by enforcing clear rules and visibility
* Household setup, configuration, and governance
* Member management and role/permission control
* Creating templates/rules for chores and expenses
* Create household, set household name, defaults, and rules
* Invite/remove members, approve join requests, assign roles
* Create chore categories, recurring schedules, assignments, and rotations
* Create expense categories, splitting rules, and default payment methods
* View household dashboard: balances, overdue chores, pending approvals
* Resolve disputes: edit/void expenses, reassign chores, correct history with reason
* Configure notifications: overdue reminders, payment nudges, upcoming deadlines

### Permissions & Controls

* Full access to household settings and member roles
* Ability to create/edit/delete household-wide chores and expense rules
* Ability to override assignments and close/reopen chores
* Ability to approve, reject, or flag suspicious/duplicate expenses
* Visibility into household activity log (who changed what and when)

## Roommate
### Primary Goals, Key Responsibilities, Key Actions in the App

* Join a household via invite link or code
* Manage personal share of expenses accurately and on time
* Complete assigned chores and maintain fairness
* Stay informed about household updates and responsibilities
* Pay assigned expense portions promptly
* Complete assigned chores by their due dates
* Keep profile information up to date
* Participate in household communication and coordination
* View personal dashboard (balances owed, upcoming chores, deadlines)
* Add shared expenses 
* Select split type when adding expenses (equal/custom/percentage)
* View real-time “who owes whom” summary
* Mark payments as paid
* Create, accept, or complete assigned chores
* Request chore reassignment when unavailable
* View shared household calendar
* Participate in group and private chat
* Upload proof of payment or chore completion (MLP feature)

### Permissions & Controls

* View household dashboard (balances, chores, deadlines)
* Create and edit their own expenses (if allowed by household rules)
* Mark their own payments as paid
* Mark assigned chores as in progress or completed
* Request chore reassignment
* Send and receive group/private messages
* View household activity related to their actions
* Cannot modify household-wide rules or remove other members (Admin-only)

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
