#### `marker upload-reports [-h] [--config cfg] [assgn_dir]`

Arguments:
- `-h`, `--help`: Show help message
- `assgn_dir`: The top-level assignment directory (Default: current directory)
- `--config cfg`: The marker configuration file (Default: `assgn_dir/config.yml`)

---

For each submission, uploads the report file to the submission platform for the students to view. It assumes the reports are in the following path:
```
assgn_dir/candidates/<student_id>/<testing_dir>/<report>
```

- For Canvas, the file is uploaded as a submission comment (visible through SpeedGrader).

- For MarkUs, the file is uploaded to the feedback files section.

---

## Configuration options

- The testing directory used is specified in the configuration with:
    ```yaml
    # Relative to assgn_dir/candidates/<student_id>/
    testing_dir: <directory>        # (DEFAULT: ".", current)
    ```
- The expected report file name defined by:
    ```yaml
    report: <filename>              # (DEFAULT: report.txt)   
    ```