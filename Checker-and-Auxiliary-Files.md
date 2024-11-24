# Overview
Checker and Auxiliary files are optional files that are used in the running, evaluating or scoring of the problem. Some auxiliary files are associated to the problem (such as *Attachment*) or associated with each dataset of the problem (such as *checker*, *managers*). There are 4 types of auxiliary files: 

* *Checker*- A program that is responsible for calculating score of the output of the contestant. Normally, the output of the contestant must match exactly with the dataset output to get the score. However, if we wish to allow multiple correct output, we can use checker to check if the output is correct.
* *Managers* - Source files that are visible, during both the compilation phase and evaluation phase, to the submission of the contestant. Typical use case is when the contestant submit a source file containing only function definition and the managers contain the `main()` function that calls the functions of the contestant. When using manager, the problem setter must indicate the file that is considered the `main file` to be compiled. 
* *Data Files* - A file that is only available to the evaluation phase. The file is available read-only and the same file is available to every testcase of the submission. Typically, this file provides a static file that the submission must read to do something.
* *Initializer* - A program that is executed only once per worker host in the system. In a problem that the submission must interact with other components, the initializers are used to do some initialization. Typical use case is for database problem where the initializer are used to load the data to the database. This is required because each worker may be in different host.

# Checker
A checker is an executable file that is responsible for calculating the score of the output of the contestant's submission. It can be either a script with shebang (e.g., `#!/usr/bin/env python`) or full executable file. The checker communicates with the system via command line arguments and via STDOUT and STDERR. For each testcase, the checker is run after the submission finished its execution successfully, i.e., the submission did not exceed the time limit and did not crash. The full path name of testcases input files, answer files and the output of the submission are passed to the checker via the command line. The system support two types of checker: CMS style and the original cafe-grader style. The different between these two types are the order of the command line argument and how the system expect the output of the checker. 

## CMS style
For this style, the `evaluation type` field of the dataset must be  `custom_cms`. The checker is called with following arguments.
* `ARGV[1]` - The full path name of the testcase input file.
* `ARGV[2]` - The full path name of the output of the submission of the contestant.
* `ARGV[3]` - The full path name of the testcase answer file.

The system expects the checker to produce one single line to STDOUT that contains only one floating point number in the range of 0.0 to 1.0, indicate the score for that testcase where 1.0 indicates full score. The actual score for the entire submission depends on the weight of that testcase which is defined in the dataset. In other words, the checker does not need to consider the weight of the testcase.

The checker can optionally produce one line to STDERR. This line is stored as a *comment* of the evaluation and is available to the contestant in the result page.

## cafe-grader style
For this style, the `evaluation type` field of the dataset must be  `custom_cafe`. The checker is called with following arguments.
* `ARGV[1]` - The name of the language of the submission.
* `ARGV[2]` - The running number of the testcase.
* `ARGV[3]` - The full path name of the testcase input file.
* `ARGV[4]` - The full path name of the output of the submission of the contestant.
* `ARGV[5]` - The full path name of the testcase answer file.

`ARGV[1]` and `ARGV[2]` are not typically used, however, it is there for backward compatibility.

Similar to the `custom_cms`, the system expect the checker to produce the scoring to the STDOUT, however, the format is not the same. For cafe-grader style the checker must produce exactly two line of output. The first line of output must be one of these strings `CORRECT`, `INCORRECT` or `COMMENT:xxx` where xxx can be any string. The scoring depends on the first line

* When the first line is `CORRECT`, the second line is not used and the score is set to maximum for that testcase. 
* When the first line is `INCORRECT`, the second line is not used and the score is set to zero.
* When the first line start with `COMMENT:`, the second line is must be a  floating point in the range 0.0 to 10.0 where 10.0 indicates full score. 

When the first line is `COMMENT:xxx` the string xxx is stored as a `comment` and is available to the contestant in the result page.

## Example
For illustration, consider a problem of printing all odd numbers between A and B, in any order. The input file of the testcase contains exactly two integers A and B where A < B. The problem definition allows output in any order, hence for the input where A = 4 and B = 9 the correct output can be `5 7 9` or `5 9 7` or `9 7 5` or any other permutation. For this problem, we need custom checker. The example of the checker in `custom_cms` style is given below.

Be noted that the comment printing to the STDERR is optional. In competitive contest, usually no comment is given in the checker.


    #!/usr/bin/env python3
    import sys

    # report zero score with comment
    def report_wrong(comment):
        print("0.0")
        sys.stderr.write(comment);
        exit(0);

    # report full score without comment
    def report_correct():
        print("1.0")
        exit(0);

    # read input file
    with open(sys.argv[1]) as input_file:
        A, B = [int(x) for x in next(input_file).split()] # read first line

    # dict to check whether the contestant print each number once
    avail = dict()

    # read contestant output
    with open(sys.argv[2]) as output_file:
        array = [int(x) for x in next (output_file).split()]

    # check each number
    for x in array:
        if avail.get(x) == True:
            # contestant prints duplicate number
            report_wrong("Duplicate number")
        if (x < A) or (x > B):
            report_wrong("Number out of range")
        if (x % 2 != 1):
            report_wrong("Not odd number")
        avail[x] = True

    # check if every number is avail
    for num in range(A,B):
        if (num % 2 == 1) and (avail.get(num) != True):
            report_wrong("Missing")

    report_correct()
