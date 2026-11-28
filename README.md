# Ex.No.6 AI-Assisted Programming and Debugging

# Date:28.11.2026
# Register no.212225040460
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

## AI Tools Required:
ChatGPT
Gemini
Microsoft Copilot

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.
## Prompt Used:
## Persona Pattern Prompt:
Act as an experienced Python programmer. Develop a Python program for a Student Mark Analysis System. The program should accept marks for five subjects, calculate the total marks, average, and grade. Use simple Python code with proper variable names and functions. Explain the code, identify possible bugs, optimize the code, explain its time complexity, and generate unit tests. Present the output clearly.

## student_analysis.py (Python) :
```
def analyze_marks(marks):
    total = sum(marks)
    average = total / len(marks)

    if average >= 90:
        grade = "A"
    elif average >= 75:
        grade = "B"
    elif average >= 50:
        grade = "C"
    else:
        grade = "F"

    return total, average, grade


marks = [90, 85, 80, 95, 75]

total, average, grade = analyze_marks(marks)

print("Total Marks:", total)
print("Average:", average)
print("Grade:", grade)

```
## Output:
```
Total Marks: 425
Average: 85.0
Grade: B
```
## student_analysis.c (C)
```
#include <stdio.h>

int main() {
    int marks[5] = {90, 85, 80, 95, 75};
    int total = 0;
    float average;
    char grade;

    for (int i = 0; i < 5; i++) {
        if (marks[i] < 0 || marks[i] > 100) {
            printf("Invalid Marks\n");
            return 0;
        }
        total += marks[i];
    }

    average = total / 5.0;

    if (average >= 90)
        grade = 'A';
    else if (average >= 75)
        grade = 'B';
    else if (average >= 50)
        grade = 'C';
    else
        grade = 'F';

    printf("Total Marks: %d\n", total);
    printf("Average: %.1f\n", average);
    printf("Grade: %c\n", grade);

    return 0;
}
```
## Output
```
Total Marks: 425
Average: 85.0
Grade: B
```
## StudentAnalysis.java (Java)
```
public class StudentAnalysis {

    public static void main(String[] args) {

        int[] marks = {90, 85, 80, 95, 75};
        int total = 0;

        for (int mark : marks) {
            if (mark < 0 || mark > 100) {
                System.out.println("Invalid Marks");
                return;
            }
            total += mark;
        }

        double average = total / 5.0;
        char grade;

        if (average >= 90)
            grade = 'A';
        else if (average >= 75)
            grade = 'B';
        else if (average >= 50)
            grade = 'C';
        else
            grade = 'F';

        System.out.println("Total Marks: " + total);
        System.out.println("Average: " + average);
        System.out.println("Grade: " + grade);
    }
}
```
## Output
```
Total Marks: 425
Average: 85.0
Grade: B
```

## OBJECTIVES

- To understand AI-assisted programming.
- To apply Persona Pattern for code generation.
- To generate Python code using multiple AI tools.
- To identify and correct bugs.
- To optimize program performance.
- To analyse time and space complexity.
- To generate and execute unit test cases.
- To compare manual coding and AI-assisted coding.


## REQUIREMENTS ANALYSIS

| Requirement Type | Description |
|---|---|
| Functional Requirement | Calculate total marks, average and grade. |
| Input Requirement | Marks of five subjects. |
| Processing Requirement | Calculate total and average and determine grade. |
| Output Requirement | Display total marks, average and grade. |
| Validation Requirement | Validate marks between 0 and 100. |

## SYSTEM DESIGN

| Component | Description |
|---|---|
| Input Module | Receives subject marks. |
| Validation Module | Checks valid marks. |
| Calculation Module | Calculates total and average. |
| Grade Module | Determines the grade. |
| Output Module | Displays results. |


## Code Quality Analysis:

| Criteria | Analysis |
|---|---|
| Code Quality | Simple, readable and understandable |
| Bugs | Division by zero may occur if an empty list is provided |
| Optimization | Using `sum()` makes calculation simple and efficient |
| Time Complexity | O(n) |
| Unit Testing | Test different mark values and empty input |
| AI Assistance | AI helps generate, debug and explain code |


## Unit Test Cases:
| Test Case | Input | Expected Output |
|---|---|---|
| 1 | `[90,85,80,95,75]` | Grade B |
| 2 | `[95,95,95,95,95]` | Grade A |
| 3 | `[60,60,60,60,60]` | Grade C |
| 4 | `[20,30,40,30,20]` | Grade F |


## Manual Coding vs AI-Assisted Coding:

| Manual Coding | AI-Assisted Coding |
|---|---|
| Code is written manually. | Code is generated with AI assistance. |
| Requires more time. | Saves development time. |
| Debugging is done manually. | AI helps identify possible bugs. |
| Optimization requires programmer knowledge. | AI suggests optimization techniques. |
| Unit tests are written manually. | AI can generate unit test cases. |

## TESTING AND VALIDATION

| Testing Type | Purpose |
|---|---|
| Functional Testing | Checks the functionality of the program. |
| Input Validation Testing | Checks valid and invalid inputs. |
| Boundary Testing | Tests marks at the minimum and maximum values. |
| Unit Testing | Tests individual functions. |
| Output Testing | Checks the expected output. |

## FINAL OBSERVATION
| Observation | Result |
|---|---|
| Code Generation | Successfully generated using AI prompts. |
| Bug Identification | Possible errors were identified. |
| Code Optimization | Code was improved using validation and functions. |
| Complexity Analysis | Time complexity was analysed. |
| Unit Testing | Multiple test cases were created. |
| AI Comparison | Multiple AI tools were compared. |

# Conclusion:
AI tools help programmers generate code, identify bugs, optimize programs, explain complexity, and generate unit tests. Comparing outputs from multiple AI tools helps improve programming knowledge and code quality.

# Result: 
The Python, C and Java programs were successfully generated using AI-assisted programming techniques. The code was analysed for quality, bugs, optimization, complexity and unit testing. The outputs of multiple AI tools were compared successfully.
