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
<img width="590" height="415" alt="image" src="https://github.com/user-attachments/assets/9ae05b5e-7c6f-478c-b4d5-87ae705ddcb0" />

## Output
<img width="427" height="97" alt="image" src="https://github.com/user-attachments/assets/5a75a7ea-9cdc-4654-a929-733a45a2f577" />
<img width="415" height="102" alt="image" src="https://github.com/user-attachments/assets/78135413-3602-4389-b31f-c2a066364834" />



## Result:
Thus, the Python program to check whether a given number is a palindrome using a while loop was written and executed successfully.
