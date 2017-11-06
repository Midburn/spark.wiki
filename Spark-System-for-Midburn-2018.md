# Spark Modules
The Spark is the main BurnOS kernel.
Its group modules to create a full working Burn Event.

## User Management
The spark manage all the Burn Organization users. The Authenticate method is done thru external systems that holds the burn profiles (on MIDBURN event, the drupal billing system is the main profile system). 
### The flow
Once a user is logged into the system, the spark check 

### Event Manager-
The Event manager, is an editor to manage the events and its properties.
Each burn event has a start date, and end date, and additional parameters of the groups 

Create a new event
Setting event properties:
Event name
Event start time, event end time
Tickets id for events
Enable/Disable group type for events.
Camps Groups
Department Groups
Art Installation Groups
Start date + end date to create new Camps
For each group, files schema for upload, and date + time to upload.

Camps (Groups)-

Define group types: Camps / Department / Art_Installation
Who has the ability to add to group:
For departments, copy departments from event
For Art Installation, load art installations from dreams db.
For Camps , By the date.
User who login and manager of last year camps, can copy the camp from last year, with all the values of the users in the camp (without registration).
Groups can have option to upload files.
Content Calendar to specify the content during the event.

