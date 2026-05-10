# Iterative templates


**W**orking with C and Go, these iterative templates focus on the patterns most common in those languages, particularly for the 42 and 01 Founders curricula.1. The "Two-Pointer" TemplateThis is essential for string manipulation, sorting, and array searching. It is the iterative equivalent of many "divide and conquer" recursive algorithms.Common Use: `strrev`, `isPalindrome`, `reverseArray`.
```go
func TwoPointer(input []rune) {
    left := 0
    right := len(input) - 1

    for left < right {
        // Perform action (e.g., Swap)
        input[left], input[right] = input[right], input[left]
        
        // Move pointers toward each other
        left++
        right--
    }
}
```
2. The "Sliding Window" TemplateThis is used when you need to find a sub-segment of data (a "window") that meets a certain criteria.Common Use: Finding the longest substring without repeating characters or the smallest sum in an array.
```go
func SlidingWindow(arr []int, k int) int {
    currentSum := 0
    // 1. Build the initial window
    for i := 0; i < k; i++ {
        currentSum += arr[i]
    }

    maxSum := currentSum

    // 2. Slide the window
    for i := k; i < len(arr); i++ {
        // Add the new element, subtract the element that left the window
        currentSum += arr[i] - arr[i-k]
        if currentSum > maxSum {
            maxSum = currentSum
        }
    }
    return maxSum
}
```
3. The "Sentinel/State Machine" TemplateThis is incredibly useful for parsing strings where the logic changes based on what you just saw (e.g., skipping spaces, then reading a sign, then reading numbers).Common Use: `Atoi`,` Split`, `WordCount`.

```go
func StateMachine(s string) {
    // States: 0 = searching, 1 = processing
    state := 0 
    
    for _, char := range s {
        if isDelimiter(char) {
            state = 0
            // Handle end of a token
        } else if state == 0 {
            state = 1
            // Handle start of a new token
        }
        
        if state == 1 {
            // Logic for being "inside" the target data
        }
    }
}
```
4. The "Bitmask/Toggle" TemplateUseful for generating combinations or checking sets where you don't want to use heavy memory.Common Use: printcomb, printcomb2, or finding unique characters.
```go
func BitmaskCheck(s string) bool {
    var mask int32 = 0
    for _, char := range s {
        val := char - 'a'
        // If the bit is already set, we found a duplicate
        if (mask & (1 << val)) > 0 {
            return false
        }
        // Toggle the bit to 'on'
        mask |= (1 << val)
    }
    return true
}
```

## **Which to use for Quest 03?**

| Task | Recommended Template | Why? |
| :---- | :---- | :---- |
| **strrev** | **Two-Pointer** | Most efficient way to swap characters in place. |
| **printcomb2** | **Nested Loops** | Since it's a fixed depth (2 numbers), simple nesting is clearer than a bitmask. |
| **Atoi** | **State Machine** | You need to skip spaces, check for one sign, and then read digits. |

