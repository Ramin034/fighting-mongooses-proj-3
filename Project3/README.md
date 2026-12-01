# Project 3 – Functional Programming with Common Lisp

- **Team:** Fighting Mongooses
- **Members:** Ramin, Keith, and Zaven

## Running the tests

With SBCL installed, run these commands from the repository root:

```sh
cd Project3
sbcl --script tests.lisp
```

The test script loads `fighting_mongooses_project3.lisp` and prints the function, input, expected result, actual result, and pass/fail status for each case.

## Program structure

- `fighting_mongooses_project3.lisp` contains the implementation, grouped into set operations, Boolean logic, list processing, merge sort, and the Student Course Analyzer.
- `tests.lisp` loads the implementation and runs test cases for each section, including a sample dataset for the Student Course Analyzer.

## Implemented functions

| Section | Functions and behavior |
| --- | --- |
| Set operations | `set-member` checks membership. `set-union`, `set-intersection`, `set-diff`, and `set-symmetric-diff` combine or compare sets while preserving the required element order. |
| Boolean logic | `boolean-xor`, `boolean-implies`, and `boolean-iff` implement their logical operators. `boolean-eval` evaluates nested expressions, and `boolean-simplify` applies the required rules until the expression stops changing. |
| List processing | `list-reverse` reverses a list, `list-flatten` flattens nested lists, `list-remove-duplicates` keeps first occurrences, and `list-palindrome` checks whether a list reads the same in both directions. |
| Merge sort | `merge-sort` recursively splits, sorts, and merges lists. Use `#'<` for ascending order or `#'>` for descending order. Duplicates are retained. |
| Student Course Analyzer | `get-student-courses` returns a student's course IDs, `student-average` computes their mean grade, and `common-courses` finds shared courses in the first student's course order. |

## How the program works

The implementation uses recursion rather than loops and does not modify the input lists. Most list functions process the first element and recurse on the rest. The Student Course Analyzer reads records of the form `(student-id (course-id grade) ...)` and reuses `set-intersection` to find shared courses.

=============================================================================
Keith's Claude Use
= Context for the Lisp language.
= Explaination of project instructions and what my parts entailed.
= Commenting.
= Debugging.
= Code optimization.

Additional note: I apologize for the single push. I sat on the repo invite
for too long and it expired. I was able to pull and complete my section 
while waiting for a new invite.
=============================================================================


