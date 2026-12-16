# 19AI304 – Fundamentals of C Programming – 2025 Odd – M4
# IAPR-4 – Module 4 – FoC

## Name: K RAGAPRIYAN
## Reg.No: 212225040323

## 7. Implementation of Functions
## 8. Implementation of Passing Parameters

---

# Ex.No: 16

**Date:** 19/11/2026

**Problem Statement:**

Implement a C program to read a date in the format DD/MM/YYYY and determine whether the entered date is valid. The program should check the correctness of the day, month, and year, including leap year calculations for February.

### Aim:
To implement a C program that validates a user-entered date using a function without parameters and without a return value, ensuring the correctness of the day, month, year, and leap year conditions.

### Algorithm:

**Step 1:** Start.

**Step 2:** Include the standard input-output library: `#include <stdio.h>`.

**Step 3:** Call the function `validateDate()`.

**Inside the `validateDate()` function:**

**Step 4:** Declare variables `dd`, `mm`, and `yy`.

**Step 5:** Ask the user to enter a date in DD/MM/YYYY format.

**Step 6:** Read the date values using `scanf()`.

**Step 7:** Check whether the year is between 1900 and 9999.
- If the year is invalid, display "Year is not valid" and stop further checks.

**Step 8:** Check whether the month is between 1 and 12.
- If the month is invalid, display "Month is not valid" and stop further checks.

**Step 9:** If the month has 31 days, check whether the day is between 1 and 31.

**Step 10:** If the month has 30 days, check whether the day is between 1 and 30.

**Step 11:** If the month is February:
- Check whether the day is between 1 and 28.
- If the day is 29, verify whether the year is a leap year.

**Step 12:** If any valid condition is satisfied, display "Date is valid."

**Step 13:** Otherwise, display "Date is invalid."

**Step 14:** Stop.

### Program:

```c
#include <stdio.h>

void validateDate()
{
    int dd, mm, yy;
    int maxDays;

    printf("Enter the date (DD/MM/YYYY): ");
    scanf("%d/%d/%d", &dd, &mm, &yy);

    if (yy < 1900 || yy > 9999)
    {
        printf("Year is not valid\n");
        return;
    }

    if (mm < 1 || mm > 12)
    {
        printf("Month is not valid\n");
        return;
    }

    if (mm == 2)
    {
        if ((yy % 400 == 0) || (yy % 4 == 0 && yy % 100 != 0))
            maxDays = 29;
        else
            maxDays = 28;
    }
    else if (mm == 4 || mm == 6 || mm == 9 || mm == 11)
    {
        maxDays = 30;
    }
    else
    {
        maxDays = 31;
    }

    if (dd >= 1 && dd <= maxDays)
        printf("Date is valid.\n");
    else
        printf("Date is invalid.\n");
}

int main()
{
    validateDate();
    return 0;
}
```

### Output:

```text
Enter the date (DD/MM/YYYY): 29/02/2024
Date is valid.
```

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

# 19AI304 – Fundamentals of C Programming – 2025 Odd – M4
# IAPR-4 – Module 4 – FoC

# Ex.No: 17

**Date:** 19/11/2026

**Problem Statement:**

Develop a C program to read two numbers from the user and determine the maximum and minimum values. Use user-defined functions with arguments and return values—one function to find the maximum (`max()`) and another to find the minimum (`min()`).

### Aim:
To develop a C program that uses functions with parameters and return values to compute and display the maximum and minimum of two user-entered numbers.

### Algorithm:

**Step 1:** Start.

**Step 2:** Include the standard input-output library: `#include <stdio.h>`.

**Step 3:** Declare variables `num1`, `num2`, `maximum`, and `minimum`.

**Step 4:** Ask the user to enter two numbers.

**Step 5:** Read the numbers using `scanf()`.

**Step 6:** Call the function `max(num1, num2)`.

**Inside the `max(num1, num2)` function:**
- **Step 6.1:** Receive two integer arguments.
- **Step 6.2:** Compare the two numbers.
- **Step 6.3:** If `num1 > num2`, return `num1`.
- **Step 6.4:** Otherwise, return `num2`.

**Step 7:** Store the returned value in `maximum`.

**Step 8:** Call the function `min(num1, num2)`.

**Inside the `min(num1, num2)` function:**
- **Step 8.1:** Receive two integer arguments.
- **Step 8.2:** Compare the two numbers.
- **Step 8.3:** If `num1 > num2`, return `num2`.
- **Step 8.4:** Otherwise, return `num1`.

**Step 9:** Store the returned value in `minimum`.

**Step 10:** Display the maximum and minimum values.

**Step 11:** Stop.

### Program:

```c
#include <stdio.h>

int max(int a, int b)
{
    if (a > b)
        return a;
    else
        return b;
}

int min(int a, int b)
{
    if (a > b)
        return b;
    else
        return a;
}

int main()
{
    int num1, num2, maximum, minimum;

    printf("Enter two numbers: ");
    scanf("%d %d", &num1, &num2);

    maximum = max(num1, num2);
    minimum = min(num1, num2);

    printf("Maximum = %d\n", maximum);
    printf("Minimum = %d\n", minimum);

    return 0;
}
```

### Output:

```text
Enter two numbers: 25 10
Maximum = 25
Minimum = 10
```

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

# 19AI304 – Fundamentals of C Programming – 2025 Odd – M4
# IAPR-4 – Module 4 – FoC

# Ex.No: 18

**Date:** 19/11/2026

**Problem Statement:**

Develop a C program to convert temperatures between Celsius and Fahrenheit. Convert Celsius to Fahrenheit using a function that returns the converted value. Convert Fahrenheit to Celsius using another function that returns the converted value. Display the results in the `main()` function.

### Aim:
To develop a C program that converts temperatures between Celsius and Fahrenheit using functions with return values.

### Algorithm:

**Step 1:** Start.

**Step 2:** Include the standard input-output library: `#include <stdio.h>`.

**Step 3:** Declare function prototypes:
- `float celtof();`
- `float ftocel();`

**Step 4:** Enter the `main()` function.

**Step 5:** Call the `celtof()` function to convert Celsius to Fahrenheit.

**Inside the `celtof()` function:**
- Declare float variables `C` and `F`.
- Display the message: "Enter the temperature in Celsius".
- Read the value of `C` from the user.
- Calculate Fahrenheit using the formula: `F = (C * 9 / 5) + 32`.
- Return `F` to `main()`.

**Step 6:** Print the returned Fahrenheit value in `main()`.

**Step 7:** Call the `ftocel()` function to convert Fahrenheit to Celsius.

**Inside the `ftocel()` function:**
- Declare float variables `f` and `celsius`.
- Display the message: "Enter the temperature in Fahrenheit".
- Read the value of `f` from the user.
- Calculate Celsius using the formula: `celsius = (f - 32) * 5 / 9`.
- Return `celsius` to `main()`.

**Step 8:** Print the returned Celsius value in `main()`.

**Step 9:** Stop.

### Program:

```c
#include <stdio.h>

float celtof()
{
    float C, F;

    printf("Enter the temperature in Celsius: ");
    scanf("%f", &C);

    F = (C * 9 / 5) + 32;

    return F;
}

float ftocel()
{
    float f, celsius;

    printf("Enter the temperature in Fahrenheit: ");
    scanf("%f", &f);

    celsius = (f - 32) * 5 / 9;

    return celsius;
}

int main()
{
    float fahrenheit, celsius;

    fahrenheit = celtof();
    printf("Temperature in Fahrenheit = %.2f\n", fahrenheit);

    celsius = ftocel();
    printf("Temperature in Celsius = %.2f\n", celsius);

    return 0;
}
```

### Output:

```text
Enter the temperature in Celsius: 37
Temperature in Fahrenheit = 98.60
Enter the temperature in Fahrenheit: 98.6
Temperature in Celsius = 37.00
```

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

# 19AI304 – Fundamentals of C Programming – 2025 Odd – M4
# IAPR-4 – Module 4 – FoC

# Ex.No: 19

**Date:** 19/11/2026

**Problem Statement:**

Build a C program to print the elements of a given 4×4 matrix in spiral order, starting from the top-left element and moving clockwise, using a user-defined parameterized function without a return value `spiralPrint()`.

### Aim:
To build a C program to display the elements of a 2D array in spiral form, traversing the outer elements first and then moving inward in a clockwise direction, using a user-defined parameterized function without a return value `spiralPrint()`.

### Algorithm:

**Step 1:** Start.

**Step 2:** Include the standard input-output library: `#include <stdio.h>`.

**Step 3:** Define constants `R` and `C` for the number of rows and columns in the matrix.

**Step 4:** Declare a function `spiralPrint(int m, int n, int a[R][C])` to print the matrix in spiral order.

**Inside the `spiralPrint()` function:**

**Step 5:** Initialize the variables:
- `k = 0` → starting row index.
- `l = 0` → starting column index.
- `m` → ending row index.
- `n` → ending column index.

Repeat the following while `k < m` and `l < n`:

- **a. Print the top row from left to right:**
  - Loop from column `l` to `n-1` and print `a[k][i]`.
  - Increment `k`.

- **b. Print the last column from top to bottom:**
  - Loop from row `k` to `m-1` and print `a[i][n-1]`.
  - Decrement `n`.

- **c. If `k < m`, print the bottom row from right to left:**
  - Loop from column `n-1` to `l` and print `a[m-1][i]`.
  - Decrement `m`.

- **d. If `l < n`, print the first column from bottom to top:**
  - Loop from row `m-1` to `k` and print `a[i][l]`.
  - Increment `l`.

**Step 6:** In the `main()` function:
- Declare and initialize a 4×4 matrix `a`.
- Call `spiralPrint(R, C, a)` to print the elements in spiral order.

**Step 7:** Stop.

### Program:

```c
#include <stdio.h>

#define R 4
#define C 4

void spiralPrint(int m, int n, int a[R][C])
{
    int k = 0, l = 0, i;

    while (k < m && l < n)
    {
        for (i = l; i < n; i++)
            printf("%d ", a[k][i]);

        k++;

        for (i = k; i < m; i++)
            printf("%d ", a[i][n - 1]);

        n--;

        if (k < m)
        {
            for (i = n - 1; i >= l; i--)
                printf("%d ", a[m - 1][i]);

            m--;
        }

        if (l < n)
        {
            for (i = m - 1; i >= k; i--)
                printf("%d ", a[i][l]);

            l++;
        }
    }
}

int main()
{
    int a[R][C] = {
        {1, 2, 3, 4},
        {5, 6, 7, 8},
        {9, 10, 11, 12},
        {13, 14, 15, 16}
    };

    printf("The elements in spiral order are:\n");
    spiralPrint(R, C, a);

    return 0;
}
```

### Output:

```text
The elements in spiral order are:
1 2 3 4 8 12 16 15 14 13 9 5 6 7 11 10
```

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

# 19AI304 – Fundamentals of C Programming – 2025 Odd – M4
# IAPR-4 – Module 4 – FoC

# Ex.No: 20

**Date:** 19/11/2026

**Problem Statement:**

Build a C program to convert a string such that the first and last characters, as well as the characters before and after each space, are converted to uppercase. Implement this using a user-defined parameterized function without a return value.

### Aim:
To build a C program to convert a string as described above, using a user-defined parameterized function without a return value `convertFirstCLastC(char str[])`.

### Algorithm:

**Step 1:** Start.

**Step 2:** Include the standard input-output library: `#include <stdio.h>`, along with the string and character handling libraries.

**Step 3:** Declare a user-defined void function `convertFirstCLastC(char str[])` that takes the string as a parameter.

**Step 4:** Inside the `convertFirstCLastC(char str[])` function:
- Find the length of the string `len`.
- Convert the first character `str[0]` to uppercase.
- Loop through the string from index `1` to `len-2`:
  - If a character is a space, capitalize the character before and after it.
- Convert the last character `str[len-1]` to uppercase.

**Step 5:** In the `main()` function:
- Declare a string `str[100]`.
- Read the input string from the user.
- Call the function `convertFirstCLastC(str)`.
- Print the modified string.

**Step 6:** Stop.

### Program:

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

void convertFirstCLastC(char str[])
{
    int len = strlen(str);
    int i;

    if (len == 0)
        return;

    str[0] = toupper((unsigned char)str[0]);

    for (i = 1; i < len - 1; i++)
    {
        if (str[i] == ' ')
        {
            str[i - 1] = toupper((unsigned char)str[i - 1]);
            str[i + 1] = toupper((unsigned char)str[i + 1]);
        }
    }

    str[len - 1] = toupper((unsigned char)str[len - 1]);
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    str[strcspn(str, "\n")] = '\0';

    convertFirstCLastC(str);

    printf("Modified string: %s\n", str);

    return 0;
}
```

### Output:

```text
Enter a string: hello world from c
Modified string: HellO WorlD FroM C
```

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.
