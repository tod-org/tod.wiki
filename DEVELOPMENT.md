### Guidelines

Development/contribution guidelines:

#### URLs
Ensure that any URLs and addresses printed to the console are formatted using OSC8 (use the `format_url` function from format.rs) to make them clickable (unless OSC8 support is disabled in config or by `supports_hyperlinks` crate)

#### Test Cases

All added code is reviewed by Codecov, and should have test cases (where possible). Network tests can be mockd with [Mockito](https://docs.rs/mockito/latest/mockito/).  [nexte.st](https://nexte.st) is used to run tests, so any tests that might conflict may need to run serially or use random assignments.

#### "Autofix"
Automatic fixes should be kept to a minimum; instead a descriptive error message should be printed.