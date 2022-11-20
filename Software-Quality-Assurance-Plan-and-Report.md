## Test coverage criteria

Our team aims to achieve 75% in method coverage and line coverage.
To do so, we used Mockito to perform white-box unit testing on all our business methods. Then, using IntelliJ, we ran our tests with coverage to determine whether we've achieved our objectives.

![image](https://user-images.githubusercontent.com/91026604/202880629-5a52b5cf-7417-4154-810d-f02977528621.png)

_Figure 1. Summary Overall Test Coverage Result_

![image](https://user-images.githubusercontent.com/91026604/202880434-fae7ee99-85e6-4d75-bfce-6fd50401493f.png)

_Figure 2. Detailed Test Coverage Results_


### Persistence layer

We wrote a series of methods in the CRUD repositories to test the persistence layer. We then tested all the methods created to check if they adequately stored items in the database. To do so, we created instances of the items we wanted to store in the database. Following that, we verify if the values stored in the database correspond to those we assigned in the created instance. 

### Service Layer

We used Mockito to mock objects to test the service layer instead of storing them in our database. At the beginning of the service tests, we created the mock objects needed to test our Service classes. Following that, we tested each of the service methods written all the successes and failures for each method. For the success cases, after invoking the methods being tested, we verify that the method's output corresponds to our expected outputs. As for the failure cases, we test the message thrown is the correct error message.

#### Test coverage achieved for integration tests

![image](https://user-images.githubusercontent.com/91026604/202880474-6cff8e65-bd71-4228-98fa-fd1e2374be74.png)

_Figure 3. Successful testing of the Service Layer_

### Integration Test

To test the integration layer, we created methods to test each endpoint's success and failure cases. For success cases, to test the validity of the endpoint outputs, we compared its outputs with an expected output. As for the failure cases, we tested if the error message in the response body corresponds to the expected error message.

#### Test coverage achieved for integration tests

![image](https://user-images.githubusercontent.com/91026604/202880490-aa0e30d6-1079-4bfe-b636-37fb129cf1af.png)

_Figure 4. Successful testing of the Integration Layer_

## Other means of quality assurance

On top of all the tests we've programmed, we also performed code reviews as a team to verify that coding conventions are met, i.e. classes and methods are well documented with javadoc. Substantial methods are commented and code indentation is consistent (2 spaces).

## Outcome

Our tests cover 97% of the classes, 95% of the methods, and 92% of the lines, which exceeds our target of 75% of line coverage and test coverage.