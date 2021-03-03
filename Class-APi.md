If you want to create a Class that teaches from Monday 2-4pm and Thursday 5-7pm, you give the startTime and endTime of the class first (ex StartTime is 8th August and EndTime is December 1st). Then in the the timeslots array, you put 1 element per class period. 
So the startTime would correspond to a day that is a Monday (any day, it just has to be a Monday), with the 2 pm time, and the end time would be the same day with 4pm. You can do the same with another element for the Thursday class.
A library (RRUle) will then take those periods and create many Timeslots from the startTime of the class to the Endtime of the class.
The class will be returned 

A class getter/update/delete will be created, as will a class to add/update/delete timeslots to classes. These timeslots are also linked to Tasks, (a Task has an array of timeslots - No recurrence library will be used though).
Example (From addNewClass.test.js) 

``const res = await request(app)``
      ``.post("/api/class/addNewClass")``
      ``.send({``
        ``username: "student",``
        ``title: "ECSE 428",``
        ``description: "Software Engineering Practice",``
        ``startTime: new Date(Date.UTC(2021, 3, 1, 14, 30, 0)),``
        ``endTime: new Date(Date.UTC(2021, 5, 7, 20, 0, 0)),``
        ``location: "Montreal",``
        ``timeslots: [``
          ``{``
            ``startTime: new Date(Date.UTC(2012, 1, 1, 10, 30)),``
            ``endTime: new Date(Date.UTC(2012, 1, 1, 14, 30)),``
          ``},``
        ``],``
      ``})``
      ``.set("auth-token", authToken);``

This will create around 10 timeslots