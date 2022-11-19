## EmployeeRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-------------:|:-----------:| :------------:| :-------------------:| :-------:| -------- |
| GET | `/employee/{id}` <br/> `/employee/{id}/` | getEmployee | get an employee by ID | @PathVariable("id") long id: id of employee | ResponseEntity<?> <br/> <ul><li>success: 200, EmployeeDto</li> <li> failure: 404 </ul> |
| GET | `/employee/` <br/> `/employee/` | getAllEmployees | get all employee | NA | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;EmployeeDto&gt; </li> <li> failure: 400 </ul> |
| DELETE | `/employee/{id}` <br/> `/employee/{id}/` | deleteEmployee | delete an employee by ID | @PathVariable("id") long id: id of employee | ResponseEntity<?> <br/> <ul><li>success: 200, "Employee deleted" </li> <li> failure: 400 </ul> |

## MuseumRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|---------| ----------| -----------------| -----| ------ |
| GET | `/museum/{id}` <br/> `/museum/{id}/` | getMuseum | get a museum by ID | @PathVariable("id") long id: id of museum | ResponseEntity<?>  <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 404 </ul> |
| POST | `/museum/app` <br/> `/museum/app/` | createMuseum | create a museum | @PathVariable("id") long id : id of museum <br/> @RequestParam(name = "name") String name : name of museum  <br/> @RequestParam(name = "visitFee") double visitFee: visitfee of the museum | ResponseEntity<?>  <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 400 </ul> |
| POST | `/museum/app/edit/{id}` <br/> `/museum//app/edit/{id}/`| editMuseum | edit a museum's name or visitfee | @PathVariable("id") long id: id of museum <br/> @RequestParam(name = "name") String name: name of museum <br/> @RequestParam(name = "visitFee") double visitFee: visitfee of the museum | ResponseEntity<?>  <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 400 </ul> |
| GET | `/museums` <br/> `/museums/` | getAllMuseums | get all museums | NA | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;MuseumDto&gt; </li> <li> failure: 400 </ul> |


## SchedulingRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|---------| ----------| -----------------| -----| ------ |
| GET | `/employee/schedule/{id}` <br/> `/employee/schedule/{id}/`| getScheduleByEmployee | get an employee's schedule by employee ID | @PathVariable("id") long id: id of the employee | ResponseEntity<?> <br/> <ul><li>success: 200, ScheduleDto </li> <li> failure: 404 </ul> |
| GET | `/employee/shifts/{id}` <br/> `/employee/shifts/{id}/`| getAllShiftsByEmployee | get all employee's shifts | @PathVariable("id") long id: id of the employee | ResponseEntity<?> <br/> <ul><li>success: 200, List<TimePeriodDto> </li> <li> failure: 404 </ul> |


