# (1) - Universal Basic User Interactions
## (1.a) (Login) 
##### Use Case Description
As a GeoTask User I want to access my information by providing an authenticating factor. 

| | |
| - |:- |
| Primary Actor | User | 
| Preconditions | The user has an account |
| Postconditions | User is accessing the app from his/her profile |
| Trigger | User opens app |

##### Basic Flow
1. User Opens the app
2. User enters Login information with username and password
3. Data is authenticated with the server
4. User login is valid and proceeds to access the app
##### Alternate Flows
###### [case invalid input]
4. User login is invalid
5. Proper error prompt is shown
6. Return to step 3

##### Scheduled Release Date
[Week 9 (Apr. 16 - Apr. 22)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

## (1.b) (RequestNew)
##### Use Case Description
A requester wants to request a task, giving it a description, and optionally a location and photographs. It’s status is initially “requested”

| | |
| - |:- |
| Primary Actor | Task Requester |
| Preconditions | Task requester has task details to post and is in _any_ task list view mode |
| Postconditions | The task that the requester inputs is now in the list of tasks that everyone can see in their all menu |
| Trigger | Task requester selects the “Request New” option |

##### Basic Flow
1. User selects the “Request New” option
2. User enters task information
3. User confirms the task entry.

##### Alternate Flows
###### [case doesn't confirm]
3. User does not confirm task entry
4. Return to step 2
###### [case cancel entry]
3. User cancels their entry.

##### Scheduled Release Date
[Week 3 (Mar. 5 - Mar. 11)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

## (1.c) (ViewMyTasksAsRequester)
##### Use Case Description
As a requester, I want to view a list of my Tasks, to see the Title, Status, Bid, Description, and Photographs 

| | |
| - |:- |
| Primary Actor | Task Requester |
| Preconditions | User must be logged in and is on the main screen |
| Postconditions | User is viewing List of Assigned Tasks |
| Trigger | User selects on Task Requester view |

##### Basic Flow
1. User selects from the list of options
2. User then selects on the Task Requester option. 
3. The users requested Task are then shown to the User. 

##### Alternate Flows
###### [case filter results]
2. User then selects on the filter option. 
3. User then selects on the Task Requester option.  
4. The users filtered requested Task are then shown to the User.

##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)

***

## (1.d) (DelTask)
###### {see US 01.04.01}
##### Use Case Description
As a requester, I would like to delete a task that I have requested.

| | |
| - |:- |
| Primary Actor | Task Requester |
| Preconditions | A requester must be selecting a task that they have previously requested, and wish to delete it. The user is currently viewing a detailed view of a task |
| Postconditions | The selected task must be removed from the list of tasks |
| Trigger | The delete option was selected by the requester |

##### Basic Flow
1. The requester selects the delete option
2. The requester is prompted with a “yes/no”
3. The user selects yes
4. The task is deleted

##### Alternate Flows
###### [case no deletion]
3. The user selects no
4. the task remains as it was before the trigger

##### Scheduled Release Date
[Week 9 (Apr. 16 - Apr. 22)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)

***

## (1.e) (Logout )
##### Use Case Description
As a User, I would like to logout.

| | |
| - |:- |
| Primary Actor | End User |
| Preconditions | User is Logged in |
| Postconditions | User is on the Login Page  |
| Trigger | User Clicks on Dropdown menu then user Clicks on logout button |


##### Basic Flow
1. From the menu, the user selects the logout option
2. User is logged out then directed to the login option

##### Alternate Flows
N/A

##### Scheduled Release Date
[Week 9 (Apr. 16 - Apr. 22)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

## (1.f) (ViewAllAvailableTasks)
##### Use Case Description
A User wishes to view all of the tasks (requested, bidded, accepted by him/her, or completed for him/her).

| | |
| - |:- |
| Primary Actor | User |
| Preconditions | The user is logged in. |
| Postconditions | The user is viewing a list of all tasks. |
| Trigger | Either the user logs in or the user selects the “all tasks” option. |
##### Basic Flow
1. The user logs in and is presented with this list. 

##### Alternate Flows
###### [case from filter]
1. The user is viewing some other activity and selects the “all tasks” option
2. The user is presented with the list

##### Scheduled Release Date
[Week 3 (Mar. 5 - Mar. 11)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

## (1.g) ViewAllMapTasks
###### {see US 10.01.01, US 10.02.01, US 10.03.01}
##### Use Case Description
As a user, I want to view all tasks based on geolocation. 

| | |
| - |:- |
| Primary Actor | End User |
| Preconditions | User in on main page menu |
| Postconditions | User is viewing all tasks on the map |
| Trigger | User selects mapview |
##### Basic Flow
1. User is in the list of options
2. User then selects on the mapview option
3. The map with all tasks is displayed

##### Alternate Flows
###### [case from search filter]
2. User selects filter option
3. User then selects on the mapview option
4. User applies filters
5. The map with tasks is displayed

##### Scheduled Release Date
[Week 9 (Apr. 16 - Apr. 22)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)

***
# (2) - Task Interactions
## (2.a) (ViewTaskDetail)
###### {see US 01.01.01, US 02.01.01, US 01.03.01}
##### Use Case Description
As a user, I want to view details of a task: title, description, status, lowest bid, location, photographs, requester, ...

| | |
| - |:- |
| Primary Actor | User |
| Preconditions | A user must be logged in and viewing the task list |
| Postconditions | User is viewing details of a task |
| Trigger | User selects a task from the task list |
##### Basic Flow
1. User selects a task from the task list
2. User is then brought to the page for the selected task

##### Alternate Flows
N/A

##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

## (2.b) (EditTaskDetail)
###### {see US 01.03.01}
##### Use Case Description
As a task requester, I want to edit the details for any one of my tasks.

| | |
| - |:- |
| Primary Actor | Task Requester |
| Preconditions | A user must be logged in and viewing the task |
| Postconditions | Edits are applied |
| Trigger | User selects selects edit on a task  |
##### Basic Flow
1. User selects edit option on a task
2. User is brought to an edit screen
3. user makes modifications
4. Modifications are validated
5. User is returned to the task view with modified information

##### Alternate Flows
###### [case invalid input]
4. Modifications are not valid
5. A prompt is shown to the user
6. Return to step 3

##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

# (3) - User Profile Interactions
## (3.a) (Profile Registration)
Use Case Description
As a user, I would like to create an account to use GeoTask. I would like to provide a unique username, and my contact information. I would like to have my account protected by an authenticating factor. 

| | |
| - |:- |
| Primary Actor | End User |
| Preconditions | User does not have an account and is on login screen |
| Postconditions | User is directed to the main page |
| Trigger | User selects create account |
##### Basic Flow
1. User selects Create a new account option in the start screen
2. User then enters a unique username, and provides contact information and the user provides a password
4. The user information is then verified
5. User input is valid
6. The account is created

##### Alternate Flows
###### [case invalid input]
5. User input is not valid
6. Return to step 2.
###### [case cancel creation]
6. User decides to hit cancel button

##### Scheduled Release Date
[Week 3 (Mar. 5 - Mar. 11)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

## (3.b) (EditProfile)
##### Use Case Description
As a user, I want to view and edit details on my profile

| | |
| - |:- |
| Primary Actor | User |
| Preconditions | A user must be logged in and is viewing the menu |
| Postconditions | Changes made to profile should be saved to the server |
| Trigger | User selects ‘Profile’ from the menu |
##### Basic Flow
1. User selects profile from the menu and is taken to a page where they can view profile details
2. The user selects then selects edit and is taken to a page where they can edit details of their profile
3. The user then selects save to save data to the server
4. The user is returned to the page of profile details

##### Alternate Flows
###### [case user retracts changes]
3. User selects cancel and the changes are then not saved to the server 
4. The user is returned to the page of profile details and the old data persists

##### Scheduled Release Date
[Week 9 (Apr. 16 - Apr. 22)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

## (3.c) (ViewAnotherProfile)
##### Use Case Description
A User wants to view another person’s profile.

| | |
| - |:- |
| Primary Actor | User |
| Preconditions | The User is viewing a task of _any_ kind. |
| Postconditions | The user is viewing the profile they select. |
| Trigger | The user clicks on the name of another user. |
##### Basic Flow
1. The user is viewing a task 
2. selects the requester name _or_ selects a bidder’s name from a list of bids
3. The user is now viewing the profile of the selected user

##### Alternate Flows
N/A

##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***
# (4) - Searching Interactions
## (4.a) (Search)
##### Use Case Description
A User wants to add filters to the list of tasks to view tasks more specifically

| | |
| - |:- |
| Primary Actor | User |
| Preconditions | The User is viewing the list of tasks. |
| Postconditions | The user is viewing the list of tasks where the tasks contain all the keywords and have matching status to the one provided by the user. |
| Trigger | The user selects the “filters” option. |
##### Basic Flow
1. The user is viewing the task list
2. The user selects the filters option
3. The user enters they keywords they wish to filter the list for
4. The user and selects a status to filter for
5. The user applies the filter
6. The user is given a view of the list displayed with the correct filter

##### Alternate Flows
###### [case cancel filters]
5. The user decides to cancel
6. The user returns to view the list which has not changed
##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)

***

## (4.b) (SearchByDistance)
##### Use Case Description
A User wants to filter the list of tasks by distance from them.

| | |
| - |:- |
| Primary Actor | User |
| Preconditions | The User is viewing the list of tasks. |
| Postconditions | The user is viewing the list of tasks where the tasks have less or equal distance to the range entered. |
| Trigger | The user selects the “filters” option. |
##### Basic Flow
1. The user is viewing the task list
2. The user selects the filters option
3. The user enters the range they wish to filter for
4. The user applies the filter
5. The list is now displayed with the correct filter to the user
##### Alternate Flows
###### [case cancel filter]
4. The user decides to cancel
5. The user returns to view the list which has not changed
##### Scheduled Release Date
[Week 9 (Apr. 16 - Apr. 22)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)

***
# (5) - Task Bidding Interactions
## (5.a) (Bid)
###### {see US 05.01.01}
##### Use Case Description
As a task provider, I want to make a bid on a given task with status: requested or bidded using a monetary amount

| | |
| - |:- |
| Primary Actor | Task Provider |
| Preconditions | The user is currently viewing the details of a bid |
| Postconditions | A notification is sent to the requester, the task appears in the providers list |
| Trigger | The user chooses to add bid |
##### Basic Flow
1. The user chooses to add bid
2. The user is given a prompt to enter information (amount, optional description...)
3. User enters information
4. Information is valided
5. Internal information is updated
6. User is returned to main screen

##### Alternate Flows
###### [case invalid input]
4. Information is invalid
5. A prompt is shown
6. Return to step 3

##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)

***

## (5.b) (ViewMyBiddedTasks)
###### {see US 05.02.01}
##### Use Case Description
A Provider wants to view tasks that they have bidded on.

| | |
| - |:- |
| Primary Actor | Provider |
| Preconditions | The provider is viewing the list of tasks. |
| Postconditions | The provider is viewing the list of tasks which they have previously bidded on. |
| Trigger | The user selects the “provider view” option. |
##### Basic Flow
1. The provider is viewing the task list and selects the provider view option
2. The list now displays only the tasks which have been bidded on by the provider
##### Alternate Flows
N/A

##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)

***

## (5.c) (ViewMyTasksWhichHaveBids)
###### {see US 01.02.01, US 05.04.01}
##### Use Case Description
A Requester wants to view tasks that they have bidded on.

| | |
| - |:- |
| Primary Actor | Requester |
| Preconditions | The requester is viewing the list of tasks. |
| Postconditions | The requester is viewing the list of tasks which they have requested and have been bidded on. |
| Trigger | The user selects the “requester view” option and applies the filter for status = bidded. |
##### Basic Flow
1. The requester is viewing the task list and selects the requester view option
2. The list now displays only the tasks which have been requested by the requester
3. The user then selects “filters” 
4. The user applies the filter for status = bidded
5. The list now displays only the requesters tasks which have been bidded on
##### Alternate Flows
###### [case cancel filters]
4. The requester decides to cancel the search after going into requester view. They do not apply any filter or cancel a filter.
5. The list remains a list of only requests made by the requester (not necessarily bidded on).

##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)

***

## (5.d) (ViewBidsOnTask)
###### {see US 05.05.01}
##### Use Case Description
As a task requester, I want to view the bids on one of my tasks

| | |
| - |:- |
| Primary Actor | Task Requester |
| Preconditions | User has tasks and has navigated to the lists of tasks and selected to view the details on one of the tasks. |
| Postconditions | The requester is presented with a list of bids on the task that was selected. |
| Trigger | The user has clicked on the “Bid List” option |
##### Basic Flow
1. The user clicks on bid list
2. The list of bidders is shown

##### Alternate Flows
###### [case return to list]
3. The user hits the back button

##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
 
***

## (5.e) (AcceptBid)
###### {see US 02.02.01, US 05.06.01}
##### Use Case Description
As a task requester, I want to accept a bid on one of my tasks

| | |
| - |:- |
| Primary Actor | Task Requester |
| Preconditions | The user is currently viewing the list of bidders |
| Postconditions | The task is no longer visible in searches, The task appears in the task providers task list |
| Trigger | The user has clicked on a bid |
##### Basic Flow
1. The user clicks on bid
2. A prompt appears to the user
3. The user accepts bid
4. The task is now assigned to the task provider and the state of the task has changed to accepted
##### Alternate Flows
###### [case decline bid, select other]
3. The user declines
4. The user clicks on another provider
5.The task is now assigned to the task provider and the state of the task has changed to accepted

##### Scheduled Release Date
[Week 9 (Apr. 16 - Apr. 22)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

## (5.f) (DeclineBid)
###### {see US 02.02.01, US 05.07.01}

##### Use Case Description
 As a task requester, I want to decline a bid on one of my tasks

| | |
| - |:- |
| Primary Actor | Task Requester |
| Preconditions | The user is currently viewing the list of bidders |
| Postconditions | The bid no longer appears in the bid list |
| Trigger | The user has clicked on a bid |
##### Basic Flow
1. The user clicks on bid
2. A prompt appears to the user
3. The bid no longer appears in the list of bids
##### Alternate Flows
n/a

##### Scheduled Release Date
[Week 9 (Apr. 16 - Apr. 22)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***
# (6) - Task Assignment Interactions
## (6.a) (ViewMyAcceptedTasksAsProvider)
###### {see US 06.01.01}

##### Use Case Description
As a task provider, I want to view a list of tasks I am assigned to

| | |
| - |:- |
| Primary Actor | Task Provider |
| Preconditions | User has a filter selected for showing only active tasks and is viewing the list |
| Postconditions | User is viewing active tasks |
| Trigger | User selects Task Performer from  list of options after having a filter that only shows active tasks applied |

##### Basic Flow
1. User selects from the list of options
2. User then selects on the filter option
3. The user selections the active option
4. The user then selects on the Task provider option in the list of options
5. The task performers active jobs are then shown
##### Alternate Flows
###### [case #nofilter]
Skip step 3.

##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

## (6.b) (ViewMyAssignedTasksAsRequesters)
###### {see US 06.02.01}
##### Use Case Description
As a Task Requester, I want to view a list of my tasks with status assigned

| | |
| - |:- |
| Primary Actor | Task Requester |
| Preconditions | User is on main menu screen |
| Postconditions | User is viewing list |
| Trigger | User selects to change view |
##### Basic Flow
1. User selects from the list of options
2. User then selects on the requester view option
3. The task requesters tasks will be shown
##### Alternate Flows
4. The task requester may filter the options which will alter the search results

##### Scheduled Release Date
[Week 6 (Mar. 26 - Apr. 01)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***
# (7) - Task Completion Interactions
## (7.a) (ChangeStatusComplete)
###### {see US 07.01.01, US 01.03.01}

##### Use Case Description
As a Task requester, i want to change one of my accepted tasks status to complete

| | |
| - |:- |
| Primary Actor | Task requester |
| Preconditions | User is logged in, user is on the main menu |
| Postconditions | Task requesters task will be changed status to completed  |
| Trigger | Task requester selects edit option and changes status to completed |
##### Basic Flow
1. User selects on the list of options
2. User then selects on the task requester option
3. The user selects the task they wish to update to completed
4 The user then edits the task to completed
5. The task will now be shown to be completed
##### Alternate Flows
N/A
##### Scheduled Release Date
[Week 9 (Apr. 16 - Apr. 22)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***

## (7.b) (ChangeStatusNotComplete)
###### {see US 07.02.01, US 01.03.01}
##### Use Case Description
As a task requester, i want to change one of my accepted tasks back to bidding

| | |
| - |:- |
| Primary Actor | Task requester |
| Preconditions | User is logged in, user is on the main menu |
| Postconditions | Task requesters task will be changed status to bidding |
| Trigger | Task requester selects edit option and changes status to bidding |
##### Basic Flow
1. User selects on the list of options
2. User then selects on the task requester option
3. The user selects the task they wish to update to bidding
4. The user then edits the task to bidding
5. The task will now be shown to be bidding
##### Alternate Flows
N/A
##### Scheduled Release Date
[Week 9 (Apr. 16 - Apr. 22)](https://github.com/CMPUT301W18T23/GeoTask/wiki/Feature-Release-Schedule)
***
