Accurate as of 03/22/2021

| Method | POST unjoinEvent |
| ------------ | ------------- |
| URL extension | /api/event/unjoinEvent|
| URL Parameters | - |
| Data Parameters | eventID, attendeeID|

| Method | POST joinEvent (join event as participant)|
| ------------ | ------------- |
| URL extension | /api/event/joinEvent|
| URL Parameters | - |
| Data Parameters | eventID,attendeeID|

| Method | POST getAttendedEvents (join event as participant)|
| ------------ | ------------- |
| URL extension | /api/event/getAttendedEvents|
| URL Parameters | - |
| Data Parameters | attendeeID|

| Method | POST createNewEvent |
| ------------ | ------------- |
| URL extension | /api/event/createNewEvent|
| URL Parameters | - |
| Data Parameters | title, description, startTime,endTime (Both are UTC Dates),location,creatorID |
|Note| Titles need to be unique from other events created by the same person, and the time cannot overlap with other events created by the same person|


| Method | POST update Event|
| ------------ | ------------- |
| URL extension | /api/event/updateEvent|
| URL Parameters | - |
| Data Parameters | eventID, description, title, location, startTime, endTime |

| Method | POST delete Event|
| ------------ | ------------- |
| URL extension | /api/event/deleteEvent|
| URL Parameters | - |
| Data Parameters | eventID |


| Method | POST getAllEvents (returns a list of all events)|
| ------------ | ------------- |
| URL extension | /api/event/getAllEvents|
| URL Parameters | - |
| Data Parameters | -|

| Method | POST getStudentEvents (returns a list of all events created by a specific student)|
| ------------ | ------------- |
| URL extension | /api/event/getStudentEvents|
| URL Parameters | - |
| Data Parameters | creatorID|

| Method | POST addNewClass |
| ------------ | ------------- |
| URL extension | /api/class/addNewClass|
| URL Parameters | - |
| Data Parameters | username, title,description, startTime (It's a Date), endTime (It's a Date), location, timeslots[{startTime,endTime}(Both are UTC Dates)] |
| Note| For more information, refer to the [wiki page](https://github.com/roukzz/ECSE428/wiki/Class-API)

| Method | POST addPeriodToClass |
| ------------ | ------------- |
| URL extension | /api/class/addPeriodToClass|
| URL Parameters | - |
| Data Parameters | username, classID, startTime(OfPeriod),endTime(OfPeriod) (Both are UTC Dates)] |

| Method | POST Update Class|
| ------------ | ------------- |
| URL extension | /api/class/updateClass |
| URL Parameters | - |
| Data Parameters | username, title, description, startTime (It's a Date), endTime (It's a Date), location,classID |

| Method | POST DeleteClass|
| ------------ | ------------- |
| URL extension | /api/class/deleteClass |
| URL Parameters | - |
| Data Parameters | username, classID |

| Method | POST register |
| ------------ | ------------- |
| URL extension | /api/authentication/register |
| URL Parameters | - |
| Data Parameters | username, password |

| Method | POST login|
| ------------ | ------------- |
| URL extension | /api/authentication/login|
| URL Parameters | - |
| Data Parameters | username, password |

You need an authentication token for all of these

| Method | POST get a student by username |
| ------------ | ------------- |
| URL extension | /api/student/getStudentByUsername |
| URL Parameters | - |
| Data Parameters | username |


| Method | POST add a task to an existing student |
| ------------ | ------------- |
| URL extension | /api/student/addTaskToStudent |
| URL Parameters | - |
| Data Parameters | username, title, description | 


| Method | POST update existing student task |
| ------------ | ------------- |
| URL extension | /api/student/updateStudentTask |
| URL Parameters | - |
| Data Parameters | username, title, description, taskId | 

| Method | GET get tasks of existing student |
| ------------ | ------------- |
| URL extension | /api/student/getStudentTasks |
| URL Parameters | - |
| Data Parameters | username | 


| Method | POST delete task of an existing student |
| ------------ | ------------- |
| URL extension | /api/student/deleteStudentTask |
| URL Parameters | - |
| Data Parameters | taskId, username | 

| Method | POST update time Slot of a Class |
| ------------ | ------------- |
| URL extension | /api/class/updateTimeSlotClass|
| URL Parameters | - |
| Data Parameters | username, classID, timeSID, description, location, startTime, endTime |

| Method | POST delete time Slot of a Class |
| ------------ | ------------- |
| URL extension | /api/class/deleteTimeSlotClass|
| URL Parameters | - |
| Data Parameters | username, classID, timeSID |

| Method | POST add time Slot to a Task|
| ------------ | ------------- |
| URL extension | /api/student/addTimeslotToTask|
| URL Parameters | - |
| Data Parameters | username, taskID, timeslot {description, location, startTime, endTime} |

| Method | GET get time slots of existing task |
| ------------ | ------------- |
| URL extension | /api/student/getTaskTimeslots|
| URL Parameters | - |
| Data Parameters | username, taskID | 

| Method | POST update time Slot of a Task|
| ------------ | ------------- |
| URL extension | /api/student/updateTimeSlotTask|
| URL Parameters | - |
| Data Parameters | username, taskID, timeSID, description, location, startTime, endTime |

| Method | POST delete time Slot of a Task |
| ------------ | ------------- |
| URL extension | /api/student/deleteTimeSlotTask|
| URL Parameters | - |
| Data Parameters | username, taskID, timeSID |







