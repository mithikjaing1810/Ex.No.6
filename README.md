# EXP 6 – AI-Assisted Programming and Debugging

**Name:** Mithik jain G


**Register No:** 212224240087

## 1. AIM

To write and implement Python code that integrates with multiple AI tools to automate the tasks of interacting with APIs, comparing outputs, and generating actionable insights through AI-assisted programming and debugging.

## 2. OBJECTIVE

To learn how to design effective prompts for AI tools to assist in programming tasks related to mini and final-year projects.

The main objective is to understand how AI tools can help with:

- Writing Python, C, and Java programs.
- Integrating programs with APIs.
- Identifying and fixing bugs.
- Optimizing code performance.
- Analyzing time and space complexity.
- Generating unit test cases.
- Comparing manual coding with AI-assisted coding.

## 3. TOOLS USED

- **ChatGPT:** AI-assisted code generation and debugging.
- **Python:** Programming language.
- **C:** Programming language.
- **Java:** Programming language.
- **VS Code:** Code editor.
- **GitHub:** Project documentation and version control.

## 4. EXERCISE DESCRIPTION

In this exercise, AI tools are used to generate programs in Python, C, and Java.

The generated programs are tested and analyzed to understand how AI assists developers in programming and debugging.

### Tasks Performed

1. Generate programs using AI.
2. Execute the generated programs.
3. Identify errors and bugs.
4. Debug and correct the programs.
5. Optimize the code.
6. Analyze time and space complexity.
7. Generate unit test cases.
8. Compare manual programming with AI-assisted programming.

## 5. AI-ASSISTED CODE GENERATION

### A. Python Program – Find the Largest Number in a List

**Prompt:**

```text
Write a Python program to find the largest number in a list.
Explain the code step by step and provide its time complexity.
```

**Code:**

```python
numbers = [10, 25, 5, 40, 15]

largest = numbers[0]

for num in numbers:
    if num > largest:
        largest = num

print("Largest number:", largest)
```

**Output:**

```text
Largest number: 40
```

### B. C Program – Find the Largest of Three Numbers

**Prompt:**

```text
Write a C program to find the largest of three numbers.
Explain the logic and identify possible errors.
```

**Code:**

```c
#include <stdio.h>

int main() {
    int a = 10, b = 25, c = 15;

    if (a >= b && a >= c)
        printf("Largest number: %d", a);
    else if (b >= a && b >= c)
        printf("Largest number: %d", b);
    else
        printf("Largest number: %d", c);

    return 0;
}
```

**Output:**

```text
Largest number: 25
```

### C. Java Program – Check Even or Odd

**Prompt:**

```text
Write a Java program to check whether a number is even or odd.
Explain the program and provide test cases.
```

**Code:**

```java
public class EvenOdd {
    public static void main(String[] args) {
        int number = 10;

        if (number % 2 == 0) {
            System.out.println("Even Number");
        } else {
            System.out.println("Odd Number");
        }
    }
}
```

**Output:**

```text
Even Number
```

## 6. BUG IDENTIFICATION AND DEBUGGING

AI tools can identify programming mistakes and suggest corrections.

### Example: Python Bug

**Incorrect Code:**

```python
a = 10
b = 0

print(a / b)
```

**Bug:**

Division by zero causes a `ZeroDivisionError` in Python.

**Corrected Code:**

```python
a = 10
b = 0

if b != 0:
    print(a / b)
else:
    print("Cannot divide by zero")
```

**Output:**

```text
Cannot divide by zero
```

## 7. CODE OPTIMIZATION

Optimization improves code efficiency and reduces unnecessary operations.

**Example:**

```python
numbers = [10, 20, 30, 40, 50]

total = sum(numbers)

print("Total:", total)
```

**Output:**

```text
Total: 150
```

Using Python's built-in `sum()` function makes the code shorter and easier to maintain.

## 8. TIME AND SPACE COMPLEXITY ANALYSIS

| Program | Time Complexity | Space Complexity |
|---|---|---|
| Python – Largest Number | O(n) | O(1) |
| C – Largest of Three | O(1) | O(1) |
| Java – Even or Odd | O(1) | O(1) |

### Explanation

- **O(1):** Constant time complexity.
- **O(n):** Time increases with the input size.
- **O(1) space:** Uses constant extra memory.

## 9. UNIT TESTING

Unit testing checks whether a program produces the expected output for different inputs.

### Python Example

**Code:**

```python
def find_largest(numbers):
    return max(numbers)


assert find_largest([10, 20, 30]) == 30
assert find_largest([5, 2, 1]) == 5
assert find_largest([-5, -2, -10]) == -2

print("All test cases passed!")
```

**Output:**

```text
All test cases passed!
```

## 10. MANUAL CODING VS AI-ASSISTED CODING

| Comparison | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code Generation | Written manually | Generated using AI prompts |
| Time | May take more time | Usually faster |
| Debugging | Manual error detection | AI suggests corrections |
| Learning | Improves problem-solving | Helps understand concepts |
| Optimization | Requires manual analysis | AI suggests improvements |
| Accuracy | Depends on programmer | Requires verification |

## 11. ADVANTAGES OF AI-ASSISTED PROGRAMMING

1. Reduces programming time.
2. Helps beginners understand coding concepts.
3. Identifies errors and suggests solutions.
4. Generates test cases.
5. Suggests code optimization techniques.
6. Improves programming productivity.

## 12. LIMITATIONS OF AI-ASSISTED PROGRAMMING

1. AI may generate incorrect code.
2. Generated code may contain bugs.
3. AI-generated solutions require testing.
4. Complex programs may need manual corrections.
5. Developers must understand the generated code.

## 13. RESULT

Successfully generated Python, C, and Java programs using AI tools. Identified and corrected programming errors, optimized code, analyzed time and space complexity, and generated unit test cases.

The exercise demonstrated the advantages and limitations of AI-assisted programming compared with manual coding.

## 14. CONCLUSION

AI-assisted programming makes software development faster and easier. AI tools help programmers generate code, debug errors, optimize solutions, and create test cases. However, programmers must understand, verify, and test AI-generated code before using it in real-world projects.

**AI is a programming assistant, not a replacement for programming knowledge.**

## FINAL RESULT

The corresponding prompts were executed successfully, and the generated programs were analyzed for code quality, debugging, optimization, complexity, and testing.
