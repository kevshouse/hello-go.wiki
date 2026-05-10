# 01 Founders: Quest 03 - Optional Exercises
## Algorithmic Guide (Recursive & Optimized)

This document outlines the logic and algorithms for the remaining optional exercises in Quest 03 of the 01 Founders curriculum. Where applicable, recursive strategies are used for conciseness and ease of recall during exams.

---

## 1. PrintNbr (Integer to Runes)
The objective is to print an integer digit by digit using only a function that prints a single character (rune).

### Recursive Algorithm
1.  **Handle Negative Sign:** If the number is negative, print `'-'` and treat the number as positive.
2.  **Handle Minimum Int:** For the 64-bit minimum integer, the absolute value exceeds the maximum positive limit. Handle this as a special string case or by manipulating the last digit.
3.  **Base Case:** If the number is less than 10, print the digit: `(n + '0')`.
4.  **Recursive Step:** - Call `PrintNbr(n / 10)` (this goes deeper until the first digit is reached).
    - Upon returning from the call, print the current last digit: `(n % 10 + '0')`.

**Why Recursion?** It naturally handles the printing order (left-to-right) by using the function stack to "remember" the digits.

---

## 2. BasicAtoi & BasicAtoi2 (String to Integer)
Converting a string of digits into an actual integer type.

### Recursive Algorithm (with Accumulator)
To implement this recursively, we use a helper function: `Helper(string s, int acc)`.

1.  **Base Case:** If the string `s` is empty, return the accumulator `acc`.
2.  **Validation (for BasicAtoi2):** If the first character `s[0]` is not between `'0'` and `'9'`, return `0` (error state).
3.  **Recursive Step:**
    - Convert character to digit: `digit = s[0] - '0'`.
    - Calculate new accumulator: `new_acc = (acc * 10) + digit`.
    - Return `Helper(s[1:], new_acc)`.

**Note for Atoi (Full version):** Handle the '+' or '-' in the main function once, then pass the rest of the string to the recursive helper. Multiply by -1 at the very end if a minus sign was detected.

---

## 3. PrintComb2 (Double 2-Digit Combinations)
This exercise requires printing pairs of numbers from `00 01` to `98 99`.

### Nested Loop Algorithm
While recursion is possible, nested loops are the standard approach for combinations:

1.  **Outer Loop (i):** Iterate from `0` to `98`.
2.  **Inner Loop (j):** Iterate from `i + 1` to `99`.
3.  **Digit Extraction:**
    - For `i`: Tens digit is `i / 10`, Units digit is `i % 10`.
    - For `j`: Tens digit is `j / 10`, Units digit is `j % 10`.
4.  **Printing:**
    - Print `i_tens`, `i_units`, `space`, `j_tens`, `j_units`.
5.  **Separator:**
    - If `i == 98` and `j == 99`, do not print the comma. Otherwise, print `, `.

---

## Cheat Sheet: ASCII Conversion
| Conversion | Formula |
| :--- | :--- |
| **Digit to Rune** | `digit + '0'` (e.g., `5 + 48 = '5'`) |
| **Rune to Digit** | `rune - '0'` (e.g., `'5' - 48 = 5`) |
