#### `marker download [-h] config [assgn_dir]`

Arguments:
- `-h`, `--help`: Show help message
- `config`: The marker configuration file
- `assgn_dir`: The top-level assignment directory. (Default: current directory)

---

The information from the configuration file is used to download the student submissions from the specified platform. If `assgn_dir` (or the directory along the path to it) does not exist, it will be created. 

Assuming `assgn_dir` is initially empty, the following directory structure will be created after the command finishes:

```yaml
assgn_dir/
├── candidates/
│   ├── student_1_id/
│   │   └── <submitted code files>
│   ├── student_2_id/
│   │   └── <submitted code files>
│   └── ...
└── extra-files/
    └── <empty>
```

---

## Platform specific configurations

### Canvas

- Since Canvas does not give you a way to restrict the file names of the submissions, it is recommended to only get the students to submit one file per Canvas assignment. The following line in the configuration controls what the file should be renamed to:
    ```yaml
    file_name: <filename>
    ```

- The following line enables / disables downloading of late submissions:
    ```yaml
    allow_late: <true/false>
    ```

### MarkUs

- You can only download collected submissions. By default, all the submitted files will be downloaded in a zip file. If you want to download them individually (unarchived), specify each of the wanted files as follows:
    ```yaml
    file_names:
        - <file 1>
        - <file 2>
        -   ...
    ```