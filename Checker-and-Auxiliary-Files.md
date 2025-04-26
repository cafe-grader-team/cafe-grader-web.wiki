# Overview

**Checker** and **auxiliary files** are optional components used during the execution, evaluation, or scoring of a problem in the *cafe-grader* system. Some auxiliary files are associated with the overall problem (e.g., *Attachment*), while others are tied to individual datasets (e.g., *Checker*, *Managers*). There are four types of auxiliary files:

- **Checker** – A program that determines the score of a contestant's output. By default, outputs must match exactly to earn a score. However, checkers can be used to allow for multiple valid outputs by verifying correctness programmatically.
- **Managers** – Source files visible during both compilation and evaluation phases. These are used when the contestant submits only a function implementation. The *manager* typically includes a `main()` function that calls the contestant's code. When using managers, the problem setter must specify the file that acts as the main entry point.
- **Data Files** – Files available in read-only mode during evaluation. The same file is accessible for every testcase and is typically used to provide static data that the submission must read.
- **Initializer** – A program executed once per worker host. This is useful when the problem requires external setup, such as loading data into a database. Since different workers may run on different hosts, initializers help ensure a consistent starting state.

---

# Checker

A **checker** is an executable file that scores the output of a contestant’s submission. It can be either a script with a shebang line (e.g., `#!/usr/bin/env python`) or a compiled binary. Checkers receive input via command-line arguments and communicate results through `STDOUT` and optionally `STDERR`.

The checker is executed after the submission finishes successfully—i.e., it does not crash or exceed the time limit. Input file paths, expected outputs, and contestant outputs are passed as arguments. *cafe-grader* supports two checker styles: **CMS** and **cafe-grader**. These differ in argument order and expected output format.

---

## CMS Style

For this style, the dataset's `evaluation type` must be set to `custom_cms`. The checker receives:

- `ARGV[1]` – Full path to the testcase input file  
- `ARGV[2]` – Full path to the contestant's output  
- `ARGV[3]` – Full path to the expected answer file  

The checker must print a single line to `STDOUT` containing a floating-point number between `0.0` and `1.0`, representing the score for the testcase (`1.0` for full score). Testcase weights are handled by the system, so the checker only needs to determine the correctness of the specific testcase.

The checker may also print a line to `STDERR`—this becomes a *comment* visible to contestants on the result page.

---

## cafe-grader Style

For this style, the dataset's `evaluation type` must be set to `custom_cafe`. The checker receives:

- `ARGV[1]` – Submission language name  
- `ARGV[2]` – Testcase number  
- `ARGV[3]` – Full path to the testcase input file  
- `ARGV[4]` – Full path to the contestant's output  
- `ARGV[5]` – Full path to the expected answer file  

`ARGV[1]` and `ARGV[2]` are provided for backward compatibility and are typically unused.

This style requires the checker to output **two lines** to `STDOUT`:

1. A line with either:
   - `CORRECT` – Full score (no need to read second line)
   - `INCORRECT` – Zero score
   - `COMMENT:xxx` – A comment followed by a score (see below)

2. A floating-point score in the range `0.0` to `10.0`, only used when the first line starts with `COMMENT:`. A score of `10.0` corresponds to full marks. The `xxx` in the comment will be shown to the contestant on the result page.

---

## Example

Suppose the problem is to print all **odd numbers** between two integers `A` and `B` (inclusive), in any order. A valid output for input `4 9` could be `5 7 9`, `5 9 7`, `9 7 5`, etc. Since multiple correct outputs are allowed, a custom checker is needed.

Below is an example of a `custom_cms` style checker written in Python:

```python
#!/usr/bin/env python3
import sys

def report_wrong(comment):
    print("0.0")
    sys.stderr.write(comment)
    exit(0)

def report_correct():
    print("1.0")
    exit(0)

# Read A and B
with open(sys.argv[1]) as input_file:
    A, B = [int(x) for x in next(input_file).split()]

# Dictionary to track numbers
avail = {}

# Read contestant output
with open(sys.argv[2]) as output_file:
    array = [int(x) for x in next(output_file).split()]

for x in array:
    if avail.get(x):
        report_wrong("Duplicate number")
    if x < A or x > B:
        report_wrong("Number out of range")
    if x % 2 != 1:
        report_wrong("Not odd number")
    avail[x] = True

# Check for missing numbers
for num in range(A, B + 1):
    if num % 2 == 1 and not avail.get(num):
        report_wrong("Missing")

report_correct()
