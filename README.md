# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
## 3. Implementation of programs using conditional statements.
## 4. Implementation of programs using various control statements.
# Ex.No:6
  Build a C program to input a student’s marks in three subjects (Math, Science, and English). Calculate the average marks and determine the grade using nested if-else statements with safe floating-point comparisons based on the following grading criteria:
    
  A: 90 and above
  
  B: 75 to 89.99
  
  C: 50 to 74.99
  
  F: below 50
  
  The program should display the average marks up to two decimal places and the corresponding grade. 
  
# Date : 
# Aim:
 To build a C program that receives inputs for a student’s marks in three subjects, calculates the average, and determines the grade using nested if-else statements with safe floating-point comparisons.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare float variables math, science, english to store marks of each subject.
### Step 4: 
  Declare a float variable average to store the average marks.
### Step 5: 
  Prompt the user to enter marks for Math, Science, and English.
### Step 6: 
  Read the input marks.
### Step 7: 
  Calculate the average marks using the formula:
   
  average=(math + science + english​)/3.0f
### Step 8: 
  Check if average is greater than or equal to 90.0f

  If yes, print Grade A.

  Else, proceed to Step 9.  
### Step 9:
  Check if average is greater than or equal to 75.0f

  If yes, print Grade B.

  Else, proceed to Step 10.
### Step 10:
  Check if average is greater than or equal to 50.0f

  If yes, print Grade C.

  Else, print Grade F.
### Step 11:
  Stop
# Program:#include <stdio.h>

#define EPS 1e-9

int main(void) {
    double m1, m2, m3;

    printf("Enter marks for 3 subjects (0 to 100): ");
    if (scanf("%lf %lf %lf", &m1, &m2, &m3) != 3) {
        printf("Invalid input.\n");
        return 1;
    }

    if (m1 < 0.0 || m1 > 100.0 || m2 < 0.0 || m2 > 100.0 || m3 < 0.0 || m3 > 100.0) {
        printf("Marks must be between 0 and 100.\n");
        return 1;
    }

    double average = (m1 + m2 + m3) / 3.0;
    char grade;

    if (average + EPS >= 90.0) {
        grade = 'A';
    } else {
        if (average + EPS >= 80.0) {
            grade = 'B';
        } else {
            if (average + EPS >= 70.0) {
                grade = 'C';
            } else {
                if (average + EPS >= 60.0) {
                    grade = 'D';
                } else {
                    if (average + EPS >= 50.0) {
                        grade = 'E';
                    } else {
                        grade = 'F';
                    }
                }
            }
        }
    }

    printf("Average: %.2f\n", average);
    printf("Grade  : %c\n", grade);

    return 0;
}
# Output:<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/ab6d1220-6de0-4567-8fa6-d38fbea2878e" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:7
  Develop a C program to display the multiplication table of a given number (15) up to 10.
# Date : 
# Aim:
  Develop a C program to display the multiplication table of a given number (15) up to 10.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare an integer variable number and initialize it with 15.
### Step 4: 
  Declare another integer variable i to use as a loop counter.
### Step 5: 
  Use a for loop to iterate from i = 1 to i = 10.
  
  In each iteration:
  
  a. Multiply number by i.
  
  b. Print the result in the format: number x i = result.
### Step 6: 
  Stop

# Program:#include <stdio.h>

int main(void) {
    int number = 15;

    for (int i = 1; i <= 10; i++) {
        printf("%d x %d = %d\n", number, i, number * i);
    }

    return 0;
}
# Output:<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/d770f5c2-9d6e-4b4a-8b7d-5b0eacb48574" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:8
  Develop a C program to check whether a given number is prime or not.
# Date : 
# Aim:
 To develop a C program that determines whether an input number is a prime number using a while loop.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare integer variables:
  
  n to store the number entered by the user.
  
  i to use as a counter (initialize to 2).
  
  f as a flag to indicate whether the number is divisible (initialize to 0).
### Step 4: 
  Read the value of n from the user.
### Step 5: 
  Use a while loop to iterate while i <= n-1:
  
  Check if n % i == 0:

  If yes, set f = 1 (number is not prime) and break the loop.
  
  Increment i by 1.
### Step 6: 
  After the loop:
  
  If f == 0, print that the number is prime.
  
  Else, print that the number is not prime.
### Step 7:   
  Stop
# Program:#include <stdio.h>

int main(void) {
    int n;

    printf("Enter a positive integer: ");
    if (scanf("%d", &n) != 1) {
        printf("Invalid input.\n");
        return 1;
    }

    if (n <= 1) {
        printf("%d is not a prime number.\n", n);
        return 0;
    }

    int i = 2;
    int is_prime = 1;

    while ((long long)i * i <= n) {
        if (n % i == 0) {
            is_prime = 0;
            break;
        }
        i++;
    }

    if (is_prime) {
        printf("%d is a prime number.\n", n);
    } else {
        printf("%d is not a prime number.\n", n);
    }

    return 0;
}
# Output:<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/03715683-3dc3-4826-a5f3-7adcfbd9da54" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:9
  Generate the C code to display the pattern below.  
 ``` 
 12345  
 2   4  
 3   3  
 4   2  
 54321
 ```
# Date : 
# Aim:
 To build a C program that prints the required numeric pattern for a given value of n using nested loops.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables i, j, n, and k.
### Step 4: 
  Read the value of n from the user.
### Step 5: 
  Set i = 1.
### Step 6:  
  Repeat the following steps until i > n:
  
  Step 6.1: For j from i to n, print j if i == 1 or j == i, otherwise print a space.
  
  Step 6.2: Set k = j - 2.
  
  Step 6.3: For j from 1 to i - 1, print k if i == n or j == i - 1, otherwise print a space.
  
  Step 6.4: Decrease k after each print.
  
  Step 6.5: Move to the next line.
  
### Step 7: 
  Increase i and repeat Step 6.
### Step 8:   
  Stop
# Program:#include <stdio.h>

int main(void) {
    int n = 5;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            if (i == 1) {
                printf("%d", j);
            } else if (i == n) {
                printf("%d", n - j + 1);
            } else if (j == 1) {
                printf("%d", i);
            } else if (j == n) {
                printf("%d", n - i + 1);
            } else {
                printf(" ");
            }
        }
        printf("\n");
    }

    return 0;
}
# Output:<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/470638e7-c3e3-4059-8b88-a6aaa48ee5ab" />

# Result: 
  Thus, the program was implemented and executed successfully, and the required output was obtained.

  
# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:10
  c
  
 0
 
 7  0  7
 
 6  7  0  7  6
 
 5  6  7  0  7  6  5
 
 4  5  6  7  0  7  6  5  4
 
 3  4  5  6  7  0  7  6  5  4  3
 
 2  3  4  5  6  7  0  7  6  5  4  3  2
 
 1  2  3  4  5  6  7  0  7  6  5  4  3  2  1

# Aim: 
  To formulate a C program to print a symmetric numeric pattern in which each row contains an increasing sequence of numbers from the row value up to 7, followed by 0 in the center, and then a decreasing sequence of numbers back to the row value.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare integer variables i and j.
### Step 4: 
  Print 0 on the first line.
### Step 5:
  Set i = 7.
### Step 6:
   Repeat Steps 6.1 to 6.4 while `i >= 1`:

   Step 6.1: For `j = i` to `7`, print `j`.

   Step 6.2: Print `0` in the center.

   Step 6.3: For `j = 7` down to `i`, print `j`.

   Step 6.4: Move to the next line.
### Step 7:
  Decrease i by 1 and go back to Step 6.
### Step 8:
  Stop
# Result:
  Thus, the program was implemented and executed successfully, and the required output was obtained.
# Program:
#include <stdio.h>

int main(void) {
    int n = 7;
    int rows = n + 1;

    for (int i = 0; i < rows; i++) {
        int start = rows - i;

        /* Leading spaces to center each row */
        for (int s = 0; s < n - i; s++) {
            printf("  ");
        }

        /* Increasing sequence up to n */
        for (int j = start; j <= n; j++) {
            printf("%d ", j);
        }

        /* Center zero */
        printf("0");

        /* Decreasing sequence back to start */
        for (int j = n; j >= start; j--) {
            printf(" %d", j);
        }

        printf("\n");
    }

    return 0;
}
# Output
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/155e0631-ab37-495e-a750-17361842bbcb" />

