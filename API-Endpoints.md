| Method | POST register |
| ------------ | ------------- |
| URL extension | /api/register |
| URL Parameters | - |
| Data Parameters | username, password |

| Method | POST login|
| ------------ | ------------- |
| URL extension | /api/login|
| URL Parameters | - |
| Data Parameters | username, password |

You need an authentication token for all of these

| Method | GET get a student by username |
| ------------ | ------------- |
| URL extension | /api/getStudentByUsername |
| URL Parameters | - |
| Data Parameters | username |


| Method | POST add a task to an existing student |
| ------------ | ------------- |
| URL extension | /api/addTaskToStudent |
| URL Parameters | - |
| Data Parameters | username, title, description | 


| Method | PUT update existing student task |
| ------------ | ------------- |
| URL extension | /api/updateStudentTask |
| URL Parameters | - |
| Data Parameters | username, title, description, taskId | 

| Method | GET get tasks of existing student |
| ------------ | ------------- |
| URL extension | /api/getStudentTasks |
| URL Parameters | - |
| Data Parameters | username | 


| Method | DELETE delete task of an existing student |
| ------------ | ------------- |
| URL extension | /api/deleteStudentTask |
| URL Parameters | - |
| Data Parameters | title, username | 





