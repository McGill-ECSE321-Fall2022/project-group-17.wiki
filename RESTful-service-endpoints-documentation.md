## EmployeeRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-------------:|:-----------:| :------------:| :-------------------:| :-------:| :--------: |
| GET | `/employee/{id}` <br/> `/employee/{id}/` | getEmployee | get an employee by ID | @PathVariable long id: id of employee | ResponseEntity<?> <br/> <ul><li>success: 200, EmployeeDto</li> <li> failure: 404 </ul> |
| GET | `/employee/` <br/> `/employee/` | getAllEmployees | get all employee | - | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;EmployeeDto&gt; </li> <li> failure: 400 </ul> |
| DELETE | `/employee/{id}` <br/> `/employee/{id}/` | deleteEmployee | delete an employee by ID | @PathVariable long id: id of employee | ResponseEntity<?> <br/> <ul><li>success: 200, "Employee deleted" </li> <li> failure: 400 </ul> |

## MuseumRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|:---------:| :----------:| :-----------------:| :-----:| :------: |
## SchedulingRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|:---------:| :----------:| :-----------------:| :-----:| :------: |

