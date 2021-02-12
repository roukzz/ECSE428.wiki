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

| Method | GET get a student by username |
| ------------ | ------------- |
| URL extension | /api/student/getStudentByUsername |
| URL Parameters | - |
| Data Parameters | username |


| Method | POST add a task to an existing student |
| ------------ | ------------- |
| URL extension | /api/student/addTaskToStudent |
| URL Parameters | - |
| Data Parameters | username, title, description | 


| Method | PUT update existing student task |
| ------------ | ------------- |
| URL extension | /api/student/updateStudentTask |
| URL Parameters | - |
| Data Parameters | username, title, description, taskId | 

| Method | GET get tasks of existing student |
| ------------ | ------------- |
| URL extension | /api/student/getStudentTasks |
| URL Parameters | - |
| Data Parameters | username | 


| Method | DELETE delete task of an existing student |
| ------------ | ------------- |
| URL extension | /api/student/deleteStudentTask |
| URL Parameters | - |
| Data Parameters | taskId, username | 





