If you want to create a Class that teaches from Monday 2-4pm and Thursday 5-7pm, you give the startTime and endTime of the class first (ex StartTime is 8th August and EndTime is December 1st). Then in the the timeslots array, you put 1 element per class period.  <br>
So the startTime would correspond to a day that is a Monday (any day, it just has to be a Monday), with the 2 pm time, and the end time would be the same day with 4pm. You can do the same with another element for the Thursday class.
A library (RRUle) will then take those periods and create many Timeslots from the startTime of the class to the Endtime of the class.<br>
The class will be returned 
<br>
A class getter/update/delete will be created, as will a class to add/update/delete timeslots to classes. These timeslots are also linked to Tasks, (a Task has an array of timeslots - No recurrence library will be used though).<br>
Example (From addNewClass.test.js) <br>

const res = await request(app) <br>
      .post("/api/class/addNewClass") <br>
      .send({ <br>
        username: "student",<br>
        title: "ECSE 428",<br>
        description: "Software Engineering Practice",<br>
        startTime: new Date(Date.UTC(2021, 3, 1, 14, 30, 0)),<br>
        endTime: new Date(Date.UTC(2021, 5, 7, 20, 0, 0)),<br>
        location: "Montreal",<br>
        timeslots: [<br>
          {<br>
            startTime: new Date(Date.UTC(2012, 1, 1, 10, 30)),<br>
            endTime: new Date(Date.UTC(2012, 1, 1, 14, 30)),<br>
          },<br>
        ],<br>
      })<br>
      .set("auth-token", authToken);<br>

This will create around 10 timeslots