#### `marker run [...options...] [assgn_dir]`

Arguments:
- `-h`, `--help`: Show help message
- `assgn_dir`: The top-level assignment directory (Default: current directory)
- `--config cfg`: The marker configuration file (Default: `assgn_dir/config.yml`)
- `--all`, `-a`: Ignore the marksheet and mark all submissions
- `--recompile`, `-r`: Force recompile submissions being marked
- `--no-parallel`, `-n`: Don't mark the assignments in parallel. Useful if tests are timing out due to CPU being loaded.

---

Runs all the specified test cases for the submissions, generates the report files and outputs the list of marks (per test) for each submission into the marksheet. The report files are stored inside the testing directory provided.

**Note 1:** By default, the marker only runs on the unmarked submissions in the 
marksheet. This is convenient to be able to remark a student/group (and *only* them) by just manually clearing their mark. This can be overridden with the `--all` or `-a` flag.

**Note 2:** Because of running several processes in parallel, sometimes the CPU gets loaded causes tests to timeout when they really shouldn't. Running a quick grep with 
```sh
grep "Timed out" assgn_dir/candidates/*/testing_dir/report_file
```
should tell you roughly how many of them are being timed out. If this numbers seems too high, try running the marker with the `--no-parallel` flag.

**Note 3.1:** (MarkUs) The criteria are not used during marking. The marks for all the test cases are simply stored in a list. When uploading the marks, they are accumulated into the respective criteria. 

**Note 3.2:** (Canvas) Mark breakdowns are not supported in the gradesheet. The list of marks for each submission is summed for a total mark which is then uploaded. The report files will contain the breakdown.

---

## Configuration options

- The following defines the folder where all the compilation and testing should take place (for instance if you want to run the tests inside `<directory 1>`):
    ```yaml
    # Relative to assgn_dir/candidates/<student_id>/
    testing_dir: <directory 1>      # (DEFAULT: ".", current)
    ```

- If the `--recompile` flag is used, the following defines the command for compilation, and the file to store the compilation logs in:
    ```yaml
    compile: <compile command>      # (DEFAULT: "echo Compiling...")
    compile_log: <filename>         # (DEFAULT: compile.log)
    ```

- The following defines a command that can be used to check for succesful compilation (ideally checking to see if the executable was formed). If provided, failing this check will not run the tests.
    ```yaml
    # If the commands exits with status 0, the check passed
    compile_check: <command>        # (DEFAULT: null; no check)
    ```

- The following specifies the name of the marksheet to be used:
    ```yaml
    marksheet: <filename>           # (DEFAULT: marksheet.yml)
    ```

- The following specifies the name of the report file to be made:
    ```yaml
    report: <filename>              # (DEFAULT: report.txt)
    ```

- The following specifies some text to be put at the top of report file o provide some information:
    ```yaml
    report_header: <text>           # (DEFAULT: null; no header)
    ```

- The following specifies whether to add the compilation logs in the report file:
    ```yaml
    include_compile_log: <true/false>   # (DEFAULT: true)
    ```
- Default criteria for the test cases if not individually specified. (MarkUs only; ignored for Canvas).
    ```yaml
    default_criteria: <criteria>        # (DEFAULT: tests)
    ```

---

## Test specifications

In the configuration file, there should be a field called `tests` containing an array of the required test cases. It would look something like:

```yaml
tests:
    - test 1 field 1        ‾|
      test 1 field 2         |  Test 1 config
      test 1 field 3        _|

    - test 2 field 1        ‾|
      test 2 field 2         |  Test 2 config
      test 2 field 3        _|
    
    -     ...  
```

For each test case, the following fields are available for configuration:

- Brief description of the test to add to the report:
    ```yaml
    description: <text>         # (DEFAULT: " ")
    ```
- The amount of marks allocated to the test case:
    ```yaml
    mark: <number>              # (DEFAULT: 1)
    ```
- Command to run some setup before the test case:
    ```yaml
    before: <command>           # (DEFAULT: null; do nothing)
    ```
- Command to run the actual test case:
    ```yaml
    command: <command>          # No default, must be given
    ```
- Command to run some cleanup after the test case is done:
    ```yaml
    after: <command>            # (DEFAULT: null; do nothing)
    ```
- Time (in seconds) allotted to the test case before timing out:
    ```yaml
    timeout: <number>           # (DEFAULT: 1)
    ```
- Expected exit code of the test command on success:
    ```yaml
    exit_code: <int>            # (DEFAULT: 0)
    ```
- Whether to output the logs for this test case to the report:
    ```yaml
    output: <true/false>        # (DEFAULT: true)
    ```
- Criteria to count the test marks for. (MarkUs only; ignored for Canvas).
    ```yaml
    criteria: <criteria>       # (DEFAULT: `default_criteria`)
    ```