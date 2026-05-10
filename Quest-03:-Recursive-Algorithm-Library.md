# Quest 03: Recursive Algorithm Library
## Exam-Ready Skeleton Patterns

This file contains the core recursive logic for the Optional functions in Quest 03. These patterns are designed to be concise for easy recall during Piscine exams.

---

## 1. PrintNbr (Integer to Runes)
This algorithm avoids built-in conversion functions by using the recursion stack to print digits in the correct order.

### Logic
1.  **Handle Signs & Edge Cases:** If the number is negative, print `'-'` and continue with the absolute value.
2.  **Base Case:** If the number is between 0 and 9, print it as a rune: `(n + '0')`.
3.  **Recursive Step:** 
    - Call `PrintNbr(n / 10)` first to reach the leading digits.
    - Upon returning, print the current digit: `(n % 10 + '0')`.

---

## 2. BasicAtoi & BasicAtoi2 (String to Integer)
Uses a **Helper Function** with an **Accumulator** to build the number from left to right.

### Logic
1.  **Sign Handling (Main):** Check for `'+'` or `'-'`. Store the sign and pass the remainder of the string to the helper.
2.  **Helper Function (Helper(s, acc)):**
    - **Base Case:** If the string is empty, return the `acc`.
    - **Validation (for Atoi2):** If `s[0]` is not a digit, return `0`.
    - **Recursive Step:** Convert `s[0]` to an int, update `acc = (acc * 10) + digit`, and return `Helper(s[1:], acc)`.

---

## 3. StrRev (String Reversal)
There are two ways to do this recursively. The **Head Recursive** approach is the easiest to remember.

### Logic (Head Recursion)
1.  **Base Case:** If the string is empty or has a length of 1, return the string as-is.
2.  **Recursive Step:**
    - Return `StrRev(s[1:]) + s[0]`.
    - *Example:* `StrRev("abc")` becomes `StrRev("bc") + "a"`, which becomes `(StrRev("c") + "b") + "a"`, resulting in `"cba"`.

### Logic (Two-Pointer Swap)
1.  **Base Case:** If the `left` index $\ge$ `right` index, return.
2.  **Swap:** Swap `s[left]` and `s[right]`.
3.  **Recursive Step:** Call `StrRev(s, left + 1, right - 1)`.

---

## Recursive Efficiency Cheat Sheet
| Function | Time Complexity | Stack Depth |
| :--- | :--- | :--- |
| **PrintNbr** | $O(\log n)$ | Max 19 calls (64-bit int) |
| **Atoi** | $O(n)$ | Equal to string length |
| **StrRev** | $O(n)$ | Equal to string length |