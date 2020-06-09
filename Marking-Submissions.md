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

---

## Configuration options

- The following defines the folder where all the compilation and testing should take place (for instance if you want to run the tests inside `<directory 1>`):
    ```yaml
    # Relative to assgn_dir/candidates/<student_id>/
    testing_dir: <directory 1>
    ```

- If the `--recompile` flag is used, the following defines the command for compilation, and the file to store the compilation logs in. If the compile command is `null`, nothing is run and no logs are made.
    ```yaml
    compile: <command>
    compile_log: <filename>
    ```

- The following defines a command that can be used to check for succesful compilation (ideally checking to see if the executable was formed). If provided, failing this check will not run the tests.
    ```yaml
    # If the commands exits with status 0, the check passed
    compile_check: <command>
    ```

- The following specifies the name of the marksheet to be used:
    ```yaml
    marksheet: <filename>
    ```

- The following specifies the name of the report file to be made:
    ```yaml
    report: <filename>
    ```

- The following specifies some text to be put at the top of report file o provide some information:
    ```yaml
    report_header: <text>
    ```

- The following specifies whether to add the compilation logs in the report file. If no compile option was given (and compile logs not made), then nothing is included regardless of this option.
    ```yaml
    include_compile_log: <true/false>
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
    description: <text>
    ```
- The amount of marks allocated to the test case:
    ```yaml
    mark: <number>
    ```
- Command to run some setup before the test case:
    ```yaml
    before: <command>
    ```
- Command to run the actual test case:
    ```yaml
    command: <command>
    ```
- Command to run some cleanup after the test case is done:
    ```yaml
    after: <command>
    ```
- Time (in seconds) allotted to the test case before timing out:
    ```yaml
    timeout: <number>
    ```
- Expected exit code of the test command on success (used to check if the test passed):
    ```yaml
    exit_code: <int>
    ```
- Whether to output the logs for this test case to the report:
    ```yaml
    output: <true/false>
    ```
- Criteria to count the test marks for. For more information, look at [MarkUs specific upload configurations](https://github.com/mustafaquraish/marker/wiki/Uploading-Marks#markus-specific).
    ```yaml
    criteria: <criteria>
    ```