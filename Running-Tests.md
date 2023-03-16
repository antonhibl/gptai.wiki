# Running Tests with ERT

This package relies on a comprehensive test suite powered by ERT (Emacs Lisp Regression Testing), which is bundled with Emacs by default. To avoid any interference from API rate-limiting, the tests employ a set of mock responses, ensuring accurate evaluation of the package's functionality.

There are two methods to run the test suite:

## Using the ERT Interactive Test Runner

1. In Emacs, execute M-x ert. This command opens the ERT interactive test runner.
2. To run all tests, press enter(defaulting to t), or to run a specific test by its name, specify the name.
3. The test results will be displayed in the ERT test runner buffer.

## Running Tests in Batch Mode

1. In the scratch buffer or another buffer, evaluate the following code:

`(ert-run-tests-batch-and-exit)`

2. The tests will be executed in batch mode, and the test results will appear in the Messages buffer.
3. If all tests pass, you will see the message "All tests passed."

By following either of these methods, you can effectively test the package's functionality and ensure it is working as intended.


