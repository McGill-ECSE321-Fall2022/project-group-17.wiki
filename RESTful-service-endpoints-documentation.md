## EmployeeRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-------------:|:-----------:| :------------:| :-------------------:| :-------:| -------- |
| GET | `/employee/{id}` <br/> `/employee/{id}/` | getEmployee | get an employee by ID | @PathVariable("id") long id: id of employee | ResponseEntity<?> <br/> <ul><li>success: 200, EmployeeDto</li> <li> failure: 404</li> </ul> |
| GET | `/employee/` <br/> `/employee/` | getAllEmployees | get all employee | NA | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;EmployeeDto&gt; </li> <li> failure: 400</li> </ul> |
| DELETE | `/{employeeId}` <br/> `/{employeeId}/` | deleteEmployee | delete an employee by ID | @PathVariable("employeeId") long employeeId: id of employee | ResponseEntity<?> <br/> <ul><li>success: 200, "Employee deleted" </li> <li> failure: 400 </li></ul> |

## MuseumRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|---------| ----------| -----------------| -----| ------ |
| GET | `/museum/{id}` <br/> `/museum/{id}/` | getMuseum | get a museum by ID | @PathVariable("id") long id: id of museum | ResponseEntity<?>  <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 404 </li></ul> |
| POST | `/museum/app` <br/> `/museum/app/` | createMuseum | create a museum | @PathVariable("id") long id : id of museum <br/> @RequestParam(name = "name") String name : name of museum  <br/> @RequestParam(name = "visitFee") double visitFee: visitfee of the museum | ResponseEntity<?>  <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 400</li> </ul> |
| POST | `/museum/app/edit/{id}` <br/> `/museum//app/edit/{id}/`| editMuseum | edit a museum's name or visitfee | @PathVariable("id") long id: id of museum <br/> @RequestParam(name = "name") String name: name of museum <br/> @RequestParam(name = "visitFee") double visitFee: visitfee of the museum | ResponseEntity<?>  <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 400 </li></ul> |
| GET | `/museums` <br/> `/museums/` | getAllMuseums | get all museums | NA | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;MuseumDto&gt; </li> <li> failure: 400 </li></ul> |


## SchedulingRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|---------| ----------| -----------------| -----| ------ |
| GET | `/employee/schedule/{id}` <br/> `/employee/schedule/{id}/`| getScheduleByEmployee | get an employee's schedule by employee ID | @PathVariable("id") long id: id of the employee | ResponseEntity<?> <br/> <ul><li>success: 200, ScheduleDto </li> <li> failure: 404</li> </ul> |
| GET | `/employee/shifts/{id}` <br/> `/employee/shifts/{id}/`| getAllShiftsByEmployee | get all employee's shifts by employee ID | @PathVariable("id") long id: id of the employee | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;TimePeriodDto&gt; </li> <li> failure: 404</li> </ul> |
| GET | `/museum/schedule/{id}` <br/> `/museum/schedule/{id}/` | getScheduleByMuseum | get a museum's schedule by museum ID | @PathVariable("id") long id: id of the museum | ResponseEntity<?> <br/> <ul><li>success: 200, ScheduleDto </li> <li> failure: 404 </li></ul> |
| GET | `/museum/shifts/{id}` <br/> `/museum/shifts/{id}/` | getAllShiftsByMuseum | get all museum's shifts by museum ID | @PathVariable("id") long id: id of the museum | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;TimePeriodDto&gt; </li> <li> failure: 404 </li></ul> |
| POST | `/shift/create` <br/> `/shift/create/` | createTimePeriod | create a new time period in the database | @RequestBody TimePeriodDto timePeriodDto: time period that we want to create | ResponseEntity<?> <br/> <ul><li>success: 200, TimePeriodDto</li> <li> failure: 400 </li></ul> |
| GET | `/shift/{id}` <br/> `/shift/{id}/` | getTimePeriod | get a timeperiod | @PathVariable("id") long id: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, TimePeriodDto</li> <li> failure: 404</li> </ul> |
| DELETE | `/shift/delete/{id}` <br/> `/shift/delete/{id}/` | deleteTimePeriod | delete a timeperiod | @PathVariable("id") long id: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, TimePeriodDto</li> <li> failure: 404</li> </ul> |
| POST | `/shift/edit/{id}` <br/> `/shift/edit/{id}/` | editTimePeriod | edit a timeperiod | @PathVariable("id") long id: id of the timeperiod <br/> @RequestBody TimePeriodDto timePeriodDto: timeperioddto that contains the fields that we want the timeperiod to change to  | ResponseEntity<?> <br/> <ul><li>success: 200, TimePeriodDto</li> <li> failure: 404</li> </ul> |
| POST | `/employee/{employeeId}/add/shift/{tpId}` <br/> `/employee/{employeeId}/add/shift/{tpId}/` | addTimePeriodToEmployeeSchedule | add a time period to an employee's schedule | @PathVariable("employeeId") long employeeId : id of the employee <br/> @PathVariable("tpId") long tpId: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, EmployeeDto</li> <li> failure: 404 </li></ul> |
| DELETE | `/employee/{employeeId}/remove/shift/{tpId}` <br/> `/employee/{employeeId}/remove/shift/{tpId}/` | deleteTimePeriodFromEmployeeSchedule | remove a time period from employee's schedule | @PathVariable("employeeId") long employeeId : id of the employee <br/> @PathVariable("tpId") long tpId: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, "Shift deleted"</li><li>failure: 400</li></ul> | 
| POST | `/museum/{museumId}/add/shift/{tpId}` <br/> `/museum/{museumId}/add/shift/{tpId}/` | addTimePeriodToMuseumSchedule | add a time period to a museum's schedule | @PathVariable("museumId") long museumId : id of the museum <br/> @PathVariable("tpId") long tpId: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 400 </li></ul> |
| DELETE | `/museum/{museumId}/add/shift/{tpId}` <br/> `/museum/{museumId}/add/shift/{tpId}/` | removeTimePeriodToMuseumSchedule | remove a time period to a museum's schedule | @PathVariable("museumId") long museumId : id of the museum <br/> @PathVariable("tpId") long tpId: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, "Shift deleted" </li> <li> failure: 400 </li></ul> |

## RoomRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|---------| ----------| -----------------| -----| ------ |
| POST | `/room` <br/> `/room/` | createRoom | create a room | @RequestParam(name = "roomName") String roomName: name of the room <br/> @RequestParam(name = "roomType") RoomType roomType: type of the room<br/>@RequestParam(name = "museumId") Long museumId: id of the museum of the room | ResponseEntity<?> <br/> <ul><li>success: 200, RoomDto </li> <li> failure: 400 </li></ul> |
| GET | `/rooms` <br/> `/rooms/` | getAllRooms | get all rooms | NA | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;RoomDto&gt; </li> <li> failure: 400 </li></ul> |
| GET | `/room/{roomId}` <br/> `/room/{roomId}/` | getRoomById | get room by room id |  @PathVariable Long roomId: id of the room | ResponseEntity<?> <br/> <ul><li>success: 200, RoomDto </li> <li> failure: 400 </li></ul> |
| GET | `/rooms/{museumId}` <br/> `/rooms/{museumId}/` | getAllRoomsByMuseumId | get all rooms of a museum | @PathVariable Long museumId: id of the museum | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;RoomDto&gt; </li> <li> failure: 400 </li></ul> |
| PUT | `/room/{roomId}` <br/> `/room/{roomId}/` | editRoom | update a room | @PathVariable("roomId") Long roomId: id of the room <br/> @RequestParam(name = "roomName", required = false) String roomName: new name of the room <br/> @RequestParam(name = "roomType", required = false) RoomType roomType: type of the room <br/> @RequestParam(name = "museumId", required = false) Long museumId: id of museum of the room | ResponseEntity<?> <br/> <ul><li>success: 200, RoomDto </li> <li> failure: 400 </li></ul> |
| DELETE | `/room/{roomId}` <br/> `/room/{roomId}/` | deleteRoom | delete a room | @PathVariable("roomId") Long roomId: id of the room | ResponseEntity<?> <br/> <ul><li>success: 200, RoomDto </li> <li> failure: 400 </li></ul> |
| GET | `/room/maxArtworks/{roomId}` <br/> `/room/maxArtworks/{roomId}/` | getMaxArtworks | get maximum number of artworks of a room | @PathVariable("roomId") Long roomId: id of the room | ResponseEntity<?> <br/> <ul><li>success: 200, integer </li> <li> failure: 400 </li></ul | 