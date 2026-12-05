# 📜 Master Cheat Sheet


## 📌 Dynamic Programming (DP)


### 198. House Robber


-   **Core Flaw & Doubts:**

    1.  **Choice Logic:** Thought choices were strictly alternating (odd/even indices) or greedy max values, forgetting that skipping multiple adjacent houses in a row can yield a higher sum.

    2.  **Base Case Confusion:** Forgot that at `dp[0]` there is only **1 house** available (no comparison needed). Got confused thinking `Math.max` was needed for `dp[0]` instead of `dp[1]`.

    3.  **Index Drift:** Forgot that current house `nums[i]` must be added to the maximum money from **two houses ago** (`dp[i-2]`), not just the previous house (`dp[i-1]`).

-   **Key Learnings & Mental Blueprint:**

    1.  **Choice at Step `i`:** Standing at house `i`, compare:

        $$\text{dp}[i] = \max(\text{nums}[i] + \text{dp}[i-2],\, \text{dp}[i-1])$$

        -   **Rob `i`:** Gain `nums[i]` + best total up to 2 houses ago (`dp[i-2]`).

        -   **Skip `i`:** Keep best total up to previous house (`dp[i-1]`).

    2.  **Base Cases Definition:**

        -   `dp[0] = nums[0]` $\rightarrow$ Only 1 house available, rob it directly.

        -   `dp[1] = Math.max(nums[0], nums[1])` $\rightarrow$ 2 houses available, pick the bigger one.



## 🌲 Trees & Recursion


### 100. Same Tree


-   **Core Flaw & Doubts:**

    1.  **Recursive Premature Return:** Tried returning `true` inside `if (checkLeft) return true;` without checking the `right` subtree first.

    2.  **Null Pointer Fear:** Was confused about how checking `p.val != q.val` without prior separate `if (p != null)` blocks wouldn't throw a `NullPointerException`.

    3.  **Trial & Error Return Statement:** Used nested `if-else` blocks and guessed the trailing `return false;` at the end instead of combining subtree recursive results logically.

-   **Key Learnings & Short-Circuit Concept:**

    -   **Condition:** `if (p == null || q == null || p.val != q.val) return false;`

    -   **Java Short-Circuit Rule:** Evaluates **Left $\rightarrow$ Right**. If `p` is `null`, Java stops instantly and returns `false`. `p.val` only runs if both `p` and `q` are already guaranteed **NOT null**.

    -   **Subtree Combining:** Both branches must match, so pass subtrees directly into the boolean operator: `return isSameTree(p.left, q.left) && isSameTree(p.right, q.right);`



### 101. Symmetric Tree _(Solved First Try! 🎉)_


-   **Core Flaw & Doubts:**

    -   None! Applied the _Same Tree_ framework independently on the first attempt.

-   **Key Learnings & Mental Blueprint:**

    -   **Helper Pattern:** Convert single-root tree problems into a two-node comparison by defining `helper(nodeA, nodeB)`.

    -   **Mirror Logic:** Cross-compare subtrees:

        -   Outer nodes: `(left.left, right.right)`

        -   Inner nodes: `(left.right, right.left)`

    -   **The 3-Step QC Checklist:**

        1.  Both null $\rightarrow$ `return true`

        2.  One null OR values mismatch $\rightarrow$ `return false`

        3.  Current nodes valid $\rightarrow$ combine recursive checks with `&&`



### 104. Maximum Depth of Binary Tree _(Solved First Try! 🎉)_


-   **Core Flaw & Doubts:**

    1.  **Top-Down Over-engineering:** Initially used an accumulator parameter (`val + 1`) in a helper function before realizing single-tree property problems don't need helper parameters.

    2.  **Early `+1` Drift:** Added `+1` during child calls (`left + 1`) instead of adding `1` to the combined result at the parent level.

-   **Key Learnings & Mental Blueprint:**

    -   **No Helper Required:** When evaluating a property of a single tree, recurse directly on `root.left` and `root.right`.

    -   **Bottom-Up Heights:** Delegate child subtree heights first, then add `1` for the current node:

        $$\text{depth}(root) = \max(\text{depth}(root.left),\, \text{depth}(root.right)) + 1$$

### 111. Minimum Depth of Binary Tree


* **Core Flaw & Doubts:**
    1. **The Blind `Math.min` Trap:** Assuming `Math.min(minDepth(left), minDepth(right)) + 1` works unconditionally like Max Depth. On a skewed tree (e.g., `1 -> 2 -> null`), a missing branch returns `0`, causing `Math.min(0, depth(2))` to select `0` and incorrectly classify a non-leaf node as depth 1.
    2. **Over-engineering with Helpers (`Integer.MAX_VALUE`):** Tried introducing a helper function returning `Integer.MAX_VALUE` for `null` nodes to prevent `Math.min` from choosing 0. This is unnecessary overhead when direct flow control works cleanly.
* **Key Learnings & Mental Blueprint:**
    * **Definition of a Leaf Node:** A leaf **must** have both `left == null` and `right == null`. You cannot terminate a path early at a non-existent child.
    * **Missing Subtree Guard:** If one child is missing (`left == 0` or `right == 0`), force the depth calculation down the non-null path instead of running `Math.min`:
      ```java
      public int minDepth(TreeNode root) {
          if (root == null) return 0;
  
  
          int left = minDepth(root.left);
          int right = minDepth(root.right);
  
  
          // Skewed cases: If one child is missing, ignore its 0 value!
          if (left == 0) return right + 1;
          if (right == 0) return left + 1;
  
  
          // Both children exist: safe to take minimum
          return Math.min(left, right) + 1;
      }
      ```        


### 108. Convert Sorted Array to Binary Search Tree


-   **Core Flaw & Doubts:**

    1.  **Iterative Standard BST Insertion Trap:** Tried creating a root from `nums.length / 2` and iteratively inserting remaining elements using standard `insert(val, root)`. This creates tall, unbalanced trees depending on insertion order.

    2.  **Initial Index Boundary Confusion:** Called `insert(nums, 0, nums.length)`, passing `nums.length` instead of `nums.length - 1`, causing potential `ArrayIndexOutOfBoundsException`.

    3.  **Midpoint Formula Confusion:**

        -   Accidentally wrote `left + ((left + right) / 2)` which added `left` twice and overshot bounds.

        -   Fixed formula required: `left + (right - left) / 2` (or `(left + right) / 2`).

-   **Key Learnings & Mental Blueprint:**

    -   **Height-Balance Rule:** Every single subtree must choose its **exact middle element** as root. Standard iterative BST insertion fails this.

    -   **Divide & Conquer Formula:**

        $$\text{mid} = \text{left} + \frac{\text{right} - \text{left}}{2}$$

    -   **Recursive Construction:** Build top-down by setting left and right subtrees in constructor/assignments:

        Java

        ```
        return new TreeNode(
            nums[mid],
            insert(nums, left, mid - 1),
            insert(nums, mid + 1, right)
        );
        
        ```



## 🎯 Two Pointers & Fast/Slow Pointers


### 977. Squares of a Sorted Array


-   **Core Flaw & Doubts:**

    1.  **Brute Force Overhead:** Initially squared elements in-place and used `Arrays.sort()`, leading to $O(N \log N)$ time instead of optimal $O(N)$.

    2.  **Filling Order Misstep:** Tried filling `res` from index `0` going forward. Because negative numbers turn positive when squared, the absolute **largest** squared values live at the extreme outer edges (`x = 0` or `y = nums.length - 1`). Filling forward placed large numbers at the start of `res` and ruined the sorted order.

-   **Key Learnings & Mental Blueprint:**

    -   **Extreme Outer Edges Strategy:** In a sorted array, the largest squared values are always at the boundaries (index `0` or `nums.length - 1`).

    -   **Backwards Placement (`i = nums.length - 1` down to `0`):** Because your two pointers pick the largest elements first, you MUST fill `res` backwards from right to left:

        Java

        ```
        int x = 0, y = nums.length - 1, i = nums.length - 1;
        int[] res = new int[nums.length];
        
        while (x <= y) {
            if (nums[x] * nums[x] > nums[y] * nums[y]) {
                res[i--] = nums[x] * nums[x++];
            } else {
                res[i--] = nums[y] * nums[y--];
            }
        }
        
        ```



### 202. Happy Number


-   **Core Flaw & Doubts:**

    1.  **Infinite Loop Trap:** Getting stuck in an endless loop for unhappy numbers because the condition `while(n != 1)` never triggers when values cycle repeatedly.

    2.  **Cycle Detection Confusion:** Assuming complex mathematical set rules were required instead of modeling repeated number states cleanly.

-   **Key Learnings & Mental Blueprint:**

    -   **Implicit Linked List Conversion:** Treat the sequence of numbers generated by sum-of-squared-digits as a linked list:

        -   Current number $n \rightarrow$ Node value

        -   Next function `sumOfSquares(n)` $\rightarrow$ `.next` pointer

    -   **Floyd’s Fast & Slow Pointers ($O(1)$ Space):** Advance `slow` by 1 step (`sumOfSquares(slow)`) and `fast` by 2 steps (`sumOfSquares(sumOfSquares(fast))`).

        -   **Happy Number:** `fast` (or `slow`) reaches `1`.

        -   **Unhappy Number:** `slow` and `fast` meet at the same non-1 number inside the cycle.


        Java
        
        ```
        public boolean isHappy(int n) {
            int slow = n;
            int fast = n;
        
            do {
                slow = sumOfSquares(slow);
                fast = sumOfSquares(sumOfSquares(fast));
            } while (slow != fast);
        
            return slow == 1;
        }
        
        private int sumOfSquares(int n) {
            int sum = 0;
            while (n > 0) {
                int digit = n % 10;
                sum += digit * digit;
                n /= 10;
            }
            return sum;
        }
        
        ```



## 🔗 Linked List


### 160. Intersection of Two Linked Lists


-   **Core Flaw & Doubts:**

    1.  **Brute Force Overhead:** Nested loop takes $O(A \times B)$ time.

    2.  **Wrong Head Switch:** Accidentally reset `skipA` back to `headA` instead of `headB`, preventing path equalization.

    3.  **Loop Termination Confusion:** Used `while (skipA != null)`, which either caused infinite loops (after switching) or terminated early before switching.

    4.  **No-Intersection Doubt:** Was confused about why `return skipA` works when there's no intersection.

-   **Key Learnings & Mental Blueprint:**

    -   **Distance Equalization ($A + B = B + A$):** Traversing `List A -> List B` and `List B -> List A` forces both pointers to travel identical distances, guaranteeing they align at the intersection on the second pass.

    -   **Universal Exit Condition:** `while (skipA != skipB)` handles both cases cleanly:

        -   **Intersection:** Meet at the shared `ListNode`.

        -   **No Intersection:** Both reach `null` simultaneously on the 2nd pass (`null == null`), exiting the loop safely and returning `null`.



## 🔤 Strings & ASCII


### 709. To Lower Case


-   **Core Flaw & Doubts:**

    1.  **Concatenation Trap:** Used `res += c` in a loop, causing $O(N^2)$ time due to `String` immutability in Java creating new string objects repeatedly.

-   **Key Learnings & Mental Blueprint:**

    -   **Avoid `res += c` in Loops:** Modifying strings repeatedly creates new objects in memory. Always use a `char[]` array or `StringBuilder` for optimal $O(N)$ string manipulation.

    -   **ASCII Math:** `'A'` (65) to `'Z'` (90) converted to lower case by adding $32$.

    -   **Bitwise Trick:** `c | ' '` sets the 32-bit (value 32) to 1, converting uppercase to lowercase instantly without arithmetic operations.


### 171. Excel Sheet Column Number & Horner's Rule


- **Core Flaw & Doubts:**
    1. **Multiplication vs. Exponent Trap:** Tried using `(26 * p)` instead of $26^p$ to calculate positional values, confusing linear multiplication with exponential base powers.
    2. **`Math.pow()` Overhead:** Used `Math.pow(26, p)` moving right-to-left, which works mathematically but introduces unnecessary floating-point conversion and slower execution.


- **Key Learnings & Mental Blueprint:**
    - **Base-26 Conversion:** Excel column titles are standard Base-26 numbers (where `A=1, B=2, ..., Z=26`).
    - **Horner's Rule [Important to remember] (Left-to-Right Base Expansion):** Instead of calculating explicit powers ($26^p$), accumulate from left to right by multiplying the running result by 26 at each step:
      $$\text{result} = \text{result} \times 26 + (\text{char} - \text{'A'} + 1)$$
      Every shift to the left automatically multiplies all previous characters by another factor of 26.
      ```java
      public int titleToNumber(String columnTitle) {
          int result = 0;
          for (char ch : columnTitle.toCharArray()) {
              result = result * 26 + (ch - 'A' + 1);
          }
          return result;
      }
      ```


### 242. Valid Anagram


- **Key Takeaways & Anti-Patterns:**
    - **Avoid Sorting Overhead:** Sorting (`Arrays.sort`) costs $O(N \log N)$ time and $O(N)$ extra space.
    - **Avoid Array Copying:** Calling `s.toCharArray()` allocates extra memory. Accessing indices directly via `s.charAt(i)` avoids memory allocations ($O(1)$ memory).
    - **Always Use Early Length Guard:** If `s.length() != t.length()`, return `false` immediately.
    - **Category Name:** **Frequency Counting / Fixed-Size Direct Address Table** ($O(N)$ Time $\mid$ $O(1)$ Space).


- **Optimal Template:**
  ```java
  public boolean isAnagram(String s, String t) {
      if (s.length() != t.length()) return false;
      
      int[] ascii = new int[128];
      for (int i = 0; i < s.length(); i++) {
          ascii[s.charAt(i)]++;
          ascii[t.charAt(i)]--;
      }
      
      for (int count : ascii) {
          if (count != 0) return false;
      }
      return true;
  }




### 383. Ransom Note


-   **Mistakes Made:**

    -   **String Manipulation Anti-Pattern:** Used `replaceFirst` and `indexOf`, resulting in $O(N \times M)$ time due to linear searches and repetitive string re-allocations/character shifting.

    -   **Attempting `StringBuilder` Deletions:** Considered modifying strings dynamically, which still costs $O(M)$ time per deletion due to internal array shifts.

-   **Key Takeaways:**

    -   **Recognize Subset Frequency Matching:** If a problem asks whether one string can be formed using characters from another, it is a **Frequency Counting** problem, not a string modification problem.

    -   **Direct Address Table:** Standard ASCII has **128 characters** (lowercase English letters are 26, but `int[128]` avoids subtracting `'a'`).

    -   **Early Guard Opportunity:** If `ransomNote.length() > magazine.length()`, return `false` immediately since `magazine` doesn't have enough total characters.

-   **Optimal Template:**

    Java

    ```
    public boolean canConstruct(String ransomNote, String magazine) {
        if (ransomNote.length() > magazine.length()) return false;
    
        int[] count = new int[128]; // Or new int[26] with c - 'a'
    
        for (int i = 0; i < magazine.length(); i++) {
            count[magazine.charAt(i)]++;
        }
    
        for (int i = 0; i < ransomNote.length(); i++) {
            char c = ransomNote.charAt(i);
            if (count[c] == 0) return false;
            count[c]--;
        }
    
        return true;
    }
    ```


### 389. Find the Difference


- **Core Flaw & Doubts:**
    - **Index Out-of-Bounds Trap:** Allocated an `ascii` array of size `26` but ran `for (int i = 0; i < 128; i++)`, risking out-of-bounds exceptions when iterating.
    - **Map EntrySet Traversal Syntax:** Needed a refresher on Java `HashMap` entry iteration syntax:
      ```java
      for (Map.Entry<Character, Integer> entry : map.entrySet()) {
          char key = entry.getKey();
          int value = entry.getValue();
      }
      ```
    - **Frequency Array Overhead:** Using a 26-element array or `HashMap` works in $O(N)$ time, but introduces unnecessary space allocations when a single checksum variable or bitwise XOR operator solves it in $O(1)$ space.


- **Key Learnings & Mental Blueprint:**
    - **Single Difference Pattern (XOR or Sum):** When string $t$ contains all characters of $s$ plus **one extra character**, every matching character pair cancels out.
        - **XOR Method ($a \oplus a = 0$):** XORing all characters in $s$ and $t$ cancels out duplicates, leaving only the extra character.
        - **ASCII Sum/Subtraction:** Subtracting ASCII values of $s$ from $t$ leaves the exact ASCII integer of the extra character.
    - **Java Execution Tradeoff (`toCharArray()` vs `charAt()`):**
        - `s.charAt(i)` executes continuous safety bounds checks and method calls on every loop iteration, plus adds branching overhead if using `if (i < s.length())`.
        - `s.toCharArray()` allocates temporary heap memory ($O(N)$ space), but allows the JVM JIT compiler to run direct memory access, loop unrolling, and SIMD vectorization, resulting in **0 ms (100th percentile)** LeetCode runtimes.


- **Optimal Templates:**


**Approach 1: ASCII Checksum (`toCharArray()` - 0 ms Fast Path)**
```java
  public char findTheDifference(String s, String t) {
      int checkSum = 0;
      for (char c : s.toCharArray()) checkSum -= c;
      for (char c : t.toCharArray()) checkSum += c;
      return (char) checkSum;
  }
```


### 392. Is Subsequence


- **Core Flaw & Doubts:**
    - **Loop Limit Mistake:** Confused array bounds (`sc.length` vs `tc.length`) during initial implementation, leading to infinite loops or early terminations.
    - **`indexOf` Without Offset Trap:** Using `t.indexOf(c)` inside a loop resets the search index back to `0` every time, ignoring relative character ordering requirements.
    - **Unnecessary Allocation Penalty:** Converting strings to `char[]` upfront via `toCharArray()` incurs heap memory allocation time before doing any work.


- **Key Learnings & Mental Blueprint:**
    - **Two-Pointer Scan ($O(N)$ Time | $O(1)$ Space):** Match `s` sequentially against `t`. Advance pointer `left` only when `s.charAt(left) == t.charAt(i)`.
    - **Early Exit Circuit Breaker:** Always check `if (left == s.length()) return true;` inside the loop. Returning immediately upon matching the last character avoids wasting cycles on the rest of `t`.
    - **`indexOf(c, fromIndex)` Alternative:** Passing `currIndex + 1` into `t.indexOf(c, fromIndex)` lets Java jump directly across indices natively in C++ code without manual loops.


- **Optimal Templates:**


**Approach 1: Two Pointers with Early Exit ($O(N)$ Time | $O(1)$ Space - Recommended)**
  ```java
  public boolean isSubsequence(String s, String t) {
      if (s.length() == 0) return true;
      if (t.length() == 0) return false;


      int left = 0;
      for (int i = 0; i < t.length(); i++) {
          if (t.charAt(i) == s.charAt(left)) {
              left++;
          }
          if (left == s.length()) {
              return true; // Early exit as soon as full match is found
          }
      }
      return false;
  }


**Approach 2: Bitwise XOR ($O(1)$ Space Alternative)**


```java
public char findTheDifference(String s, String t) {
    char xor = 0;
    for (char c : s.toCharArray()) xor ^= c;
    for (char c : t.toCharArray()) xor ^= c;
    return xor;
}
```


### 415. Add Strings (Elementary Addition Pattern)


- **Core Flaw & Doubts:**
    - **String Prepend Trap (`res = val + res`):** Creates a brand-new `String` object on every iteration, causing immutable string copies and degrading time complexity from $O(N)$ to $O(N^2)$.
    - **Code Duplication (3 Separate Loops Trap):** Writing separate `while` loops for `num1`, `num2`, and remaining carry overcomplicates pointer tracking unnecessarily.


- **Key Learnings & Mental Blueprint:**
    - **Unified Loop Condition:** Combine everything into **1 single loop**: `while (i >= 0 || j >= 0 || carry > 0)`.
    - **Default Out-of-Bounds to Zero:** Use ternary operator `(i >= 0) ? num1.charAt(i--) - '0' : 0` to treat shorter or completed strings as `0` automatically without extra loops.
    - **StringBuilder Essential Methods:**
        - `sb.append(val % 10);` — Appends digits in $O(1)$ constant time.
        - `sb.reverse();` — Inverts the entire accumulated result in $O(N)$ time.
        - `sb.toString();` — Converts the mutable builder to a final immutable `String`.


- **Optimal Template ($O(N)$ Time / $O(N)$ Space):**


  ```java
  public String addStrings(String num1, String num2) {
      StringBuilder sb = new StringBuilder();
      int i = num1.length() - 1;
      int j = num2.length() - 1;
      int carry = 0;


      // 1 single loop handles num1, num2, and leftover carry!
      while (i >= 0 || j >= 0 || carry > 0) {
          // Treat completed / out-of-bounds numbers as 0
          int n1 = (i >= 0) ? num1.charAt(i--) - '0' : 0;
          int n2 = (j >= 0) ? num2.charAt(j--) - '0' : 0;
          int sum = n1 + n2 + carry;


          sb.append(sum % 10); // Append single digit
          carry = sum / 10;    // Update carry
      }


      // Reverse once at the end and convert to String
      return sb.reverse().toString();
  }


### 290. Word Pattern (Bijection Mapping)


- **Core Flaw & Doubts:**
  - **`!=` Reference Comparison Trap:** Using `map.get(c) != word[i]` compares **heap memory addresses**, not text content. Two strings containing `"dog"` can exist at different memory locations, causing false failures. Always use `!map.get(c).equals(word[i])`.
  - **`map.containsValue()` Performance Trap:** Calling `map.containsValue()` inside a loop performs a linear scan through all values on every iteration, silently degrading performance from $O(N)$ to $O(N^2)$.
  - **Single Direction Mapping Trap:** Mapping only `Character -> Word` allows two different characters (e.g., `'a'` and `'b'`) to map to the same word (`"dog"`). Bi-directional tracking is required.


- **Key Learnings & Mental Blueprint:**
  - **Array Length Guard:** Always check `if (pattern.length() != words.length) return false;` upfront to catch length mismatches before entering the loop.
  - **Dual Structure Pattern (`Map` + `Set` or 2 `Maps`):**
    - Use `HashMap<Character, String>` for forward lookup (`Char -> Word`).
    - Use `HashSet<String>` (or a second `HashMap<String, Character>`) to track already-mapped words in $O(1)$ constant time.
  - **Safe String Equality:** Use `!map.get(c).equals(word)` only after verifying `map.containsKey(c)` exists to avoid `NullPointerException`.


- **Optimal Template ($O(N)$ Time / $O(N)$ Space):**


  ```java
  public boolean wordPattern(String pattern, String s) {
      String[] words = s.split(" ");
      if (pattern.length() != words.length) return false;


      Map<Character, String> charToWord = new HashMap<>();
      Set<String> seenWords = new HashSet<>();


      for (int i = 0; i < pattern.length(); i++) {
          char c = pattern.charAt(i);
          String word = words[i];


          if (charToWord.containsKey(c)) {
              // Guaranteed non-null lookup; safe .equals() check
              if (!charToWord.get(c).equals(word)) return false; 
          } else {
              // O(1) constant time set check (avoids O(N) containsValue scan)
              if (seenWords.contains(word)) return false; 
              
              charToWord.put(c, word);
              seenWords.add(word);
          }
      }


      return true;
  }




### 557. Reverse Words in a String III (In-Place Char Array Two-Pointer)


- **Core Flaw & Doubts:**
  - **Over-Engineering Substrings:** Using `String.split()` or creating new strings inside loops creates massive heap overhead. In-place modification of `char[]` is pure primitive-speed execution.


- **Key Learnings & Mental Blueprint:**
  - **Single Array Transformation:** Convert the string to `char[] arr = s.toCharArray()` once.
  - **Helper Function Pattern:** Isolate the two-pointer swap logic into a reusable `reverse(char[] arr, int i, int j)` function.
  - **Space Boundaries:** Track word start (`i`) and scan with `j` until a space (`' '`) is hit, reverse the segment, then shift `i` to `j + 1`. Don't forget to handle the final word after the loop terminates!


- **Optimal Template ($O(N)$ Time / $O(N)$ Primitive Space):**


  ```java
  private void reverse(char[] arr, int i, int j) {
      while (i < j) {
          char temp = arr[i];
          arr[i++] = arr[j];
          arr[j--] = temp;
      }
  }


  public String reverseWords(String s) {
      char[] arr = s.toCharArray();
      int n = arr.length;
      int i = 0;


      for (int j = 0; j < n; j++) {
          if (arr[j] == ' ') {
              reverse(arr, i, j - 1);
              i = j + 1;
          }
      }
      
      // Reverse the last word (since it doesn't end with a space)
      reverse(arr, i, n - 1);


      return new String(arr);
  }




  ```


### 13. Roman to Integer



-   **Core Flaw & Doubts:**

    1.  **Special Pair Detection Trap:** Tried memorizing and hard-coding subtraction pairs (`IV`, `IX`, `XL`, `XC`, `CD`, `CM`) instead of identifying the common rule.

    2.  **Digit Finalization Confusion:** Got stuck wondering when a Roman symbol should be finalized while scanning left-to-right.

    3.  **Pair Construction Mindset:** Treated Roman numerals as pair-building logic instead of evaluating each symbol's contribution independently.

    4.  **HashMap vs Logic Confusion:** Focused on symbol-to-value conversion while missing the add-vs-subtract decision rule.




-   **Key Learnings & Mental Blueprint:**

    -   **Contribution Pattern:** Every Roman symbol contributes either a positive or negative value to the final answer.

    -   **Look-Ahead Rule:** Compare current value with the next value:

        ```text
        current < next  -> subtract current
        
        current >= next -> add current
        
        ```

    -   **Hidden Unified Rule:** All subtraction cases:

        ```text
        IV, IX, XL, XC, CD, CM
        
        ```

        reduce to:

        ```text
        Smaller Value Before Larger Value = Subtract
        
        ```

    -   **Pattern Category:** Look-Ahead Scan / Contribution Tracking.




-   **Optimal Template:**

```java
public int romanToInt(String s) {

    HashMap<Character, Integer> rom = new HashMap<>();

    rom.put('I', 1);
    rom.put('V', 5);
    rom.put('X', 10);
    rom.put('L', 50);
    rom.put('C', 100);
    rom.put('D', 500);
    rom.put('M', 1000);

    int result = 0;

    for (int i = 0; i < s.length(); i++) {

        if (i < s.length() - 1
                && rom.get(s.charAt(i))
                < rom.get(s.charAt(i + 1))) {

            result -= rom.get(s.charAt(i));

        } else {

            result += rom.get(s.charAt(i));
        }
    }

    return result;
}
```


### 14. Longest Common Prefix



-   **Core Flaw & Doubts:**

    1.  **Continuous Match vs Same-Index Match Confusion:** Initially collected matching characters at the same indices even after a mismatch, accidentally building subsequences instead of prefixes.

    2.  **Prefix Termination Blind Spot:** Forgot that a prefix ends permanently at the first mismatch; characters beyond that point are irrelevant.

    3.  **Optimality Assumption Trap:** Assumed an optimal solution must avoid checking characters entirely, overlooking that the common prefix characters themselves must be inspected.

    4.  **String Concatenation Trap:** Used `res += c` / `ans += c` inside loops, causing repeated String object creation due to String immutability.




-   **Key Learnings & Mental Blueprint:**

    -   **Prefix Definition:** Characters must match continuously from index `0`.

        ```text
        abcde
        axcye
        
        ```

        Common Prefix:

        ```text
        a
        
        ```

        NOT:

        ```text
        ace
        
        ```

    -   **Immediate Termination Rule:** As soon as the first mismatch is found:

        ```text
        prefix ends
        
        ```

        No future character can extend it.

    -   **Horizontal Scanning Pattern:** Maintain the common prefix found so far and shrink it while comparing against each string.

    -   **Vertical Scanning Pattern:** Fix a character position and verify that all strings share the same character at that position.




-   **Sorting Insight (Lexicographical Extremes):**

    -   After sorting:

        ```java
        Arrays.sort(strs);
        
        ```

        only compare:

        ```text
        first string
        
        ```

        and

        ```text
        last string
        
        ```

    -   Any common prefix shared by the lexicographically smallest and largest strings must also be shared by every string between them.

    -   Example:

        ```text
        flight
        flow
        flower
        
        ```

        Sorted:

        ```text
        flight
        flow
        flower
        
        ```

        Compare:

        ```text
        flight
        flower
        
        ```

        Common Prefix:

        ```text
        fl
        
        ```

        Therefore every string in between must also start with:

        ```text
        fl
        
        ```




-   **Pattern Recognition Trigger:**

    -   Looking for a shared beginning across multiple strings.

    -   Prefix validity depends entirely on the first mismatch.

    -   Lexicographical sorting can sometimes reduce a multi-string comparison into comparing only extreme values.




-   **Optimal Template (Sorting Approach):**

```java
public String longestCommonPrefix(String[] strs) {

    Arrays.sort(strs);

    String first = strs[0];
    String last = strs[strs.length - 1];

    int idx = 0;

    while (idx < first.length()
            && idx < last.length()
            && first.charAt(idx) == last.charAt(idx)) {

        idx++;
    }

    return first.substring(0, idx);
}

```



-   **Alternative Template (Vertical Scan):**

```java
public String longestCommonPrefix(String[] strs) {

    String res = "";

    for (int i = 0; i < strs[0].length(); i++) {

        for (int j = 1; j < strs.length; j++) {

            if (i >= strs[j].length()
                    || strs[0].charAt(i) != strs[j].charAt(i)) {

                return res;
            }
        }

        res += strs[0].charAt(i);
    }

    return res;
}
```

## 🔢 Math & Bit Manipulation


### 7. Reverse Integer


- **Core Flaw & Doubts:**
    1. **The 64-bit Environment Constraint Trap:** Relying on `long` variables to store the reversed value before casting back to `int` works logically, but violates environment constraints banning 64-bit types.
    2. **Asymmetric Integer Range Trap (`Math.abs` Failure):** `Integer.MIN_VALUE` ($-2,147,483,648$) has a larger absolute magnitude than `Integer.MAX_VALUE` ($2,147,483,647$). Performing `Math.abs(Integer.MIN_VALUE)` on a 32-bit `int` silently overflows back to a negative number.
    3. **Post-Check vs. Pre-Check Overflow:** Checking bounds *after* multiplication requires a larger data type (`long`). Checking bounds *before* multiplication prevents overflow in 32-bit space altogether.


- **Key Learnings & Mental Blueprint:**
    - **Native Truncated Modulo:** Java handles negative modulo natively (e.g., `-123 % 10 = -3`). No need to convert negative numbers to positive via `Math.abs()`.
    - **32-Bit Boundary Pre-Check Strategy:** Before multiplying by 10, check if `rev` already exceeds $\frac{\text{LIMIT}}{10}$:
      ```java
      public int reverse(int x) {
          int rev = 0;
          while (x != 0) {
              int digit = x % 10;
  
  
              // Pre-check: prevents overflow BEFORE multiplication happens
              if (rev > Integer.MAX_VALUE / 10 || rev < Integer.MIN_VALUE / 10) {
                  return 0;
              }
  
  
              rev = rev * 10 + digit;
              x /= 10;
          }
          return rev;
      }
      ```
    - **Alternative: Java Built-in Exact Math (`ArithmeticException`):**
      Java provides built-in methods that automatically throw an exception on overflow, eliminating manual `/ 10` boundary calculations:
      ```java
      try {
          rev = Math.addExact(Math.multiplyExact(rev, 10), digit);
      } catch (ArithmeticException e) {
          return 0; // Overflow caught safely!
      }
      ```




### 190. Reverse Bits


- **Core Flaw & Doubts:**
    1. **Premature Loop Termination:** Using a condition like `while (n > 0)` stops processing early when `n` runs out of set bits, ignoring leading zeros that must become trailing zeros in the reversed result.
    2. **Arithmetic Modulo Trap with Negative Numbers:** Using `n % 2` and `n / 2` fails for negative integers because Java's `%` operator preserves signs (e.g., `-5 % 2 = -1`).
    3. **Logical vs. Arithmetic Right Shift:** Using standard signed right shift (`>>`) fills new bits on the left with `1`s for negative numbers. Unsigned right shift (`>>>`) must be used to always pad with `0`s.


- **Key Learnings & Mental Blueprint:**
    - **Fixed 32-Bit Frame:** Always run bitwise loops for fixed-width integers a strict number of times (e.g., `i = 0` to `31`).
    - **The Bitwise Accumulation Pattern:**
        1. Extract rightmost bit: `n & 1`
        2. Make room in result: `res << 1`
        3. Append bit: `res | (n & 1)`
        4. Discard processed bit safely: `n >>>= 1`
      ```java
      public int reverseBits(int n) {
          int res = 0;
          for (int i = 0; i < 32; i++) {
              res = (res << 1) | (n & 1);
              n >>>= 1; // Logical right shift (zero-fill)
          }
          return res;
      }
      ```
    - **Follow-up Optimization (Byte Lookup Table):** Split 32-bit integer into 4 bytes (8 bits each), precalculate a 256-element cache array `cache[256]`, and combine the 4 reversed bytes in $O(1)$ time.


### 263. Ugly Number


-   **Mistakes Made:**

    -   **Searching for Primes ($O(N)$):** Attempted to test every number up to $n$ for primality instead of reducing $n$ directly.

    -   **Misinterpreting Operators:** Used division (`/`) instead of modulo (`%`) to test clean divisibility.

    -   **Ignoring Non-Positive Inputs:** Missed the _"positive integer"_ constraint, leading to an infinite loop with `n = 0` (`0 % factor == 0` is always true).

-   **Key Takeaways:**

    -   **Prime Factor Reduction:** Don't find primes; strip allowed factors ($2, 3, 5$) completely via repeated division ($O(\log N)$).

    -   **Base Guard (`n <= 0`):** Non-positive numbers cannot be ugly; explicitly return `false` early to prevent zero-divisibility infinite loops.

    -   **Target Residue:** If $n$ contains _only_ factors $2, 3,$ and $5$, stripping them leaves `n == 1`.

-   **Optimal Template:**

    Java

    ```
    public boolean isUgly(int n) {
        if (n <= 0) return false;
    
        for (int factor : new int[]{2, 3, 5}) {
            while (n % factor == 0) n /= factor;
        }
        return n == 1;
    }
    ```


### 401. Binary Watch (Fixed Search Space & Bit Counting)


- **Core Flaw & Doubts:**
    - **Loop Incrementor Typo Trap:** Writing `for (int j = 0; j < 60; i++)` instead of `j++` causes `j` to stay `0` forever, leading to an **infinite loop and TLE**.
    - **Backtracking Over-Engineering:** Trying to generate bit combinations from the bottom up causes unnecessary complexity. Always check search space size first!
    - **Manual Minute Padding Bug:** Hand-rolled ternary padding like `(j / 10 > 0) ? "" + j : "0" + j` works, but `String.format("%d:%02d", i, j)` is cleaner, less prone to off-by-one errors, and directly handles zero-padding (`%02d`).


- **Key Learnings & Mental Blueprint:**
    - **Fixed Search Space ($O(1)$ Brute Force):** A clock has only $12 \times 60 = 720$ total valid times. Iterating over all hours ($0..11$) and minutes ($0..59$) takes constant time ($O(1)$).
    - **`Integer.bitCount(n)` Method:**
        - Returns the count of set 1-bits in the 2's complement binary representation of an integer in $O(1)$ time.
        - **Interview Pitfall / Follow-Up:** If the interviewer asks, *"How does `bitCount` work internally without using Java built-ins?"*
            1. **Brian Kernighan's Algorithm:** `while (n != 0) { n &= (n - 1); count++; }` — clears the lowest set bit in $O(\text{set bits})$ time.
            2. **Bitwise Shift:** `(n & 1)` check followed by `n >>>= 1` in $O(32)$ steps.


- **Optimal Template ($O(1)$ Time / $O(1)$ Space):**


  ```java
  public List<String> readBinaryWatch(int turnedOn) {
      List<String> res = new ArrayList<>();


      // 12 hours x 60 minutes = 720 total iterations
      for (int i = 0; i < 12; i++) {
          for (int j = 0; j < 60; j++) { // Ensure j++ here (avoid TLE typo)
              if (Integer.bitCount(i) + Integer.bitCount(j) == turnedOn) {
                  res.add(String.format("%d:%02d", i, j));
              }
          }
      }


      return res;
  }
  ```


## 🗂️ Hash Table & Sets


### 349. Intersection of Two Arrays


-   **Mistakes & Anti-Patterns:**

    -   **`ArrayList.contains()` / `indexOf()` Trap:** Searching an `ArrayList` sequentially inside a loop creates $O(N \times K)$ complexity.

    -   **Stream Overhead:** `.stream().mapToInt().toArray()` adds heavy autoboxing and runtime slowdowns over simple loops.

    -   **HashSet Memory Overhead:** While $O(N + M)$ theoretically, `HashSet` hashing and boxing (`int` -> `Integer`) makes it slightly slower (2-3 ms) than primitive array lookups.

-   **Key Takeaways:**

    -   **HashSet Deduplication:** Standard $O(N + M)$ solution uses two `HashSet`s to filter duplicates and match intersections in $O(1)$ average time.

    -   **Direct Address Table (`boolean[1001]`):** When input values are bounded ($0 \le x \le 1000$), use primitive boolean arrays for $O(N + M)$ time and 0 ms runtime by eliminating object creation.

    -   **Manual Array Copying:** Always transfer values from a Set/Collection to an `int[]` using an explicit `for` loop instead of Streams.

-   **Optimal Templates:**

    **Approach 1: Two HashSets (General Case - $O(N + M)$ Time | $O(N + M)$ Space)**

    Java

    ```
    public int[] intersection(int[] nums1, int[] nums2) {
        Set<Integer> set = new HashSet<>();
        for (int num : nums1) set.add(num);
    
        Set<Integer> intersection = new HashSet<>();
        for (int num : nums2) {
            if (set.contains(num)) intersection.add(num);
        }
    
        int[] result = new int[intersection.size()];
        int i = 0;
        for (int num : intersection) result[i++] = num;
    
        return result;
    }
    
    ```

    **Approach 2: Direct Address Table (Bounded Inputs - 0 ms Fast Path)**

    Java

    ```
    public int[] intersection(int[] nums1, int[] nums2) {
        boolean[] seen = new boolean[1001];
        for (int num : nums1) seen[num] = true;
    
        boolean[] intersect = new boolean[1001];
        int count = 0;
        for (int num : nums2) {
            if (seen[num] && !intersect[num]) {
                intersect[num] = true;
                count++;
            }
        }
    
        int[] result = new int[count];
        int idx = 0;
        for (int i = 0; i < 1001; i++) {
            if (intersect[i]) result[idx++] = i;
        }
        return result;
    }
    ```


### 350. Intersection of Two Arrays II


-   **Mistakes & Confusion:**

    -   **Two-Map Parallel Loop Trap:** Overcomplicating by building frequency maps for _both_ arrays and trying to iterate them simultaneously.

    -   **Set vs. Map Confusion:** Set tracking only records _existence_, failing when duplicate frequencies matter.

    -   **Unnecessary Frequency Minimum Calculations:** Trying to calculate $\min(freq_1, freq_2)$ up front instead of dynamically consuming items on the fly.

-   **Key Takeaways & Mental Blueprint:**

    -   **The Inventory Model (Single Map):** Treat `nums1` as an **inventory count** map (`Map<Integer, Integer>`). Iterate `nums2` like a customer: if an item exists in inventory (`count > 0`), add it to the result and **decrement** its inventory count (`count - 1`).

    -   **Bounded Constraints Fast Path (`int[1001]`):** When constraints state $0 \le x \le 1000$, replace `HashMap` with a primitive array (`int[] freq = new int[1001]`) to avoid boxing overhead and achieve a **0 ms** runtime.

    -   **Follow-Up Questions Strategy:**

        1.  _If sorted:_ Use **Two Pointers** ($O(N + M)$ time, $O(1)$ space).

        2.  _If $N \ll M$:_ Hash the smaller array to save space ($O(\min(N, M))$ memory).

        3.  _If $nums2$ is on disk:_ Load `nums1` into memory map, then stream $nums2$ block-by-block.

-   **Optimal Templates:**

    **Approach 1: HashMap Inventory ($O(N + M)$ Time | $O(N)$ Space)**

    Java

    ```
    public int[] intersect(int[] nums1, int[] nums2) {
        Map<Integer, Integer> map = new HashMap<>();
        for (int num : nums1) map.put(num, map.getOrDefault(num, 0) + 1);
    
        List<Integer> result = new ArrayList<>();
        for (int num : nums2) {
            int count = map.getOrDefault(num, 0);
            if (count > 0) {
                result.add(num);
                map.put(num, count - 1); // Consume from inventory
            }
        }
    
        int[] res = new int[result.size()];
        int idx = 0;
        for (int num : result) res[idx++] = num;
        return res;
    }
    
    ```

    **Approach 2: Direct Address Table (Bounded Inputs - 0 ms Fast Path)**

    Java

    ```
    public int[] intersect(int[] nums1, int[] nums2) {
        int[] freq = new int[1001];
        for (int num : nums1) freq[num]++;
    
        int[] temp = new int[Math.min(nums1.length, nums2.length)];
        int count = 0;
    
        for (int num : nums2) {
            if (freq[num] > 0) {
                temp[count++] = num;
                freq[num]--; // Consume from inventory
            }
        }
    
        return Arrays.copyOf(temp, count);
    }
    ```


## 🔍 Binary Search & Search Space


### 367. Valid Perfect Square


- **Core Flaw & Intuition Bridge:**
    - **Recognizing Binary Search on Solution Space:** Initially thought of sequential searching ($O(N)$ brute force). Realized that searching for an answer in a monotonically sorted range ($1$ to $num$) is a classic **Binary Search on Answer** pattern ($O(\log N)$).
    - **Print Statement Trap:** Left debug `System.out.println()` inside the loop, which crushed performance. Removing it instantly dropped runtime to 0 ms.


- **Key Learnings & Mental Blueprint:**
    - **Pattern Trigger:** When looking for an integer $x$ such that $f(x) == \text{target}$ over a sorted numerical range, use Binary Search instead of linear loops.
    - **Overflow Safety:** Cast `mid * mid` to `long` (or use `mid <= num / mid`) to prevent 32-bit integer overflow during multiplication.


- **Optimal Template:**
  ```java
  public boolean isPerfectSquare(int num) {
      int beg = 1, end = num;
      while (beg <= end) {
          int mid = beg + (end - beg) / 2;
          long square = (long) mid * mid;
          
          if (square == num) return true;
          else if (square > num) end = mid - 1;
          else beg = mid + 1;
      }
      return false;
  }
## 📊 Arrays & Tracking


### 414. Third Maximum Number


- **Core Flaw & Doubts:**
    - **`Integer.MIN_VALUE` Boundary Trap:** Initializing tracking variables to `Integer.MIN_VALUE` fails when `-2147483648` is a real input in `nums`, making it impossible to distinguish an uninitialized slot from a valid value.
    - **Object Boxing Overhead:** Using `Long` wrapper objects or `TreeSet` introduces heap allocation and auto-boxing penalties, slowing down runtime metrics.


- **Key Learnings & Mental Blueprint:**
    - **Primitive Sentinels (`Long.MIN_VALUE`):** When dealing with 32-bit signed integers (`int`), use primitive 64-bit `long` initialized to `Long.MIN_VALUE`. Since $-2^{63} < -2^{31}$, every possible `int` value can be safely assigned without `null` checks or boundary conflicts.
    - **Early Duplicate Guard:** Check `if (nums[i] == max1 || nums[i] == max2 || nums[i] == max3) continue;` upfront to avoid corrupting max order during cascading assignments.


- **Optimal Template (0 ms / 100th Percentile Fast Path):**
  ```java
  public int thirdMax(int[] nums) {
      long max1 = Long.MIN_VALUE;
      long max2 = Long.MIN_VALUE;
      long max3 = Long.MIN_VALUE;


      for (int i = 0; i < nums.length; i++) {
          // Skip duplicate values already stored
          if (nums[i] == max1 || nums[i] == max2 || nums[i] == max3) {
              continue;
          }


          // Cascading update
          if (nums[i] > max1) {
              max3 = max2;
              max2 = max1;
              max1 = nums[i];
          } else if (nums[i] > max2) {
              max3 = max2;
              max2 = nums[i];
          } else if (nums[i] > max3) {
              max3 = nums[i];
          }
      }


      // Return third max if updated; otherwise return first max
      return max3 != Long.MIN_VALUE ? (int) max3 : (int) max1;
  }




### 496. Next Greater Element I (HashMap Scan Approach)


- **Core Flaw & Doubts:**
    - **Repeated Subset Scans ($O(N_1 \times N_2)$):** Searching `nums2` from index 0 for every element in `nums1` performs redundant pointer resets and duplicate comparisons.


- **Key Learnings & Mental Blueprint:**
    - **Decouple Array Lookups:** `nums1` is a subset of `nums2`. Instead of checking `nums2` while iterating through `nums1`, pre-process `nums2` into a `HashMap<Integer, Integer>` first.
    - **Two-Pass Strategy:**
        1. Loop through `nums2`. For each index `i`, scan forward to find the first larger number and store `map.put(nums2[i], nextGreater)`.
        2. Loop through `nums1` and retrieve pre-calculated results from the map in $O(1)$ time.
    - **Complexity:** $O(N_2^2)$ Time in worst case | $O(N_2)$ Space.


- **HashMap Scan Template:**


  ```java
  public int[] nextGreaterElement(int[] nums1, int[] nums2) {
      Map<Integer, Integer> map = new HashMap<>();


      // Step 1: Pre-process nums2 into the HashMap
      for (int i = 0; i < nums2.length; i++) {
          map.put(nums2[i], -1); // Default value if no greater element exists
          for (int j = i + 1; j < nums2.length; j++) {
              if (nums2[j] > nums2[i]) {
                  map.put(nums2[i], nums2[j]);
                  break; // Found the first greater element
              }
          }
      }


      // Step 2: Build result for nums1 using O(1) map lookups
      int[] res = new int[nums1.length];
      for (int i = 0; i < nums1.length; i++) {
          res[i] = map.get(nums1[i]);
      }


      return res;
  }




### 506. Relative Ranks (Arrays.binarySearch vs HashMap)


- **Core Flaw & Doubts:**
  - **HashMap Object Autoboxing:** Storing primitive integers into `HashMap<Integer, Integer>` introduces heap allocation overhead (`int` -> `Integer`).
  - **Rank Inversion Trap:** `Arrays.sort()` sorts in **ascending order**. The highest score gets placed at index `n - 1`, not `0`.


- **Key Learnings & Mental Blueprint:**
  - **Array Cloning:** Use `score.clone()` to create a clean primitive copy in $O(N)$ time instead of manual `for` loops.
  - **Binary Search for Rank Lookup:** Since `sorted` has distinct values, `Arrays.binarySearch(sorted, target)` returns the exact 0-based index in $O(\log N)$ time without needing a `HashMap`.
  - **Ascending to Rank Formula:** `rank = n - binarySearch(sorted, score[i])`.


- **Optimal Template ($O(N \log N)$ Time / $O(N)$ Primitive Space):**


  ```java
  public String[] findRelativeRanks(int[] score) {
      int n = score.length;
      int[] sorted = score.clone(); // O(N) primitive clone
      Arrays.sort(sorted);          // O(N log N) ascending sort


      String[] result = new String[n];


      for (int i = 0; i < n; i++) {
          // Find 0-based position in sorted array (O(log N))
          int idx = Arrays.binarySearch(sorted, score[i]);
          
          // Convert ascending index to 1-based rank
          int rank = n - idx;


          if (rank == 1) result[i] = "Gold Medal";
          else if (rank == 2) result[i] = "Silver Medal";
          else if (rank == 3) result[i] = "Bronze Medal";
          else result[i] = String.valueOf(rank);
      }


      return result;
  }








## 📌 Dynamic Programming (DP)


### 198. House Robber


-   **Core Flaw & Doubts:**
    
    1.  **Choice Logic:** Thought choices were strictly alternating (odd/even indices) or greedy max values, forgetting that skipping multiple adjacent houses in a row can yield a higher sum.
        
    2.  **Base Case Confusion:** Forgot that at `dp[0]` there is only **1 house** available (no comparison needed). Got confused thinking `Math.max` was needed for `dp[0]` instead of `dp[1]`.
        
    3.  **Index Drift:** Forgot that current house `nums[i]` must be added to the maximum money from **two houses ago** (`dp[i-2]`), not just the previous house (`dp[i-1]`).
        
-   **Key Learnings & Mental Blueprint:**
    
    1.  **Choice at Step `i`:** Standing at house `i`, compare:
        
        $$\text{dp}[i] = \max(\text{nums}[i] + \text{dp}[i-2],\, \text{dp}[i-1])$$
        
        -   **Rob `i`:** Gain `nums[i]` + best total up to 2 houses ago (`dp[i-2]`).
            
        -   **Skip `i`:** Keep best total up to previous house (`dp[i-1]`).
            
    2.  **Base Cases Definition:**
        
        -   `dp[0] = nums[0]` $\rightarrow$ Only 1 house available, rob it directly.
            
        -   `dp[1] = Math.max(nums[0], nums[1])` $\rightarrow$ 2 houses available, pick the bigger one.
            


## 🌲 Trees & Recursion


### 100. Same Tree


-   **Core Flaw & Doubts:**
    
    1.  **Recursive Premature Return:** Tried returning `true` inside `if (checkLeft) return true;` without checking the `right` subtree first.
        
    2.  **Null Pointer Fear:** Was confused about how checking `p.val != q.val` without prior separate `if (p != null)` blocks wouldn't throw a `NullPointerException`.
        
    3.  **Trial & Error Return Statement:** Used nested `if-else` blocks and guessed the trailing `return false;` at the end instead of combining subtree recursive results logically.
        
-   **Key Learnings & Short-Circuit Concept:**
    
    -   **Condition:** `if (p == null || q == null || p.val != q.val) return false;`
        
    -   **Java Short-Circuit Rule:** Evaluates **Left $\rightarrow$ Right**. If `p` is `null`, Java stops instantly and returns `false`. `p.val` only runs if both `p` and `q` are already guaranteed **NOT null**.
        
    -   **Subtree Combining:** Both branches must match, so pass subtrees directly into the boolean operator: `return isSameTree(p.left, q.left) && isSameTree(p.right, q.right);`
        


### 101. Symmetric Tree _(Solved First Try! 🎉)_


-   **Core Flaw & Doubts:**
    
    -   None! Applied the _Same Tree_ framework independently on the first attempt.
        
-   **Key Learnings & Mental Blueprint:**
    
    -   **Helper Pattern:** Convert single-root tree problems into a two-node comparison by defining `helper(nodeA, nodeB)`.
        
    -   **Mirror Logic:** Cross-compare subtrees:
        
        -   Outer nodes: `(left.left, right.right)`
            
        -   Inner nodes: `(left.right, right.left)`
            
    -   **The 3-Step QC Checklist:**
        
        1.  Both null $\rightarrow$ `return true`
            
        2.  One null OR values mismatch $\rightarrow$ `return false`
            
        3.  Current nodes valid $\rightarrow$ combine recursive checks with `&&`
            


### 104. Maximum Depth of Binary Tree _(Solved First Try! 🎉)_


-   **Core Flaw & Doubts:**
    
    1.  **Top-Down Over-engineering:** Initially used an accumulator parameter (`val + 1`) in a helper function before realizing single-tree property problems don't need helper parameters.
        
    2.  **Early `+1` Drift:** Added `+1` during child calls (`left + 1`) instead of adding `1` to the combined result at the parent level.
        
-   **Key Learnings & Mental Blueprint:**
    
    -   **No Helper Required:** When evaluating a property of a single tree, recurse directly on `root.left` and `root.right`.
        
    -   **Bottom-Up Heights:** Delegate child subtree heights first, then add `1` for the current node:
        
        $$\text{depth}(root) = \max(\text{depth}(root.left),\, \text{depth}(root.right)) + 1$$
        
### 111. Minimum Depth of Binary Tree


* **Core Flaw & Doubts:**
  1. **The Blind `Math.min` Trap:** Assuming `Math.min(minDepth(left), minDepth(right)) + 1` works unconditionally like Max Depth. On a skewed tree (e.g., `1 -> 2 -> null`), a missing branch returns `0`, causing `Math.min(0, depth(2))` to select `0` and incorrectly classify a non-leaf node as depth 1.
  2. **Over-engineering with Helpers (`Integer.MAX_VALUE`):** Tried introducing a helper function returning `Integer.MAX_VALUE` for `null` nodes to prevent `Math.min` from choosing 0. This is unnecessary overhead when direct flow control works cleanly.
* **Key Learnings & Mental Blueprint:**
  * **Definition of a Leaf Node:** A leaf **must** have both `left == null` and `right == null`. You cannot terminate a path early at a non-existent child.
  * **Missing Subtree Guard:** If one child is missing (`left == 0` or `right == 0`), force the depth calculation down the non-null path instead of running `Math.min`:
    ```java
    public int minDepth(TreeNode root) {
        if (root == null) return 0;


        int left = minDepth(root.left);
        int right = minDepth(root.right);


        // Skewed cases: If one child is missing, ignore its 0 value!
        if (left == 0) return right + 1;
        if (right == 0) return left + 1;


        // Both children exist: safe to take minimum
        return Math.min(left, right) + 1;
    }
    ```        


### 108. Convert Sorted Array to Binary Search Tree


-   **Core Flaw & Doubts:**
    
    1.  **Iterative Standard BST Insertion Trap:** Tried creating a root from `nums.length / 2` and iteratively inserting remaining elements using standard `insert(val, root)`. This creates tall, unbalanced trees depending on insertion order.
        
    2.  **Initial Index Boundary Confusion:** Called `insert(nums, 0, nums.length)`, passing `nums.length` instead of `nums.length - 1`, causing potential `ArrayIndexOutOfBoundsException`.
        
    3.  **Midpoint Formula Confusion:**
        
        -   Accidentally wrote `left + ((left + right) / 2)` which added `left` twice and overshot bounds.
            
        -   Fixed formula required: `left + (right - left) / 2` (or `(left + right) / 2`).
            
-   **Key Learnings & Mental Blueprint:**
    
    -   **Height-Balance Rule:** Every single subtree must choose its **exact middle element** as root. Standard iterative BST insertion fails this.
        
    -   **Divide & Conquer Formula:**
        
        $$\text{mid} = \text{left} + \frac{\text{right} - \text{left}}{2}$$
        
    -   **Recursive Construction:** Build top-down by setting left and right subtrees in constructor/assignments:
        
        Java
        
        ```
        return new TreeNode(
            nums[mid],
            insert(nums, left, mid - 1),
            insert(nums, mid + 1, right)
        );
        
        ```
        


## 🎯 Two Pointers & Fast/Slow Pointers


### 977. Squares of a Sorted Array


-   **Core Flaw & Doubts:**
    
    1.  **Brute Force Overhead:** Initially squared elements in-place and used `Arrays.sort()`, leading to $O(N \log N)$ time instead of optimal $O(N)$.
        
    2.  **Filling Order Misstep:** Tried filling `res` from index `0` going forward. Because negative numbers turn positive when squared, the absolute **largest** squared values live at the extreme outer edges (`x = 0` or `y = nums.length - 1`). Filling forward placed large numbers at the start of `res` and ruined the sorted order.
        
-   **Key Learnings & Mental Blueprint:**
    
    -   **Extreme Outer Edges Strategy:** In a sorted array, the largest squared values are always at the boundaries (index `0` or `nums.length - 1`).
        
    -   **Backwards Placement (`i = nums.length - 1` down to `0`):** Because your two pointers pick the largest elements first, you MUST fill `res` backwards from right to left:
        
        Java
        
        ```
        int x = 0, y = nums.length - 1, i = nums.length - 1;
        int[] res = new int[nums.length];
        
        while (x <= y) {
            if (nums[x] * nums[x] > nums[y] * nums[y]) {
                res[i--] = nums[x] * nums[x++];
            } else {
                res[i--] = nums[y] * nums[y--];
            }
        }
        
        ```
        


### 202. Happy Number


-   **Core Flaw & Doubts:**
    
    1.  **Infinite Loop Trap:** Getting stuck in an endless loop for unhappy numbers because the condition `while(n != 1)` never triggers when values cycle repeatedly.
        
    2.  **Cycle Detection Confusion:** Assuming complex mathematical set rules were required instead of modeling repeated number states cleanly.
        
-   **Key Learnings & Mental Blueprint:**
    
    -   **Implicit Linked List Conversion:** Treat the sequence of numbers generated by sum-of-squared-digits as a linked list:
        
        -   Current number $n \rightarrow$ Node value
            
        -   Next function `sumOfSquares(n)` $\rightarrow$ `.next` pointer
            
    -   **Floyd’s Fast & Slow Pointers ($O(1)$ Space):** Advance `slow` by 1 step (`sumOfSquares(slow)`) and `fast` by 2 steps (`sumOfSquares(sumOfSquares(fast))`).
        
        -   **Happy Number:** `fast` (or `slow`) reaches `1`.
            
        -   **Unhappy Number:** `slow` and `fast` meet at the same non-1 number inside the cycle.
            
        
        Java
        
        ```
        public boolean isHappy(int n) {
            int slow = n;
            int fast = n;
        
            do {
                slow = sumOfSquares(slow);
                fast = sumOfSquares(sumOfSquares(fast));
            } while (slow != fast);
        
            return slow == 1;
        }
        
        private int sumOfSquares(int n) {
            int sum = 0;
            while (n > 0) {
                int digit = n % 10;
                sum += digit * digit;
                n /= 10;
            }
            return sum;
        }
        
        ```
        


## 🔗 Linked List


### 160. Intersection of Two Linked Lists


-   **Core Flaw & Doubts:**
    
    1.  **Brute Force Overhead:** Nested loop takes $O(A \times B)$ time.
        
    2.  **Wrong Head Switch:** Accidentally reset `skipA` back to `headA` instead of `headB`, preventing path equalization.
        
    3.  **Loop Termination Confusion:** Used `while (skipA != null)`, which either caused infinite loops (after switching) or terminated early before switching.
        
    4.  **No-Intersection Doubt:** Was confused about why `return skipA` works when there's no intersection.
        
-   **Key Learnings & Mental Blueprint:**
    
    -   **Distance Equalization ($A + B = B + A$):** Traversing `List A -> List B` and `List B -> List A` forces both pointers to travel identical distances, guaranteeing they align at the intersection on the second pass.
        
    -   **Universal Exit Condition:** `while (skipA != skipB)` handles both cases cleanly:
        
        -   **Intersection:** Meet at the shared `ListNode`.
            
        -   **No Intersection:** Both reach `null` simultaneously on the 2nd pass (`null == null`), exiting the loop safely and returning `null`.
            


## 🔤 Strings & ASCII


### 709. To Lower Case


-   **Core Flaw & Doubts:**
    
    1.  **Concatenation Trap:** Used `res += c` in a loop, causing $O(N^2)$ time due to `String` immutability in Java creating new string objects repeatedly.
        
-   **Key Learnings & Mental Blueprint:**
    
    -   **Avoid `res += c` in Loops:** Modifying strings repeatedly creates new objects in memory. Always use a `char[]` array or `StringBuilder` for optimal $O(N)$ string manipulation.
        
    -   **ASCII Math:** `'A'` (65) to `'Z'` (90) converted to lower case by adding $32$.
        
    -   **Bitwise Trick:** `c | ' '` sets the 32-bit (value 32) to 1, converting uppercase to lowercase instantly without arithmetic operations.


### 171. Excel Sheet Column Number & Horner's Rule


- **Core Flaw & Doubts:**
  1. **Multiplication vs. Exponent Trap:** Tried using `(26 * p)` instead of $26^p$ to calculate positional values, confusing linear multiplication with exponential base powers.
  2. **`Math.pow()` Overhead:** Used `Math.pow(26, p)` moving right-to-left, which works mathematically but introduces unnecessary floating-point conversion and slower execution.


- **Key Learnings & Mental Blueprint:**
  - **Base-26 Conversion:** Excel column titles are standard Base-26 numbers (where `A=1, B=2, ..., Z=26`).
  - **Horner's Rule [Important to remember] (Left-to-Right Base Expansion):** Instead of calculating explicit powers ($26^p$), accumulate from left to right by multiplying the running result by 26 at each step:
    $$\text{result} = \text{result} \times 26 + (\text{char} - \text{'A'} + 1)$$
    Every shift to the left automatically multiplies all previous characters by another factor of 26.
    ```java
    public int titleToNumber(String columnTitle) {
        int result = 0;
        for (char ch : columnTitle.toCharArray()) {
            result = result * 26 + (ch - 'A' + 1);
        }
        return result;
    }
    ```


### 242. Valid Anagram


- **Key Takeaways & Anti-Patterns:**
  - **Avoid Sorting Overhead:** Sorting (`Arrays.sort`) costs $O(N \log N)$ time and $O(N)$ extra space.
  - **Avoid Array Copying:** Calling `s.toCharArray()` allocates extra memory. Accessing indices directly via `s.charAt(i)` avoids memory allocations ($O(1)$ memory).
  - **Always Use Early Length Guard:** If `s.length() != t.length()`, return `false` immediately.
  - **Category Name:** **Frequency Counting / Fixed-Size Direct Address Table** ($O(N)$ Time $\mid$ $O(1)$ Space).


- **Optimal Template:**
  ```java
  public boolean isAnagram(String s, String t) {
      if (s.length() != t.length()) return false;
      
      int[] ascii = new int[128];
      for (int i = 0; i < s.length(); i++) {
          ascii[s.charAt(i)]++;
          ascii[t.charAt(i)]--;
      }
      
      for (int count : ascii) {
          if (count != 0) return false;
      }
      return true;
  }




### 383. Ransom Note


-   **Mistakes Made:**
    
    -   **String Manipulation Anti-Pattern:** Used `replaceFirst` and `indexOf`, resulting in $O(N \times M)$ time due to linear searches and repetitive string re-allocations/character shifting.
        
    -   **Attempting `StringBuilder` Deletions:** Considered modifying strings dynamically, which still costs $O(M)$ time per deletion due to internal array shifts.
        
-   **Key Takeaways:**
    
    -   **Recognize Subset Frequency Matching:** If a problem asks whether one string can be formed using characters from another, it is a **Frequency Counting** problem, not a string modification problem.
        
    -   **Direct Address Table:** Standard ASCII has **128 characters** (lowercase English letters are 26, but `int[128]` avoids subtracting `'a'`).
        
    -   **Early Guard Opportunity:** If `ransomNote.length() > magazine.length()`, return `false` immediately since `magazine` doesn't have enough total characters.
        
-   **Optimal Template:**
    
    Java
    
    ```
    public boolean canConstruct(String ransomNote, String magazine) {
        if (ransomNote.length() > magazine.length()) return false;
    
        int[] count = new int[128]; // Or new int[26] with c - 'a'
    
        for (int i = 0; i < magazine.length(); i++) {
            count[magazine.charAt(i)]++;
        }
    
        for (int i = 0; i < ransomNote.length(); i++) {
            char c = ransomNote.charAt(i);
            if (count[c] == 0) return false;
            count[c]--;
        }
    
        return true;
    }
    ```


### 389. Find the Difference


- **Core Flaw & Doubts:**
  - **Index Out-of-Bounds Trap:** Allocated an `ascii` array of size `26` but ran `for (int i = 0; i < 128; i++)`, risking out-of-bounds exceptions when iterating.
  - **Map EntrySet Traversal Syntax:** Needed a refresher on Java `HashMap` entry iteration syntax:
    ```java
    for (Map.Entry<Character, Integer> entry : map.entrySet()) {
        char key = entry.getKey();
        int value = entry.getValue();
    }
    ```
  - **Frequency Array Overhead:** Using a 26-element array or `HashMap` works in $O(N)$ time, but introduces unnecessary space allocations when a single checksum variable or bitwise XOR operator solves it in $O(1)$ space.


- **Key Learnings & Mental Blueprint:**
  - **Single Difference Pattern (XOR or Sum):** When string $t$ contains all characters of $s$ plus **one extra character**, every matching character pair cancels out.
    - **XOR Method ($a \oplus a = 0$):** XORing all characters in $s$ and $t$ cancels out duplicates, leaving only the extra character.
    - **ASCII Sum/Subtraction:** Subtracting ASCII values of $s$ from $t$ leaves the exact ASCII integer of the extra character.
  - **Java Execution Tradeoff (`toCharArray()` vs `charAt()`):**
    - `s.charAt(i)` executes continuous safety bounds checks and method calls on every loop iteration, plus adds branching overhead if using `if (i < s.length())`.
    - `s.toCharArray()` allocates temporary heap memory ($O(N)$ space), but allows the JVM JIT compiler to run direct memory access, loop unrolling, and SIMD vectorization, resulting in **0 ms (100th percentile)** LeetCode runtimes.


- **Optimal Templates:**


  **Approach 1: ASCII Checksum (`toCharArray()` - 0 ms Fast Path)**
```java
  public char findTheDifference(String s, String t) {
      int checkSum = 0;
      for (char c : s.toCharArray()) checkSum -= c;
      for (char c : t.toCharArray()) checkSum += c;
      return (char) checkSum;
  }
```


### 392. Is Subsequence


- **Core Flaw & Doubts:**
    - **Loop Limit Mistake:** Confused array bounds (`sc.length` vs `tc.length`) during initial implementation, leading to infinite loops or early terminations.
    - **`indexOf` Without Offset Trap:** Using `t.indexOf(c)` inside a loop resets the search index back to `0` every time, ignoring relative character ordering requirements.
    - **Unnecessary Allocation Penalty:** Converting strings to `char[]` upfront via `toCharArray()` incurs heap memory allocation time before doing any work.


- **Key Learnings & Mental Blueprint:**
    - **Two-Pointer Scan ($O(N)$ Time | $O(1)$ Space):** Match `s` sequentially against `t`. Advance pointer `left` only when `s.charAt(left) == t.charAt(i)`.
    - **Early Exit Circuit Breaker:** Always check `if (left == s.length()) return true;` inside the loop. Returning immediately upon matching the last character avoids wasting cycles on the rest of `t`.
    - **`indexOf(c, fromIndex)` Alternative:** Passing `currIndex + 1` into `t.indexOf(c, fromIndex)` lets Java jump directly across indices natively in C++ code without manual loops.


- **Optimal Templates:**


**Approach 1: Two Pointers with Early Exit ($O(N)$ Time | $O(1)$ Space - Recommended)**
  ```java
  public boolean isSubsequence(String s, String t) {
      if (s.length() == 0) return true;
      if (t.length() == 0) return false;


      int left = 0;
      for (int i = 0; i < t.length(); i++) {
          if (t.charAt(i) == s.charAt(left)) {
              left++;
          }
          if (left == s.length()) {
              return true; // Early exit as soon as full match is found
          }
      }
      return false;
  }


**Approach 2: Bitwise XOR ($O(1)$ Space Alternative)**


```java
public char findTheDifference(String s, String t) {
    char xor = 0;
    for (char c : s.toCharArray()) xor ^= c;
    for (char c : t.toCharArray()) xor ^= c;
    return xor;
}
```


### 415. Add Strings (Elementary Addition Pattern)


- **Core Flaw & Doubts:**
    - **String Prepend Trap (`res = val + res`):** Creates a brand-new `String` object on every iteration, causing immutable string copies and degrading time complexity from $O(N)$ to $O(N^2)$.
    - **Code Duplication (3 Separate Loops Trap):** Writing separate `while` loops for `num1`, `num2`, and remaining carry overcomplicates pointer tracking unnecessarily.


- **Key Learnings & Mental Blueprint:**
    - **Unified Loop Condition:** Combine everything into **1 single loop**: `while (i >= 0 || j >= 0 || carry > 0)`.
    - **Default Out-of-Bounds to Zero:** Use ternary operator `(i >= 0) ? num1.charAt(i--) - '0' : 0` to treat shorter or completed strings as `0` automatically without extra loops.
    - **StringBuilder Essential Methods:**
        - `sb.append(val % 10);` — Appends digits in $O(1)$ constant time.
        - `sb.reverse();` — Inverts the entire accumulated result in $O(N)$ time.
        - `sb.toString();` — Converts the mutable builder to a final immutable `String`.


- **Optimal Template ($O(N)$ Time / $O(N)$ Space):**


  ```java
  public String addStrings(String num1, String num2) {
      StringBuilder sb = new StringBuilder();
      int i = num1.length() - 1;
      int j = num2.length() - 1;
      int carry = 0;


      // 1 single loop handles num1, num2, and leftover carry!
      while (i >= 0 || j >= 0 || carry > 0) {
          // Treat completed / out-of-bounds numbers as 0
          int n1 = (i >= 0) ? num1.charAt(i--) - '0' : 0;
          int n2 = (j >= 0) ? num2.charAt(j--) - '0' : 0;
          int sum = n1 + n2 + carry;


          sb.append(sum % 10); // Append single digit
          carry = sum / 10;    // Update carry
      }


      // Reverse once at the end and convert to String
      return sb.reverse().toString();
  }


## 🔢 Math & Bit Manipulation


### 7. Reverse Integer


- **Core Flaw & Doubts:**
  1. **The 64-bit Environment Constraint Trap:** Relying on `long` variables to store the reversed value before casting back to `int` works logically, but violates environment constraints banning 64-bit types.
  2. **Asymmetric Integer Range Trap (`Math.abs` Failure):** `Integer.MIN_VALUE` ($-2,147,483,648$) has a larger absolute magnitude than `Integer.MAX_VALUE` ($2,147,483,647$). Performing `Math.abs(Integer.MIN_VALUE)` on a 32-bit `int` silently overflows back to a negative number.
  3. **Post-Check vs. Pre-Check Overflow:** Checking bounds *after* multiplication requires a larger data type (`long`). Checking bounds *before* multiplication prevents overflow in 32-bit space altogether.


- **Key Learnings & Mental Blueprint:**
  - **Native Truncated Modulo:** Java handles negative modulo natively (e.g., `-123 % 10 = -3`). No need to convert negative numbers to positive via `Math.abs()`.
  - **32-Bit Boundary Pre-Check Strategy:** Before multiplying by 10, check if `rev` already exceeds $\frac{\text{LIMIT}}{10}$:
    ```java
    public int reverse(int x) {
        int rev = 0;
        while (x != 0) {
            int digit = x % 10;


            // Pre-check: prevents overflow BEFORE multiplication happens
            if (rev > Integer.MAX_VALUE / 10 || rev < Integer.MIN_VALUE / 10) {
                return 0;
            }


            rev = rev * 10 + digit;
            x /= 10;
        }
        return rev;
    }
    ```
  - **Alternative: Java Built-in Exact Math (`ArithmeticException`):**
    Java provides built-in methods that automatically throw an exception on overflow, eliminating manual `/ 10` boundary calculations:
    ```java
    try {
        rev = Math.addExact(Math.multiplyExact(rev, 10), digit);
    } catch (ArithmeticException e) {
        return 0; // Overflow caught safely!
    }
    ```




### 190. Reverse Bits


- **Core Flaw & Doubts:**
  1. **Premature Loop Termination:** Using a condition like `while (n > 0)` stops processing early when `n` runs out of set bits, ignoring leading zeros that must become trailing zeros in the reversed result.
  2. **Arithmetic Modulo Trap with Negative Numbers:** Using `n % 2` and `n / 2` fails for negative integers because Java's `%` operator preserves signs (e.g., `-5 % 2 = -1`).
  3. **Logical vs. Arithmetic Right Shift:** Using standard signed right shift (`>>`) fills new bits on the left with `1`s for negative numbers. Unsigned right shift (`>>>`) must be used to always pad with `0`s.


- **Key Learnings & Mental Blueprint:**
  - **Fixed 32-Bit Frame:** Always run bitwise loops for fixed-width integers a strict number of times (e.g., `i = 0` to `31`).
  - **The Bitwise Accumulation Pattern:**
    1. Extract rightmost bit: `n & 1`
    2. Make room in result: `res << 1`
    3. Append bit: `res | (n & 1)`
    4. Discard processed bit safely: `n >>>= 1`
    ```java
    public int reverseBits(int n) {
        int res = 0;
        for (int i = 0; i < 32; i++) {
            res = (res << 1) | (n & 1);
            n >>>= 1; // Logical right shift (zero-fill)
        }
        return res;
    }
    ```
  - **Follow-up Optimization (Byte Lookup Table):** Split 32-bit integer into 4 bytes (8 bits each), precalculate a 256-element cache array `cache[256]`, and combine the 4 reversed bytes in $O(1)$ time.


### 263. Ugly Number


-   **Mistakes Made:**
    
    -   **Searching for Primes ($O(N)$):** Attempted to test every number up to $n$ for primality instead of reducing $n$ directly.
        
    -   **Misinterpreting Operators:** Used division (`/`) instead of modulo (`%`) to test clean divisibility.
        
    -   **Ignoring Non-Positive Inputs:** Missed the _"positive integer"_ constraint, leading to an infinite loop with `n = 0` (`0 % factor == 0` is always true).
        
-   **Key Takeaways:**
    
    -   **Prime Factor Reduction:** Don't find primes; strip allowed factors ($2, 3, 5$) completely via repeated division ($O(\log N)$).
        
    -   **Base Guard (`n <= 0`):** Non-positive numbers cannot be ugly; explicitly return `false` early to prevent zero-divisibility infinite loops.
        
    -   **Target Residue:** If $n$ contains _only_ factors $2, 3,$ and $5$, stripping them leaves `n == 1`.
        
-   **Optimal Template:**
    
    Java
    
    ```
    public boolean isUgly(int n) {
        if (n <= 0) return false;
    
        for (int factor : new int[]{2, 3, 5}) {
            while (n % factor == 0) n /= factor;
        }
        return n == 1;
    }
    ```




### 401. Binary Watch (Fixed Search Space & Bit Counting)


- **Core Flaw & Doubts:**
  - **Loop Incrementor Typo Trap:** Writing `for (int j = 0; j < 60; i++)` instead of `j++` causes `j` to stay `0` forever, leading to an **infinite loop and TLE**.
  - **Backtracking Over-Engineering:** Trying to generate bit combinations from the bottom up causes unnecessary complexity. Always check search space size first!
  - **Manual Minute Padding Bug:** Hand-rolled ternary padding like `(j / 10 > 0) ? "" + j : "0" + j` works, but `String.format("%d:%02d", i, j)` is cleaner, less prone to off-by-one errors, and directly handles zero-padding (`%02d`).


- **Key Learnings & Mental Blueprint:**
  - **Fixed Search Space ($O(1)$ Brute Force):** A clock has only $12 \times 60 = 720$ total valid times. Iterating over all hours ($0..11$) and minutes ($0..59$) takes constant time ($O(1)$).
  - **`Integer.bitCount(n)` Method:**
    - Returns the count of set 1-bits in the 2's complement binary representation of an integer in $O(1)$ time.
    - **Interview Pitfall / Follow-Up:** If the interviewer asks, *"How does `bitCount` work internally without using Java built-ins?"*
      1. **Brian Kernighan's Algorithm:** `while (n != 0) { n &= (n - 1); count++; }` — clears the lowest set bit in $O(\text{set bits})$ time.
      2. **Bitwise Shift:** `(n & 1)` check followed by `n >>>= 1` in $O(32)$ steps.


- **Optimal Template ($O(1)$ Time / $O(1)$ Space):**


  ```java
  public List<String> readBinaryWatch(int turnedOn) {
      List<String> res = new ArrayList<>();


      // 12 hours x 60 minutes = 720 total iterations
      for (int i = 0; i < 12; i++) {
          for (int j = 0; j < 60; j++) { // Ensure j++ here (avoid TLE typo)
              if (Integer.bitCount(i) + Integer.bitCount(j) == turnedOn) {
                  res.add(String.format("%d:%02d", i, j));
              }
          }
      }


      return res;
  }
  ```


## 🗂️ Hash Table & Sets


### 349. Intersection of Two Arrays


-   **Mistakes & Anti-Patterns:**

    -   **`ArrayList.contains()` / `indexOf()` Trap:** Searching an `ArrayList` sequentially inside a loop creates $O(N \times K)$ complexity.

    -   **Stream Overhead:** `.stream().mapToInt().toArray()` adds heavy autoboxing and runtime slowdowns over simple loops.

    -   **HashSet Memory Overhead:** While $O(N + M)$ theoretically, `HashSet` hashing and boxing (`int` -> `Integer`) makes it slightly slower (2-3 ms) than primitive array lookups.

-   **Key Takeaways:**

    -   **HashSet Deduplication:** Standard $O(N + M)$ solution uses two `HashSet`s to filter duplicates and match intersections in $O(1)$ average time.

    -   **Direct Address Table (`boolean[1001]`):** When input values are bounded ($0 \le x \le 1000$), use primitive boolean arrays for $O(N + M)$ time and 0 ms runtime by eliminating object creation.

    -   **Manual Array Copying:** Always transfer values from a Set/Collection to an `int[]` using an explicit `for` loop instead of Streams.

-   **Optimal Templates:**

    **Approach 1: Two HashSets (General Case - $O(N + M)$ Time | $O(N + M)$ Space)**

    Java

    ```
    public int[] intersection(int[] nums1, int[] nums2) {
        Set<Integer> set = new HashSet<>();
        for (int num : nums1) set.add(num);
    
        Set<Integer> intersection = new HashSet<>();
        for (int num : nums2) {
            if (set.contains(num)) intersection.add(num);
        }
    
        int[] result = new int[intersection.size()];
        int i = 0;
        for (int num : intersection) result[i++] = num;
    
        return result;
    }
    
    ```

    **Approach 2: Direct Address Table (Bounded Inputs - 0 ms Fast Path)**

    Java

    ```
    public int[] intersection(int[] nums1, int[] nums2) {
        boolean[] seen = new boolean[1001];
        for (int num : nums1) seen[num] = true;
    
        boolean[] intersect = new boolean[1001];
        int count = 0;
        for (int num : nums2) {
            if (seen[num] && !intersect[num]) {
                intersect[num] = true;
                count++;
            }
        }
    
        int[] result = new int[count];
        int idx = 0;
        for (int i = 0; i < 1001; i++) {
            if (intersect[i]) result[idx++] = i;
        }
        return result;
    }
    ```


### 350. Intersection of Two Arrays II


-   **Mistakes & Confusion:**

    -   **Two-Map Parallel Loop Trap:** Overcomplicating by building frequency maps for _both_ arrays and trying to iterate them simultaneously.

    -   **Set vs. Map Confusion:** Set tracking only records _existence_, failing when duplicate frequencies matter.

    -   **Unnecessary Frequency Minimum Calculations:** Trying to calculate $\min(freq_1, freq_2)$ up front instead of dynamically consuming items on the fly.

-   **Key Takeaways & Mental Blueprint:**

    -   **The Inventory Model (Single Map):** Treat `nums1` as an **inventory count** map (`Map<Integer, Integer>`). Iterate `nums2` like a customer: if an item exists in inventory (`count > 0`), add it to the result and **decrement** its inventory count (`count - 1`).

    -   **Bounded Constraints Fast Path (`int[1001]`):** When constraints state $0 \le x \le 1000$, replace `HashMap` with a primitive array (`int[] freq = new int[1001]`) to avoid boxing overhead and achieve a **0 ms** runtime.

    -   **Follow-Up Questions Strategy:**

        1.  _If sorted:_ Use **Two Pointers** ($O(N + M)$ time, $O(1)$ space).

        2.  _If $N \ll M$:_ Hash the smaller array to save space ($O(\min(N, M))$ memory).

        3.  _If $nums2$ is on disk:_ Load `nums1` into memory map, then stream $nums2$ block-by-block.

-   **Optimal Templates:**

    **Approach 1: HashMap Inventory ($O(N + M)$ Time | $O(N)$ Space)**

    Java

    ```
    public int[] intersect(int[] nums1, int[] nums2) {
        Map<Integer, Integer> map = new HashMap<>();
        for (int num : nums1) map.put(num, map.getOrDefault(num, 0) + 1);
    
        List<Integer> result = new ArrayList<>();
        for (int num : nums2) {
            int count = map.getOrDefault(num, 0);
            if (count > 0) {
                result.add(num);
                map.put(num, count - 1); // Consume from inventory
            }
        }
    
        int[] res = new int[result.size()];
        int idx = 0;
        for (int num : result) res[idx++] = num;
        return res;
    }
    
    ```

    **Approach 2: Direct Address Table (Bounded Inputs - 0 ms Fast Path)**

    Java

    ```
    public int[] intersect(int[] nums1, int[] nums2) {
        int[] freq = new int[1001];
        for (int num : nums1) freq[num]++;
    
        int[] temp = new int[Math.min(nums1.length, nums2.length)];
        int count = 0;
    
        for (int num : nums2) {
            if (freq[num] > 0) {
                temp[count++] = num;
                freq[num]--; // Consume from inventory
            }
        }
    
        return Arrays.copyOf(temp, count);
    }
    ```




### Find Common Elements / Intersection Values (Nested Loops vs. HashSets)


- **Core Flaw & Doubts:**
    - **The "Big-O is Always King" Fallacy:** Assuming $O(N + M)$ HashSet is always faster than $O(N \times M)$ nested loops. For very small array constraints ($N \le 100$), the memory allocation and hashing overhead of `HashSet` make it slower than raw primitive nested loops.
    - **Array Allocation Overhead:** Initializing `int[] res = new int[2]` allocates heap memory. Using local primitive variables (`int c1 = 0, c2 = 0;`) keeps counters on the lightning-fast stack.


- **Key Learnings & Mental Blueprint:**
    - **Constraint Awareness:** Always check input sizes. If $N$ is small, simple linear scans with `break` can outperform complex data structures due to cache locality.
    - **Stack vs Heap:** Prefer local primitive variables over small helper arrays for counting to optimize memory and register access.


- **Optimal Template ($O(N \times M)$ Time / $O(1)$ Space for Small Constraints):**


  ```java
  public int[] findIntersectionValues(int[] nums1, int[] nums2) {
      int c1 = 0;
      int c2 = 0;


      // Count how many elements of nums1 exist in nums2
      for (int i = 0; i < nums1.length; i++) {
          for (int j = 0; j < nums2.length; j++) {
              if (nums1[i] == nums2[j]) {
                  c1++;
                  break; // Stop early once found
              }
          }
      }


      // Count how many elements of nums2 exist in nums1
      for (int i = 0; i < nums2.length; i++) {
          for (int j = 0; j < nums1.length; j++) {
              if (nums2[i] == nums1[j]) {
                  c2++;
                  break; // Stop early once found
              }
          }
      }


      return new int[]{c1, c2};
  }
  ```


## 🔍 Binary Search & Search Space


### 367. Valid Perfect Square


- **Core Flaw & Intuition Bridge:**
    - **Recognizing Binary Search on Solution Space:** Initially thought of sequential searching ($O(N)$ brute force). Realized that searching for an answer in a monotonically sorted range ($1$ to $num$) is a classic **Binary Search on Answer** pattern ($O(\log N)$).
    - **Print Statement Trap:** Left debug `System.out.println()` inside the loop, which crushed performance. Removing it instantly dropped runtime to 0 ms.


- **Key Learnings & Mental Blueprint:**
    - **Pattern Trigger:** When looking for an integer $x$ such that $f(x) == \text{target}$ over a sorted numerical range, use Binary Search instead of linear loops.
    - **Overflow Safety:** Cast `mid * mid` to `long` (or use `mid <= num / mid`) to prevent 32-bit integer overflow during multiplication.


- **Optimal Template:**
  ```java
  public boolean isPerfectSquare(int num) {
      int beg = 1, end = num;
      while (beg <= end) {
          int mid = beg + (end - beg) / 2;
          long square = (long) mid * mid;
          
          if (square == num) return true;
          else if (square > num) end = mid - 1;
          else beg = mid + 1;
      }
      return false;
  }
## 📊 Arrays & Tracking


### 414. Third Maximum Number


- **Core Flaw & Doubts:**
    - **`Integer.MIN_VALUE` Boundary Trap:** Initializing tracking variables to `Integer.MIN_VALUE` fails when `-2147483648` is a real input in `nums`, making it impossible to distinguish an uninitialized slot from a valid value.
    - **Object Boxing Overhead:** Using `Long` wrapper objects or `TreeSet` introduces heap allocation and auto-boxing penalties, slowing down runtime metrics.


- **Key Learnings & Mental Blueprint:**
    - **Primitive Sentinels (`Long.MIN_VALUE`):** When dealing with 32-bit signed integers (`int`), use primitive 64-bit `long` initialized to `Long.MIN_VALUE`. Since $-2^{63} < -2^{31}$, every possible `int` value can be safely assigned without `null` checks or boundary conflicts.
    - **Early Duplicate Guard:** Check `if (nums[i] == max1 || nums[i] == max2 || nums[i] == max3) continue;` upfront to avoid corrupting max order during cascading assignments.


- **Optimal Template (0 ms / 100th Percentile Fast Path):**
  ```java
  public int thirdMax(int[] nums) {
      long max1 = Long.MIN_VALUE;
      long max2 = Long.MIN_VALUE;
      long max3 = Long.MIN_VALUE;


      for (int i = 0; i < nums.length; i++) {
          // Skip duplicate values already stored
          if (nums[i] == max1 || nums[i] == max2 || nums[i] == max3) {
              continue;
          }


          // Cascading update
          if (nums[i] > max1) {
              max3 = max2;
              max2 = max1;
              max1 = nums[i];
          } else if (nums[i] > max2) {
              max3 = max2;
              max2 = nums[i];
          } else if (nums[i] > max3) {
              max3 = nums[i];
          }
      }


      // Return third max if updated; otherwise return first max
      return max3 != Long.MIN_VALUE ? (int) max3 : (int) max1;
  }


	```