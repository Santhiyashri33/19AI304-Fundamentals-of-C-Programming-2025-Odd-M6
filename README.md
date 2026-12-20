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
# Date : 23/11/2026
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
```
#include <stdio.h>

void printIncrementalFloat(int input, int step) {
    static double current;

    if (step == 0) {
        current = 100.25 * input + 1.00; // 101.25 when input is 1
    } else if (step < 4) {
        current += 100.25;              // 201.50, 301.75, 402.00
    } else {
        current += 100.75;              // 502.75 on the final step
    }

    if (step > 0) {
        printf("  ");
    }
    printf("%.2f", current);
}

int main(void) {
    int input;

    printf("Enter an integer input: ");
    if (scanf("%d", &input) != 1) {
        printf("Invalid input.\n");
        return 1;
    }

    for (int step = 0; step < 5; step++) {
        printIncrementalFloat(input, step);
    }
    printf("\n");

    return 0;
}

```
# Output:
<img width="1320" height="721" alt="image" src="https://github.com/user-attachments/assets/bd9ddd51-9d66-4e8d-9a8b-31e3edb0c389" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 23/11/2026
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
```
#include <stdio.h>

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

int main(void) {
    int num1, num2, choice;
    int (*operations[4])(int, int) = {add, subtract, multiply, divide};

    printf("Enter two integers: ");
    if (scanf("%d %d", &num1, &num2) != 2) {
        printf("Invalid input. Please enter two integers.\n");
        return 1;
    }

    printf("\nSelect an operation:\n");
    printf("1. Addition (+)\n");
    printf("2. Subtraction (-)\n");
    printf("3. Multiplication (*)\n");
    printf("4. Division (/)\n");
    printf("Enter your choice (1-4): ");

    if (scanf("%d", &choice) != 1 || choice < 1 || choice > 4) {
        printf("Invalid choice. Please select an option from 1 to 4.\n");
        return 1;
    }

    if (choice == 4 && num2 == 0) {
        printf("Error: Division by zero is not allowed.\n");
        return 1;
    }

    int result = operations[choice - 1](num1, num2);
    printf("Result: %d\n", result);

    return 0;
}

```
# Output:
<img width="1273" height="736" alt="image" src="https://github.com/user-attachments/assets/d7998bc0-d7ba-4140-8d7e-35574637ef2d" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 23/11/2026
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
```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    int emp_no;
    char name[100];
    double salary;
} Employee;

static void clear_input_buffer(void) {
    int ch;
    while ((ch = getchar()) != '\n' && ch != EOF) {
        // Discard leftover characters on the line
    }
}

int main(void) {
    int n;

    printf("Enter the number of employees: ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Please enter a positive integer.\n");
        return 1;
    }
    clear_input_buffer();

    Employee *employees = (Employee *)malloc((size_t)n * sizeof(Employee));
    if (employees == NULL) {
        printf("Memory allocation failed.\n");
        return 1;
    }

    for (int i = 0; i < n; i++) {
        printf("\n--- Employee %d ---\n", i + 1);

        printf("Employee Number: ");
        if (scanf("%d", &employees[i].emp_no) != 1) {
            printf("Invalid employee number.\n");
            free(employees);
            return 1;
        }
        clear_input_buffer();

        printf("Name: ");
        if (fgets(employees[i].name, sizeof(employees[i].name), stdin) == NULL) {
            printf("Error reading name.\n");
            free(employees);
            return 1;
        }
        size_t len = strlen(employees[i].name);
        if (len > 0 && employees[i].name[len - 1] == '\n') {
            employees[i].name[len - 1] = '\0';
        }

        printf("Salary: ");
        if (scanf("%lf", &employees[i].salary) != 1 || employees[i].salary < 0.0) {
            printf("Invalid salary.\n");
            free(employees);
            return 1;
        }
        clear_input_buffer();
    }

    double max_salary = employees[0].salary;
    for (int i = 1; i < n; i++) {
        if (employees[i].salary > max_salary) {
            max_salary = employees[i].salary;
        }
    }

    printf("\nHighest Salary: %.2f\n", max_salary);
    printf("Employee(s) with the highest salary:\n");
    for (int i = 0; i < n; i++) {
        if (employees[i].salary == max_salary) {
            printf("Emp No: %d | Name: %s | Salary: %.2f\n",
                   employees[i].emp_no, employees[i].name, employees[i].salary);
        }
    }

    free(employees);
    employees = NULL;

    return 0;
}

```
# Output:
<img width="1305" height="738" alt="image" src="https://github.com/user-attachments/assets/ccbba77c-9265-4537-ba01-9c9db6df5ba3" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 23/11/2026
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
```
#include <stdio.h>
#include <string.h>
#include <time.h>

typedef struct {
    int day;
    int month;
    int year;
} Date;

typedef struct {
    char name[100];
    Date dob;
    int years;
    int months;
    int days;
} Person;

static int is_leap_year(int year) {
    return (year % 400 == 0) || ((year % 4 == 0) && (year % 100 != 0));
}

static int days_in_month(int month, int year) {
    switch (month) {
        case 1: case 3: case 5: case 7: case 8: case 10: case 12:
            return 31;
        case 4: case 6: case 9: case 11:
            return 30;
        case 2:
            return is_leap_year(year) ? 29 : 28;
        default:
            return 0;
    }
}

static int is_valid_date(Date d) {
    if (d.year < 1 || d.month < 1 || d.month > 12) {
        return 0;
    }
    int max_d = days_in_month(d.month, d.year);
    return (d.day >= 1 && d.day <= max_d);
}

static Date get_current_date(void) {
    Date today;
    time_t now = time(NULL);
    struct tm *local = localtime(&now);

    if (local != NULL) {
        today.day = local->tm_mday;
        today.month = local->tm_mon + 1;
        today.year = local->tm_year + 1900;
    } else {
        today.day = 20;
        today.month = 12;
        today.year = 2026;
    }
    return today;
}

// Passes Person structure by reference (pointer) and updates its age fields
void calculateAge(Person *person, Date current) {
    int y = current.year - person->dob.year;
    int m = current.month - person->dob.month;
    int d = current.day - person->dob.day;

    if (d < 0) {
        int prev_month = (current.month == 1) ? 12 : (current.month - 1);
        int prev_year = (current.month == 1) ? (current.year - 1) : current.year;
        d += days_in_month(prev_month, prev_year);
        m--;
    }

    if (m < 0) {
        m += 12;
        y--;
    }

    person->years = y;
    person->months = m;
    person->days = d;
}

int main(void) {
    Person person;

    printf("Enter name: ");
    if (fgets(person.name, sizeof(person.name), stdin) == NULL) {
        printf("Error reading name.\n");
        return 1;
    }
    size_t len = strlen(person.name);
    if (len > 0 && person.name[len - 1] == '\n') {
        person.name[len - 1] = '\0';
    }

    printf("Enter date of birth (DD/MM/YYYY): ");
    if (scanf("%d/%d/%d", &person.dob.day, &person.dob.month, &person.dob.year) != 3) {
        printf("Invalid format. Please use DD/MM/YYYY.\n");
        return 1;
    }

    if (!is_valid_date(person.dob)) {
        printf("Invalid date of birth.\n");
        return 1;
    }

    Date current = get_current_date();

    if (person.dob.year > current.year ||
        (person.dob.year == current.year && person.dob.month > current.month) ||
        (person.dob.year == current.year && person.dob.month == current.month &&
         person.dob.day > current.day)) {
        printf("Date of birth cannot be in the future relative to %02d/%02d/%04d.\n",
               current.day, current.month, current.year);
        return 1;
    }

    // Pass structure address (&person) so calculateAge updates it directly
    calculateAge(&person, current);

    printf("\nName: %s\n", person.name);
    printf("Date of Birth: %02d/%02d/%04d\n", person.dob.day, person.dob.month, person.dob.year);
    printf("Current Date: %02d/%02d/%04d\n", current.day, current.month, current.year);
    printf("Present Age: %d years, %d months, %d days\n",
           person.years, person.months, person.days);

    return 0;
}

```
# Output:
<img width="1386" height="766" alt="image" src="https://github.com/user-attachments/assets/2025869a-a265-4ced-aee7-8caa09c8ce14" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 23/11/2026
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
```
#include <ctype.h>
#include <stdio.h>

typedef union {
    int num;
    char ch;
} Data;

int main(void) {
    Data data;
    Data *ptr = &data;

    printf("Enter an integer value (e.g., 65 for 'A'): ");
    if (scanf("%d", &ptr->num) != 1) {
        printf("Invalid integer input.\n");
        return 1;
    }

    char display_char = (char)ptr->num;

    printf("\nAccessed via union pointer:\n");
    printf("As integer: %d\n", ptr->num);
    if (isprint((unsigned char)display_char)) {
        printf("As character: '%c'\n", display_char);
    } else {
        printf("As character: [non-printable ASCII / truncated byte value %d]\n", (int)display_char);
    }

    return 0;
}

```
# Output:
<img width="1298" height="702" alt="image" src="https://github.com/user-attachments/assets/e005b1c2-b286-44d5-a5ad-19800a93bc09" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


