# Rest API

## Postman Link
https://app.getpostman.com/join-team?invite_code=0377d8abf10bd2fd9a6c2964720eea11&ws=f82d6dce-df59-4ccb-91d3-2496c5519d7a

## Endpoints
**Users**: /users <br>
**Areas**: /areas <br>
**Weather**: /areas/weather/:areaId <br>
**Sensors**: /sensors <br>
**Controllers**: /controllers <br>
**Cronjobs**: /crons <br>
**Timetable**: /timetable<br>
**Durations**: /timetable/durations/:controllerId <br>


## Methods

Users, areas, controllers and sensors support the methods below: <br><br>
**Get**: Returns all entries with relations. <br><br>
**Get/:id**: Returns single entry by id + relations (for ex: GET request sent to url 'users/1') <br><br>
**Post**: Creates a new entry and returns it (without relations). Body should be in the format of associated DTO (below). <br><br>
**Patch/:id**: Updates an entry by id and returns an object that contains the changed property and id. Body should be in the format of associated DTO (below), however all fields are optional. (for ex: PATCH request sent to url 'areas/3') <br><br>
**Delete/:id**: Deletes single entry by id (for ex: DELETE request sent to url 'users/2'). Does not return anything in the body, replies with 200 if successful. <br><br>

**Timetables:**
Timetables support the get method on **/timetable** endpoint, which returns an array of objects that have id, controllerId, startTime and endTime (start and end dates of each job per controller).

Durations support the get method on **/timetable/durations** endpoint to return all controllers, and **/time/durations/:id** for a specific controller. If queried for all, returns an object that has controller ids as keys and objects of (date: duration) pairs as values. If queried for a specific controller id, it returns the object of date: duration pairs for that controller.

## DTOs (to be used in create & update, all fields optional for update requests): 
### Users (/users)
>{
><br>
> &nbsp;  **firstName**: string, <br>
> &nbsp;  **lastName**: string, <br>
> &nbsp;  **isActive**: boolean
><br>
>}

### Areas (/areas)
>{
><br>
> &nbsp;  **user**: string, &nbsp;&nbsp;&nbsp; _// User id passed as string_ <br>
> &nbsp;  **isActive**: boolean
><br>
>}

### Sensors (/sensors)
>{
><br>
> &nbsp;  **area**: string, &nbsp;&nbsp;&nbsp; _// Area id passed as string_ <br>
> &nbsp;  **type**: string, &nbsp;&nbsp;&nbsp; <br>
> &nbsp;  **isActive**: boolean
><br>
>}

### Controllers (/controllers)
>{
><br>
> &nbsp;  **area**: string, &nbsp;&nbsp;&nbsp; _// Area id passed as string_ <br>
> &nbsp;  **type**: string, &nbsp;&nbsp;&nbsp; <br>
> &nbsp;  **isActive**: boolean
><br>
>}

### Crons (/crons)
>{
><br>
> &nbsp;  **controllerId (will be refactored)**: string, &nbsp;&nbsp;&nbsp; <br>
> &nbsp;  **time**: string, &nbsp;&nbsp;&nbsp; use cron syntax &nbsp;&nbsp; -> &nbsp;&nbsp; "* * * * * *" <br>
> &nbsp;  **action**: object [MqttActionDto]: <br>
> &nbsp;&nbsp;{ <br>
> &nbsp;&nbsp;&nbsp;&nbsp; "id": "pump1", <br>
> &nbsp;&nbsp;&nbsp;&nbsp; "action": "on", <br>
> &nbsp;&nbsp;&nbsp;&nbsp; "duration": 3 <br>
> &nbsp;&nbsp;} <br>
>}


