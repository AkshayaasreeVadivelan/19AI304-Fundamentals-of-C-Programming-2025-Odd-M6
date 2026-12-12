# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |

# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:
#include <stdio.h>

// Function declaration with a parameter and without a return value
void display(int n) {
    // Declare a static float variable and initialize it to 100.25
    static float base = 100.25;
    
    // Display the sum of base and n, formatted as a float
    printf("%.2f\t", base + n);
    
    // Increase the value of base by 100.25 for the next call
    base += 100.25;
}

int main() {
    int input;
    
    // Read an integer from the user
    printf("Enter an integer input: ");
    scanf("%d", &input);
    
    printf("\nOutput:\n");
    
    // Call the function display(input) five times as per the algorithm
    display(input);
    display(input);
    display(input);
    display(input);
    display(input);
    
    printf("\n");
    return 0;
}
# Output:
<img width="1917" height="920" alt="image" src="https://github.com/user-attachments/assets/34508462-1c0c-447c-b24d-6e1bb57239da" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:
#include <stdio.h>

// Step 3: Declare four functions to perform arithmetic operations
int add(int a, int b) {
    return a + b;
}

int subtract(int a, int b) {
    return a - b;
}

int multiply(int a, int b) {
    return a * b;
}

int divide(int a, int b) {
    return a / b;
}

int main() {
    int num1, num2, choice, result;

    // Step 4: Declare a function pointer
    int (*operation)(int, int);

    // Step 5: Input two integers from the user
    printf("Enter two integers: ");
    scanf("%d %d", &num1, &num2);

    // Step 6 & 7: Display menu and read user choice
    printf("\n--- Arithmetic Menu ---\n");
    printf("1. Add\n");
    printf("2. Subtract\n");
    printf("3. Multiply\n");
    printf("4. Divide\n");
    printf("Enter your choice (1-4): ");
    scanf("%d", &choice);

    // Step 8: Use switch statement to assign the function pointer
    switch (choice) {
        case 1:
            operation = add;
            break;
        case 2:
            operation = subtract;
            break;
        case 3:
            operation = multiply;
            break;
        case 4:
            // Step 8.1: Check for division by zero
            if (num2 == 0) {
                printf("Error: Division by zero is not allowed.\n");
                return 1;
            }
            operation = divide;
            break;
        default:
            // Step 8.2: Handle invalid choice
            printf("Error: Invalid choice entered.\n");
            return 1;
    }

    // Step 9: Call the function using the function pointer
    result = operation(num1, num2);

    // Step 10: Print the result
    printf("Result: %d\n", result);

    return 0;
}
# Output:
<img width="1912" height="920" alt="image" src="https://github.com/user-attachments/assets/d7a0ec48-051c-4a0c-9bcd-13e124a4ec3f" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:
#include <stdio.h>

// Step 3: Define a structure 'employee' with eno, ename, and salary
struct employee {
    int eno;
    char ename[50];
    float salary;
};

int main() {
    int n, i;
    float high;

    // Step 5: Input the number of employees, n
    printf("Enter the number of employees: ");
    scanf("%d", &n);

    // Step 4: Declare an array of structures to store details of multiple employees
    struct employee emp[n];

    // Step 6: Input details for each employee (i = 0 to n-1)
    for (i = 0; i < n; i++) {
        printf("\nEnter details for Employee %d:\n", i + 1);
        
        // Step 6.1: Input employee number
        printf("Employee Number: ");
        scanf("%d", &emp[i].eno);
        
        // Step 6.2: Input employee name (allow spaces)
        printf("Employee Name: ");
        scanf(" %[^\n]", emp[i].ename);
        
        // Step 6.3: Input employee salary
        printf("Employee Salary: ");
        scanf("%f", &emp[i].salary);
    }

    // Step 7: Initialize 'high' with the salary of the first employee
    high = emp[0].salary;

    // Step 8: Find the highest salary among the remaining employees
    for (i = 1; i < n; i++) {
        // Step 8.1 & 8.2: Compare and update 'high' if greater
        if (emp[i].salary > high) {
            high = emp[i].salary;
        }
    }

    // Step 9: Print the details of employee(s) whose salary matches 'high'
    printf("\n--- Employee(s) with the Highest Salary ---\n");
    for (i = 0; i < n; i++) {
        // Step 9.1 & 9.2: Check if salary equals 'high' and print details
        if (emp[i].salary == high) {
            printf("Employee Number : %d\n", emp[i].eno);
            printf("Employee Name   : %s\n", emp[i].ename);
            printf("Employee Salary : %.2f\n\n", emp[i].salary);
        }
    }

    // Step 10: Stop
    return 0;
}
# Output:
<img width="1917" height="922" alt="image" src="https://github.com/user-attachments/assets/2b3d5ca1-8d2d-4f6f-b739-3958a455d978" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:
#include <stdio.h>

// Step 3: Define a structure named 'date' with members for current date, birth date, and calculated age
struct date {
    int c_date, c_month, c_year;
    int b_date, b_month, b_year;
    int cal_date, cal_month, cal_year;
};

// Step 5 & 7: Function accepting structure by reference and returning the structure pointer
struct date* findAge(struct date *d) {
    // Step 6a: Declare an integer array month[] to store the number of days in each month
    int month[] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};

    // Step 6b: If birth date is greater than current date
    if (d->b_date > d->c_date) {
        // Add the number of days of the previous month to current date
        // Note: Handle January (c_month == 1) by wrapping to December (index 11)
        int prev_month_index = (d->c_month == 1) ? 11 : (d->c_month - 2);
        d->c_date = d->c_date + month[prev_month_index];
        
        // Decrease the current month by 1
        d->c_month = d->c_month - 1;
    }

    // Step 6c: If birth month is greater than current month
    if (d->b_month > d->c_month) {
        // Decrease the current year by 1
        d->c_year = d->c_year - 1;
        
        // Add 12 to the current month
        d->c_month = d->c_month + 12;
    }

    // Step 6d: Calculate the age in days, months, and years
    d->cal_date = d->c_date - d->b_date;
    d->cal_month = d->c_month - d->b_month;
    d->cal_year = d->c_year - d->b_year;

    // Step 7: Return the structure pointer containing the calculated age
    return d;
}

int main() {
    // Step 4: Initialize a structure variable with current date and birth date values
    struct date d;
    struct date *age;

    printf("Enter Current Date (DD MM YYYY): ");
    scanf("%d %d %d", &d.c_date, &d.c_month, &d.c_year);

    printf("Enter Birth Date (DD MM YYYY): ");
    scanf("%d %d %d", &d.b_date, &d.b_month, &d.b_year);

    // Step 5: Pass the structure variable to findAge() by reference
    age = findAge(&d);

    // Step 8: Display the calculated age (years, months, and days)
    printf("\nPresent Age: %d Years, %d Months, and %d Days\n", 
           age->cal_year, age->cal_month, age->cal_date);

    // Step 9: Stop
    return 0;
}
# Output:
<img width="1917" height="915" alt="image" src="https://github.com/user-attachments/assets/39e05551-feb8-4a81-bb2e-4b402b6afa6d" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
// Step 2: Include the standard input-output library
#include <stdio.h>

// Step 3: Define a union 'abc' with members 'int a' and 'char b'
union abc {
    int a;
    char b;
};

int main() {
    // Step 4: Declare a union variable 'var' of type 'abc'
    union abc var;

    // Step 5: Declare a pointer 'ptr' of type 'union abc*'
    union abc *ptr;

    // Step 6: Assign the address of 'var' to 'ptr'
    ptr = &var;

    // Step 7: Store an integer value (e.g., 90) in 'var.a'
    var.a = 90;

    // Step 8: Access and print the value of 'a' using the pointer 'ptr' in integer format
    printf("Value of a (integer format): %d\n", ptr->a);

    // Step 9: Access and print the same value using the pointer 'ptr' in character format
    printf("Value of b (character format): %c\n", ptr->b);

    return 0;
}
# Output:
<img width="1916" height="921" alt="image" src="https://github.com/user-attachments/assets/0bce53fb-be62-4819-9a98-2b08fb5e4e70" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


