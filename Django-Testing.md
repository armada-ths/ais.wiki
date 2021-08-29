Find Django Testing documentation [here](https://docs.djangoproject.com/en/2.1/topics/testing/overview/). 

### Writing tests
We want to use subclasses of django.test.TestCase (to enable interaction with database) not unittest.TestCase.

### Running tests
Start with `vagrant up` and `vagrant ssh` to enter vagrant.
* `./manage.py test`: run all tests run.
* `./manage.py test animals.tests`: run all the tests in the animals.tests module
* `./manage.py test animals`: run all the tests found within the 'animals' package
* `./manage.py test animals.tests.AnimalTestCase`: run just one test case
* `./manage.py test animals.tests.AnimalTestCase.test_animals_can_speak`: run just one test method

### Test with warnings enabled
It’s a good idea to run your tests with Python warnings enabled: python -Wa manage.py test. The -Wa flag tells Python to display deprecation warnings. Django, like many other Python libraries, uses these warnings to flag when features are going away. It also might flag areas in your code that aren’t strictly wrong but could benefit from a better implementation.

### Tests Using Databases
Tests that require a database (namely, model tests) will not use your "real" (production) database. Separate, blank databases are created for the tests.
Regardless of whether the tests pass or fail, the test databases are destroyed when all the tests have been executed.
Read more about model tests in the documentation.