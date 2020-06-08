#### `marker upload-marks [-h] [--config cfg] [assgn_dir]`

Arguments:
- `-h`, `--help`: Show help message
- `assgn_dir`: The top-level assignment directory (Default: current directory)
- `--config cfg`: The marker configuration file (Default: `assgn_dir/config.yml`)

---

Reads the marks for each (marked) submission from the marksheet and uploads them to the submission platform.

**MarkUs:** The per-test marks list is loaded from the marksheet, and the configuration is used to accumulate them into per-criteria marks, which are then uploaded.

**Canvas:** Mark breakdowns are not supported in the gradesheet. The list of marks for each submission is summed for a total mark which is then uploaded. The report files will contain the breakdown.

---

## Configuration options

- The marksheet used is specified in the configuration with:
    ```yaml
    marksheet: <filename>               # (DEFAULT: marksheet.yml)
    ```

### MarkUs specific

The following options are to assist breaking down the marks per-criteria for MarkUs. If given for Canvas, they are simply ignored.

- Default criteria for the test cases if not individually specified.
    ```yaml
    default_criteria: <criteria>        # (DEFAULT: tests)
    ```

- *For each test case*, which criteria to count the test marks towards.
    ```yaml
    tests:
        - (options for test 1)
          criteria: <criteria>          # (DEFAULT: `default_criteria`)
          (options for test 1)

        - ...          
    ```