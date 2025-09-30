# Function-pointer
Check function pointer
#include <stdio.h>

// Functions
int add(int a, int b) { return a + b; }
int sub(int a, int b) { return a - b; }
int mul(int a, int b) { return a * b; }
int divide(int a, int b) { 
    if (b == 0) {
        printf("Error: Division by zero!\n");
        return 0;
    }
    return a / b; 
}

int main() {
    int choice, x, y, result;
    
    // Function pointer
    int (*operation[4])(int, int) = { add, sub, mul, divide };

    printf("Simple Calculator using Function Pointers\n");
    printf("1. Add\n2. Subtract\n3. Multiply\n4. Divide\n");
    printf("Enter choice (1-4): ");
    scanf("%d", &choice);

    if (choice < 1 || choice > 4) {
        printf("Invalid choice!\n");
        return 1;
    }

    printf("Enter two numbers: ");
    scanf("%d %d", &x, &y);

    result = operation[choice - 1](x, y);

    printf("Result = %d\n", result);

    return 0;
}
