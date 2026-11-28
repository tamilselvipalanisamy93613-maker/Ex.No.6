# Ex.No.6 AI-Assisted Programming and Debugging

# Date:28.11.2026
# Register no.212225040460
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

#AI Tools Required:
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

## Python Code:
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

# Conclusion:
AI tools help programmers generate code, identify bugs, optimize programs, explain complexity, and generate unit tests. Comparing outputs from multiple AI tools helps improve programming knowledge and code quality.

# Result: 
The corresponding Prompt is executed successfully.
