#### `marker prepare [-h] [--src src_dir] config [assgn_dir]`

Arguments:
- `-h`, `--help`: Show help message
- `config`: The marker configuration file
- `assgn_dir`: The top-level assignment directory. (Default: current directory)
- `-s src_dir`, `--src src_dir`: Directory that initially contains all the testing files (Default: directory of the configuration file)

---

The specified files / folders are copied over from the source directory into the `extra-files` directory in `assgn_dir`, and then copied over into each of the student directories inside `candidates`.

All the code in the students directory is then compiled, and an empty marksheet is generated for the automarker. The configuration file is also **(hard) linked** to `assgn_dir/config.yml` so it doesn't have to be specified by the other scripts (unless needed).

---

## Configuration options

- The following specifies which files/directories to import from `src_dir` into `assgn_dirs/candidates/<student_id>/`:
    ```yaml
    import:                         # (DEFAULT : No files imported)
        - <file 1>
        - <file 2>
        - <directory 1>
    ```

- The following defines the folder where all the compilation and testing should take place (for instance if you want to run the tests inside `<directory 1>`):
    ```yaml
    # RELATIVE to assgn_dir/candidates/<student_id>/
    testing_dir: <directory 1>      # (DEFAULT: ".", current)
    ```

- The following defines the command for compilation, and the file to store the compilation logs in:
    ```yaml
    compile: <compile command>      # (DEFAULT: "echo Compiling...")

    compile_log: <filename>         # (DEFAULT: compile.log)
    ```

- The following specifies the name of the marksheet to be created:
    ```yaml
    marksheet: <filename>           # (DEFAULT: marksheet.yml)
    ```

<!-- 
For instance, if the source directory contains:
```yaml
src_dir/
├── starer_code.c
├── marker-config.yml
├── Makefile
└── Testing
    └── unittest.c
```

and the configuration file has:
```yaml
# Files to import from src_dir
imports:
    - Makefile
    - Testing
```

Then running `marker prepare src_dir/marker-config.yml assgn_dir` will give you:

```yaml
assgn_dir/
├── config.yml      (hard link to src_dir/marker-config.yml)
├── marksheet.yml
├── candidates/
│   ├── student_1_id/
│   │   └── <submitted code files>
│   │   ├── Makefile
│   │   └── Testing
│   │       └── unittest.c
│   └── ...
└── extra-files/
    ├── Makefile
    └── Testing
        └── unittest.c
``` 
-->
