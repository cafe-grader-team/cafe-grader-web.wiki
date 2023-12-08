# Overview

Adding a problem can be done by preparing an archive file and upload it to the system in the problem import page (`/problems/import`). The use must give the name of the problem and the system will create a new problem with the given name, or modifying the existing problem with the same name. The archive may contain multiple files and the system will read the file from the predefined directory structure and pattern. These directories and patterns and many parameters can also be configured in the `config.yml` file located anywhere in the system.

# Directory Structure and pattern

If any of these directories exists, the system will assume the content of the directories, or file, as the type identified by the name.
* `managers` contains managers file
* `model_solutions` contains model solutions
* `checker` contains the custom checker
* `attachment` contains any attachment of the problem that will be available for the users.
* Any `.pdf` files located anywhere will be assumed to be the problem statement.

## Testcases

## config.yml