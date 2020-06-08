This page just serves to show a complete configuration file with all the **default** options filled in, including information for all the submission platforms. The pages for each of the utilities describe in detail which options are used for what purposes.

Any option that has a default value does *not* need to be specified, and will be assigned the default value when loaded.

## Platform Specific

### Canvas

```yaml
lms: canvas                     # Platform name
base_url: {no default}          # Base URL of Canvas instance
course: {no default}            # Course ID from Canvas
assignment: {no default}        # Assignment ID from Canvas

allow_late: false               # Download late submissions
file_name: {no default}         # Name for the downloaded submission
```

### MarkUs

```yaml
lms: markus                     # Platform name
base_url: {no default}          # Base URL of MarkUs instance
assignment: {no default}        # Assignment short identifier

allow_late: false               # Download late submissions
file_names: null                # Files to get; If null, get all in zip

default_criteria: tests         # Default criteria for test cases
```

## General

```yaml
report: report.txt              # Report file to be generated
report_header: null             # Header text for report                 
marksheet: marksheet.yml        # Marksheet to be used

testing_dir: .                  # Testing dir, relative to student dir.
imports: []                     # List of files/dirs to be imported.

compile: echo "Compiling..."    # Command to compile the code
compile_log: compile.log        # File to output compilation logs
compile_check: null             # Command to check successful compile
include_compile_log: true       # Include compile logs in report

tests:
    - description: ""               # Description for test
      mark: 1                       # Marks for test case
      before: null                  # Setup command before test
      command: {no default}         # Command to run test case
      after: null                   # Cleanup command after test
      exit_code: 0                  # Expected exit code for success
      timeout: 1                    # Max. seconds to run test case
      output: true                  # Output test logs to report
    - criteria: *default_criteria   # (MarkUs only) Test criteria
```