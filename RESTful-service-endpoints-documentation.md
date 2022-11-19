## EmployeeRestController
## NOTE:
See the http status codes there: [https://www.restapitutorial.com/httpstatuscodes.html](https://l.messenger.com/l.php?u=https%3A%2F%2Fwww.restapitutorial.com%2Fhttpstatuscodes.html&h=AT1U1EHQsOnHRgqUPGmMKx-ssyMzMWRvFMfIMWdEROWTh3oY1OTxgH0VjV8f26yzaIWp70HNbrunPxkDBz6BkiYvXWJNi7z_Pw0T_igyU8xxgZn_oMM-bKwhksWt575zHPQTuObeg48)<br/>
Click the Endpoints to see the Integration Testing related
## AppointmentController

<table>
    <tr>
    <td align="center"><strong>Request type<s/trong></td>
    <td align="center"><strong>Endpoints</strong></td>
    <td align="center"><strong>Method Name</strong></td>
    <td align="center"><strong>Method Description</strong></td> 
    <td align="center"><strong>Inputs</strong></td>
    <td align="center"><strong>Outputs</strong></td>
   </tr>
   <tr>
    <td align="center">GET</td>
    <td align="center"><a href="https://github.com/McGill-ECSE321-Winter2021/project-group-05/blob/main/images/APITestResults/GETappointment.png">/appointment/id <br/> /appointment/id/</a></td>
    <td align="center">getAppointment</td>
    <td>get an appointment by ID</td>
    <td><ul><li><strong>@PathVariable("id") Long id:</strong> the ID of the requested  appointment</li></ul></td>
    <td>AppointmentDto
    <ul>
<li><strong>Success:</strong> 200</li>
        <li><strong>Failure:</strong> 400</li></ul>
    </td>
  </tr>


  <tr>
    <td align="center">GET</td>
    <td align="center"><a href="[https://github.com/McGill-ECSE321-Winter2021/project-group-05/blob/main/images/APITestResults/GETappointmentHist.png](https://l.messenger.com/l.php?u=https%3A%2F%2Fgithub.com%2FMcGill-ECSE321-Winter2021%2Fproject-group-05%2Fblob%2Fmain%2Fimages%2FAPITestResults%2FGETappointmentHist.png&h=AT1U1EHQsOnHRgqUPGmMKx-ssyMzMWRvFMfIMWdEROWTh3oY1OTxgH0VjV8f26yzaIWp70HNbrunPxkDBz6BkiYvXWJNi7z_Pw0T_igyU8xxgZn_oMM-bKwhksWt575zHPQTuObeg48)">/appointments/person/email<br/> /appointments/person/email/</a></td>
    <td align="center">getAppointmentHistory</td>
    <td>get all appointments for a given customer</td>
    <td><ul><li><strong>@PathVariable("email") String email:</strong> the email of the customer</li></ul></td>
    <td>List&lt;AppointmentDto&gt;
    <ul><li><strong>Success:</strong> 200</li>
        <li><strong>Failure:</strong> 400</li></ul>
    </td>
  </tr>



 <tr>
    <td align="center">PUT</td>
    <td align="center"><a href="[https://github.com/McGill-ECSE321-Winter2021/project-group-05/blob/main/images/APITestResults/PUTappointment.png](https://l.messenger.com/l.php?u=https%3A%2F%2Fgithub.com%2FMcGill-ECSE321-Winter2021%2Fproject-group-05%2Fblob%2Fmain%2Fimages%2FAPITestResults%2FPUTappointment.png&h=AT1U1EHQsOnHRgqUPGmMKx-ssyMzMWRvFMfIMWdEROWTh3oY1OTxgH0VjV8f26yzaIWp70HNbrunPxkDBz6BkiYvXWJNi7z_Pw0T_igyU8xxgZn_oMM-bKwhksWt575zHPQTuObeg48)">/appointment/id <br/> /appointment/id/</a></td>
    <td align="center">editAppointment</td>
    <td>edit a given appointment</td>
    <td>
<ul><li><strong>@PathVariable("id") Long id:</strong> the ID of the requested appointment</li>
            <li><strong>@RequestParam(value = "timeSlotId") Long timeSlotId:</strong> the ID of the timeslot for the updated appointment</li>
            <li><strong>@RequestParam(value = "serviceNames") List<String> serviceNames:</strong> the list of bookable service names that the updated appointment contains</li></ul></td>
    <td>ResponseEntity&lt;?&gt;
    <ul><li><strong>Success:</strong> 200</li>
        <li><strong>Failure:</strong> 400</li></ul>
    </td>
  </tr>


 <tr>
    <td align="center">DELETE</td>
    <td align="center"><a href="https://github.com/McGill-ECSE321-Winter2021/project-group-05/blob/main/images/APITestResults/DELETEappointment.png">/appointment/id <br/> /appointment/id/</a></td>
    <td align="center">deleteAppointment</td>
    <td>delete a gievn appointment</td>
    <td><ul><li><strong>@PathVariable("id") Long id:</strong> the ID of the appointment to be deleted</li></ul></td>
    <td>ResponseEntity&lt;?&gt;
    <ul><li><strong>Success:</strong> 200</li>
        <li><strong>Failure:</strong> 400</li></ul>
    </td>
  </tr>


  <tr>
    <td align="center">POST</td>
    <td align="center"><a href="https://github.com/McGill-ECSE321-Winter2021/project-group-05/blob/main/images/APITestResults/POSTappointment.png">/appointment <br/> /appointment/</a></td>
    <td align="center">createAppointment</td>
    <td>create a new appointment in the datebase</td>
    <td><ul><li><strong>@RequestParam(value="customerId") Long customerId:</strong> ID of the customer</li>
            <li><strong> @RequestParam(value="serivceNames") List<String> serivceNames:</strong> list of services in the new appointment</li>
            <li><strong>@RequestBody TimeSlotDto timeSlotDto:</strong>timeslot of the new appointment</li>
        </ul></td>
    <td> ResponseEntity&lt;?&gt;
    <ul><li><strong>Success:</strong> 200</li>
        <li><strong>Failure:</strong> 400</li></ul>
    </td>
  </tr>

 <tr>
    <td align="center">POST</td>
    <td align="center"><a href="https://github.com/McGill-ECSE321-Winter2021/project-group-05/blob/main/images/APITestResults/POSTappointmentNoshow.png">/appointmentNoShow/id <br/> /appointmentNoShow/id/</a></td>
    <td align="center">enterNoShow</td>
    <td>declare no show for a given appointment</td>
    <td><ul><li><strong>@PathVariable("id") Long id:</strong>appointment to be declared no show</li></ul></td>
    <td>ResponseEntity&lt;?&gt;
    <ul><li><strong>Success:</strong> 200</li>
        <li><strong>Failure:</strong> 400</li></ul>
    </td>
  </tr>
</table>

## MuseumRestController

## SchedulingRestController
