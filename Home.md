Welcome to the marker wiki!

## Installation instructions

There are 2 ways to install the `marker` command on your system that encapsulates all the functionality:

### Through a package manager

Due to a name conflict with `marker`, this package is registered on pypi as `automark`. Install through `pip` using:
```
pip install automark
```
**Note:** Make sure that you have pip's installation directory in your PATH.

### Building from source

The following will clone this repo and build the marker from source. We will still use pip to install the local build on the machine.

```
git clone https://github.com/mustafaquraish/marker
cd marker
python -m setup.py bdist_wheel
pip install dist/*
```
Alternatively, the provided `Makefile` can perform the build and (re)installation steps automatically.

## General Information

All the utilities use (and assume) the following directory structure:

```yaml
assgn_dir/
├── marksheet.yml
├── candidates/
│   ├── student_1_id/
│   │   └── <code files>
│   ├── student_2_id/
│   │   └── <code files>
│   └── ...
└── extra-files/
    └── <files required for testing>
``` 

Basically, the top-level directory for the assignment submissions contains a `candidates` directory, in which there are separate directories for each student/group containing their submitted files. Additionally, the assignment directory also contains an `extra-files` directory which contains all the other common files needed for testing the student code.

The marker has the ability to download the student code, copy over the extra-files and compile the code, run tests, and upload the results back to the submission platform. Most of what the marker does can be set through the marker configuration file.

---

For details on each of the specific sub-commands and options for configuration, please look at the corresponding pages in the sidebar.