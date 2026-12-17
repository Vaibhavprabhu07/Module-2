## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
<img width="500" height="302" alt="image" src="https://github.com/user-attachments/assets/769a1a53-c8c3-4534-94c0-1da3856260e2" />

## Output
<img width="285" height="105" alt="image" src="https://github.com/user-attachments/assets/72bd93cc-4497-4df7-b44d-b7d78cbcff49" />

## Result
thus got the output
