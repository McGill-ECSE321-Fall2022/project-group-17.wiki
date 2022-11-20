## EmployeeRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-------------:|:-----------:| :------------:| :-------------------:| :-------:| -------- |
| GET | `api/employee` <br/> `api/employee/` | getAllEmployees | get all employee | HttpServletRequest request | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;EmployeeDto&gt; </li> <li> failure: 400</li> </ul> |
| DELETE | `/api/{employeeId}` <br/> `/api/{employeeId}/` | deleteEmployee | delete an employee by ID | @PathVariable("employeeId") long employeeId: id of employee | ResponseEntity<?> <br/> <ul><li>success: 200, "Employee deleted" </li> <li> failure: 400 </li></ul> |

## MuseumRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|:---------:| ----------| -----------------| -----| ------ |
| GET | `/api/museum/{id}` <br/> `/api/museum/{id}/` | getMuseum | get a museum by ID | @PathVariable("id") long id: id of museum | ResponseEntity<?>  <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 404 </li></ul> |
| POST | `/api/museum/app` <br/> `/api/museum/app/` | createMuseum | create a museum | @PathVariable("id") long id : id of museum <br/> @RequestParam(name = "name") String name : name of museum  <br/> @RequestParam(name = "visitFee") double visitFee: visitfee of the museum | ResponseEntity<?>  <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 400</li> </ul> |
| POST | `/api/museum/app/edit/{id}` <br/> `/api/museum//app/edit/{id}/`| editMuseum | edit a museum's name or visitfee | @PathVariable("id") long id: id of museum <br/> @RequestParam(name = "name") String name: name of museum <br/> @RequestParam(name = "visitFee") double visitFee: visitfee of the museum | ResponseEntity<?>  <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 400 </li></ul> |
| GET | `/api/museums` <br/> `/api/museums/` | getAllMuseums | get all museums | NA | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;MuseumDto&gt; </li> <li> failure: 400 </li></ul> |


## SchedulingRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|:---------:| ----------| -----------------| -----| ------ |
| GET | `/api/employee/schedule/{id}` <br/> `/api/employee/schedule/{id}/`| getScheduleByEmployee | get an employee's schedule by employee ID | @PathVariable("id") long id: id of the employee | ResponseEntity<?> <br/> <ul><li>success: 200, ScheduleDto </li> <li> failure: 404</li> </ul> |
| GET | `/api/employee/shifts/{id}` <br/> `/api/employee/shifts/{id}/`| getAllShiftsByEmployee | get all employee's shifts by employee ID | @PathVariable("id") long id: id of the employee | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;TimePeriodDto&gt; </li> <li> failure: 404</li> </ul> |
| GET | `/api/museum/schedule/{id}` <br/> `/api/museum/schedule/{id}/` | getScheduleByMuseum | get a museum's schedule by museum ID | @PathVariable("id") long id: id of the museum | ResponseEntity<?> <br/> <ul><li>success: 200, ScheduleDto </li> <li> failure: 404 </li></ul> |
| GET | `/api/museum/shifts/{id}` <br/> `/api/museum/shifts/{id}/` | getAllShiftsByMuseum | get all museum's shifts by museum ID | @PathVariable("id") long id: id of the museum | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;TimePeriodDto&gt; </li> <li> failure: 404 </li></ul> |
| POST | `/api/shift/create` <br/> `/api/shift/create/` | createTimePeriod | create a new time period in the database | @RequestBody TimePeriodDto timePeriodDto: time period that we want to create | ResponseEntity<?> <br/> <ul><li>success: 200, TimePeriodDto</li> <li> failure: 400 </li></ul> |
| GET | `/api/shift/{id}` <br/> `/api/shift/{id}/` | getTimePeriod | get a timeperiod | @PathVariable("id") long id: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, TimePeriodDto</li> <li> failure: 404</li> </ul> |
| DELETE | `/api/shift/delete/{id}` <br/> `/api/shift/delete/{id}/` | deleteTimePeriod | delete a timeperiod | @PathVariable("id") long id: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, TimePeriodDto</li> <li> failure: 404</li> </ul> |
| POST | `/api/shift/edit/{id}` <br/> `/api/shift/edit/{id}/` | editTimePeriod | edit a timeperiod | @PathVariable("id") long id: id of the timeperiod <br/> @RequestBody TimePeriodDto timePeriodDto: timeperioddto that contains the fields that we want the timeperiod to change to  | ResponseEntity<?> <br/> <ul><li>success: 200, TimePeriodDto</li> <li> failure: 404</li> </ul> |
| POST | `/api/employee/{employeeId}/add/shift/{tpId}` <br/> `/api/employee/{employeeId}/add/shift/{tpId}/` | addTimePeriodToEmployeeSchedule | add a time period to an employee's schedule | @PathVariable("employeeId") long employeeId : id of the employee <br/> @PathVariable("tpId") long tpId: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, EmployeeDto</li> <li> failure: 404 </li></ul> |
| DELETE | `/api/employee/{employeeId}/remove/shift/{tpId}` <br/> `/api/employee/{employeeId}/remove/shift/{tpId}/` | deleteTimePeriodFromEmployeeSchedule | remove a time period from employee's schedule | @PathVariable("employeeId") long employeeId : id of the employee <br/> @PathVariable("tpId") long tpId: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, "Shift deleted"</li><li>failure: 400</li></ul> | 
| POST | `/api/museum/{museumId}/add/shift/{tpId}` <br/> `/api/museum/{museumId}/add/shift/{tpId}/` | addTimePeriodToMuseumSchedule | add a time period to a museum's schedule | @PathVariable("museumId") long museumId : id of the museum <br/> @PathVariable("tpId") long tpId: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, MuseumDto</li> <li> failure: 400 </li></ul> |
| DELETE | `/api/museum/{museumId}/add/shift/{tpId}` <br/> `/api/museum/{museumId}/add/shift/{tpId}/` | removeTimePeriodToMuseumSchedule | remove a time period to a museum's schedule | @PathVariable("museumId") long museumId : id of the museum <br/> @PathVariable("tpId") long tpId: id of the timeperiod | ResponseEntity<?> <br/> <ul><li>success: 200, "Shift deleted" </li> <li> failure: 400 </li></ul> |

## RoomRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|:---------:| ----------| -----------------| -----| ------ |
| POST | `/api/room` <br/> `/api/room/` | createRoom | create a room | @RequestParam(name = "roomName") String roomName: name of the room <br/> @RequestParam(name = "roomType") RoomType roomType: type of the room<br/>@RequestParam(name = "museumId") Long museumId: id of the museum of the room | ResponseEntity<?> <br/> <ul><li>success: 200, RoomDto </li> <li> failure: 400 </li></ul> |
| GET | `/api/rooms` <br/> `/api/rooms/` | getAllRooms | get all rooms | NA | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;RoomDto&gt; </li> <li> failure: 400 </li></ul> |
| GET | `/api/room/{roomId}` <br/> `/api/room/{roomId}/` | getRoomById | get room by room id |  @PathVariable Long roomId: id of the room | ResponseEntity<?> <br/> <ul><li>success: 200, RoomDto </li> <li> failure: 400 </li></ul> |
| GET | `/api/rooms/{museumId}` <br/> `/api/rooms/{museumId}/` | getAllRoomsByMuseumId | get all rooms of a museum | @PathVariable Long museumId: id of the museum | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;RoomDto&gt; </li> <li> failure: 400 </li></ul> |
| PUT | `/api/room/{roomId}` <br/> `/api/room/{roomId}/` | editRoom | update a room | @PathVariable("roomId") Long roomId: id of the room <br/> @RequestParam(name = "roomName", required = false) String roomName: new name of the room <br/> @RequestParam(name = "roomType", required = false) RoomType roomType: type of the room <br/> @RequestParam(name = "museumId", required = false) Long museumId: id of museum of the room | ResponseEntity<?> <br/> <ul><li>success: 200, RoomDto </li> <li> failure: 400 </li></ul> |
| DELETE | `/api/room/{roomId}` <br/> `/api/room/{roomId}/` | deleteRoom | delete a room | @PathVariable("roomId") Long roomId: id of the room | ResponseEntity<?> <br/> <ul><li>success: 200, RoomDto </li> <li> failure: 400 </li></ul> |
| GET | `/api/room/maxArtworks/{roomId}` <br/> `/api/room/maxArtworks/{roomId}/` | getMaxArtworks | get maximum number of artworks of a room | @PathVariable("roomId") Long roomId: id of the room | ResponseEntity<?> <br/> <ul><li>success: 200, integer </li> <li> failure: 400 </li></ul> | 
| GET | `/api/getRoomCapacity/{roomId}` <br/> `/api/getRoomCapacity/{roomId}/` | getRoomCapacity | get current capacity of room (how many more artworks can be placed in room) | @PathVariable("roomId") Long roomId: id of the room | ResponseEntity<?> <br/> <ul><li>success: 200, integer </li> <li> failure: 400 </li></ul> | 

## ArtworkRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|:---------:| ----------| -----------------| -----| ------ |
| POST | `/api/artwork` <br/> `/api/artwork/` | createArtwork | create an artwork | @RequestParam(name = "name") String name: name of the artwork<br/>@RequestParam(name = "artist") String artist: artist of the artwork<br/>@RequestParam(name = "isAvailableForLoan") Boolean isAvailableForLoan: availability of the artwork for loans<br/>@RequestParam(name = "loanFee", required = false) Double loanFee: loan fee of the artwork<br/>@RequestParam(name = "image") String image: image of the artwork<br/>@RequestParam(name = "isOnLoan") Boolean isOnLoan: loan status of the artwork<br/>@RequestParam(name = "roomId", required = false) Long roomId: id of the room of the artwork | ResponseEntity<?> <br/> <ul><li>success: 200, ArtworkDto </li> <li> failure: 400 </li></ul> | 
| GET | `/api/artwork/{artworkId}` <br/> `/api/artwork/{artworkId}/` | getArtworkById | get an artwork by its id | @PathVariable("artworkId") long artworkId: id of the artwork | ResponseEntity<?> <br/> <ul><li>success: 200, ArtworkDto </li> <li> failure: 400 </li></ul> | 
| GET | `/api/artworks` <br/> `/api/artworks/` | getAllArtworks | get all artworks | NA | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;ArtworkDto&gt; </li> <li> failure: 400 </li></ul> |
| GET | `/api/artworks/room/{roomId}` <br/> `/api/artworks/room/{roomId}/` | getAllArtworksInRoom | get all artworks in room | @PathVariable("roomId") Long roomId: id of the room | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;ArtworkDto&gt; </li> <li> failure: 400 </li></ul> |
| GET | `/api/artworks/availableForLoan/{isAvailableForLoan}` <br/> `/api/artworks/availableForLoan/{isAvailableForLoan}/` | getAllArtworksByAvailabilityForLoan | get all artworks by if they are available for loan | @PathVariable("isAvailableForLoan") Boolean isAvailableForLoan: if artwork is available for loan | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;ArtworkDto&gt; </li> <li> failure: 400 </li></ul> |
| PUT | `/api/artwork/info/{artworkId}` <br/> `/api/artwork/info/{artworkId}/` | editArtworkInfo | updated artwork information | @PathVariable("artworkId") Long artworkId: id of artwork<br/>@RequestParam(name = "name", required = false) String name: new name of artwork<br/>@RequestParam(name = "artist", required = false) String artist: new artist of artwork<br/>@RequestParam(name = "image", required = false) String image: new image of artwork | ResponseEntity<?> <br/> <ul><li>success: 200, ArtworkDto </li> <li> failure: 400 </li></ul> | 
| PUT | `/api/artwork/loanInfo/{artworkId}` <br/> `/api/artwork/loanInfo/{artworkId}/` | editArtworkLoanInfo | update artwork loan information | @PathVariable("artworkId") Long artworkId: id of artwork to be edited<br/>@RequestParam(name = "isAvailableForLoan") boolean isAvailableForLoan: new availability of artwork<br/>@RequestParam(name = "loanFee", required = false) Double loanFee: new loan fee of artwork | ResponseEntity<?> <br/> <ul><li>success: 200, ArtworkDto </li> <li> failure: 400 </li></ul> | 
| DELETE | `/api/artwork/{artworkId}` <br/> `/api/artwork/{artworkId}/` | deleteArtwork | delete an artwork | @PathVariable("artworkId") Long artworkId: id of artwork| ResponseEntity<?> <br/> <ul><li>success: 200, ArtworkDto </li> <li> failure: 400 </li></ul>| 
| GET | `/api/getArtworkStatus/{artworkId}` <br/> `/api/getArtworkStatus/{artworkId}/` | getArtworkStatus | get the status of the artwork (either “loan”, “display”, “storage”) |@PathVariable("artworkId") long artworkId: id of the artwork | ResponseEntity<?> <br/> <ul><li>success: 200, String </li> <li> failure: 400 </li></ul> |
| GET | `/api/getNumberOfArtworksInRoom/{roomId}` <br/> `/api/getNumberOfArtworksInRoom/{roomId}/` | getNumberOfArtworksInRoom | get the number of artworks in a particular room |@PathVariable(“roomId”) long roomId: id of the room | ResponseEntity<?> <br/> <ul><li>success: 200, Integer </li> <li> failure: 400 </li></ul> |
| POST | `/api/moveArtworkToRoom/{artworkId}/{roomId}` <br/> `/api/moveArtworkToRoom/{artworkId}/{roomId}/` | moveArtworkToRoom | move a particular artwork to a particular room | @PathVariable("artworkId") long artworkId: id of the artwork <br/> @PathVariable(“roomId”) long roomId: id of the room | ResponseEntity<?> <br/> <ul><li>success: 200, ArtworkDto </li> <li> failure: 400 </li></ul> |

## AuthenticationController
| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|:---------:| ----------| -----------------| -----| ------ |
| POST | `/api/auth/login` | login | method to login a user | HttpServletRequest request: a wrapper to help with http requests <br/> @RequestBody MuseumUserDto museumUser : A MuseumUserDto object to login the user | ResponseEntity<?> <br/> <ul><li>success: 200, String </li> <li> failure: 400 </li></ul> | 
| POST | `/api/auth/logout` | logout | method to logout a user | HttpServletRequest request: a wrapper to help with http requests | ResponseEntity<?> <br/> <ul><li>success: 200, String </li> <li> failure: 400 </li></ul> | 

## RegistrationRestController
| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|:---------:| ----------| -----------------| -----| ------ |
| GET | `/api/profile/employee/{id}` <br/> `/api/profile/employee/{id}/` | getEmployee | get an employee by ID | @PathVariable("id") long id: id of employee | ResponseEntity<?> <br/> <ul><li>success: 200, EmployeeDto</li> <li> failure: 404</li> </ul> |
| POST | `/api/profile/visitor/register` <br/> `/api/profile/visitor/register/` | registerVisitor | register a new visitor by creating a new visitor account | HttpServletRequest request: a wrapper to help with http requests <br/> @RequestBody VisitorDto visitor: a VisitorDto object which contains the information needed to create a new visitor account | ResponseEntity<?> <br/> <ul><li>success: 200, VisitorDto </li> <li> failure: 400 </li></ul> | 
| GET | `/api/profile/visitor/{id}` | viewVisitorInformation | view the information of a particular visitor | HttpServletRequest request: a wrapper to help with http requests <br/> @PathVariable(“id”) Long id: id of the visitor | ResponseEntity<?> <br/> <ul><li>success: 200, VisitorDto </li> <li> failure: 400 </li></ul> | 
| PUT | `/api/profile/visitor/edit/{id}` | editVisitorInformation |edit the information of a particular visitor | HttpServletRequest request: a wrapper to help with http requests <br/> @PathVariable(“id”) Long id: id of the visitor | ResponseEntity<?> <br/> <ul><li>success: 200, VisitorDto </li> <li> failure: 400 </li></ul> | 
| POST | `/api/profile/employee/register` | register | method to create a new employee account | HttpServletRequest request: a wrapper to help with http requests <br/> @RequestBody String employeeName: a request body which holds the name of an employee | ResponseEntity<?> <br/> <ul><li>success: 200, EmployeeDto </li> <li> failure: 400 </li></ul> | 
| POST | `/api/profile/employee/edit/{id}` | editEmployeeInformation | method to update employee info | HttpServletRequest request: a wrapper to help with http requests <br/> @PathVariable long id: the id of the employee <br/> @RequestBody Map<String, String> updatedEmployeeCredential: A map of the new employee credentials | ResponseEntity<?> <br/> <ul><li>success: 200, EmployeeDto </li> <li> failure: 400 </li></ul> | 
| PUT | `/api/profile/manager/edit/{id}` | editManagerInformation | method to update manager info | HttpServletRequest request: a wrapper to help with http requests <br/> @PathVariable long id: the id of the manager <br/> @RequestBody Map<String, String> updatedManagerCredential: A map of the new manager credentials | ResponseEntity<?> <br/> <ul><li>success: 200, ManagerDto </li> <li> failure: 400 </li></ul> | 

## LoanRestController
| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-----------:|:---------:| ----------| -----------------| -----| ------ |
| GET | `/api/loan/{loanId}` <br/> `/api/loan/{loanId}/` | getLoanById | get a loan by ID | @PathVariable("loanId") long id: id of loan | ResponseEntity<?> <br/> <ul><li>success: 200, LoanDto</li> <li> failure: 404</li> </ul> |
| GET | `/api/loans` <br/> `/loans/` | getLoans | get all loans |  | ResponseEntity<?> <br/> <ul><li>success: 302, List&lt;LoanDto&gt;</li> <li> failure: 400</li> </ul> |
| PUT | `/api/putLoan` <br/> `/api/putLoan/` | putLoan | method to update loan | @RequestBody LoanDto loanDto | ResponseEntity<?> <br/> <ul><li>success: 200, LoanDto </li> <li> failure: 400 </li></ul> |
| POST | `/api/postLoan` <br/> `/api/postLoan/ `| postLoan | method to create a new loan |  @RequestBody LoanDto loanDto | ResponseEntity<?> <br/> <ul><li>success: 201, LoanDto </li> <li> failure: 400 </li></ul> | 
| DELETE | `/api/deleteLoan/{loanId}` <br/> `/api/deleteLoan/{loanId}/` | deleteLoan | delete a loan | @PathVariable("loanId") Long loanId: id of artwork| ResponseEntity<?> <br/> <ul><li>success: 200, LoanDto </li> <li> failure: 400 </li></ul>| 

## TicketRestController

| Request type | Endpoints | Method name | Method description | Inputs | Outputs  |
| :-------------:|:-----------:| :------------:| :-------------------:| :-------:| -------- |
| GET | `/api/tickets/{visitor}` <br/> `/api/tickets/{visitor}/` | getTicketsByVisitor | get all tickets possessed by visitor | @PathVariable("visitor") long visitorId : id of visitor | ResponseEntity<?> <br/> <ul><li>success: 200, List&lt;TicketDto&gt; </li> <li> failure: 400</li> </ul> |
| POST | `/api/tickets/purchase` <br/> `/api/tickets/purchase/` | createTickets | create a list of tickets | @RequestBody TicketDto ticketDto,  @RequestParam(name = "number") int numberOfTickets : number of tickets to create | ResponseEntity<?> <br/> <ul><li>success: 201, List&lt;TicketDto&gt; </li> <li> failure: 400 </li></ul> |
