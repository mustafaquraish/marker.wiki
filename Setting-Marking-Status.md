#### `marker set-status [-h] [--config cfg] {complete,incomplete} [assgn_dir]`

Arguments:
- `-h`, `--help`: Show help message
- `status`: A value of `complete` or `incomplete` 
- `assgn_dir`: The top-level assignment directory (Default: current directory)
- `--config cfg`: The marker configuration file (Default: `assgn_dir/config.yml`)

---

Sets the marking status of all the students in the marksheet to the given value. This is necessary in order to release marks on MarkUs.

---

## Configuration options

- The marksheet used is specified in the configuration with:
    ```yaml
    marksheet: <filename>               # (DEFAULT: marksheet.yml)
    ```