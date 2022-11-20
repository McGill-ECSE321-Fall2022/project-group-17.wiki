## Test coverage criteria

Our team aims to achieve 75% in method coverage and line coverage.
To do so, we used Mockito to perform white-box unit testing on all our business methods. Then, using IntelliJ, we ran our tests with coverage to determine whether we've achieved our objectives.

![image](https://user-images.githubusercontent.com/91026604/202880323-e7fa5f3f-2e2d-40c2-929a-ff09ba38ac8e.png)


### Persistence layer

We wrote a series of methods in the CRUD repositories to test the persistence layer. We then tested all the methods created to check if they adequately stored items in the database. To do so, we created instances of the items we wanted to store in the database. Following that, we verify if the values stored in the database correspond to those we assigned in the created instance. 

### Service Layer

We used Mockito to mock objects to test the service layer instead of storing them in our database. At the beginning of the service tests, we created the mock objects needed to test our Service classes. Following that, we tested each of the service methods written all the successes and failures for each method. For the success cases, after invoking the methods being tested, we verify that the method's output corresponds to our expected outputs. As for the failure cases, we test the message thrown is the correct error message.

#### Test coverage achieved for integration tests
![image](https://user-images.githubusercontent.com/91026604/202880247-61f4129f-b4d1-4ea8-a9c4-77cce8f6036b.png)

_Figure 1. Successful testing of the Service Layer_

### Integration Test

To test the integration layer, we created methods to test each endpoint's success and failure cases. For success cases, to test the validity of the endpoint outputs, we compared its outputs with an expected output. As for the failure cases, we tested if the error message in the response body corresponds to the expected error message.

#### Test coverage achieved for integration tests

![image](https://user-images.githubusercontent.com/91026604/202880259-dda10587-a9a8-41b4-9c34-4611238b607f.png)

_Figure 2. Successful testing of the Integration Layer_

## Other means of quality assurance

On top of all the tests we've programmed, we also performed code reviews as a team to verify that coding conventions are met, i.e. classes and methods are well documented with javadoc. Substantial methods are commented and code indentation is consistent (2 spaces).