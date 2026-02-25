# Mission Control System (JavaBasics_Task_171_V0.1)

## 📖 Description
This project demonstrates the resilience of a Java application when facing critical runtime errors. In a mission-critical system, an error like division by zero should not halt the entire process. By using a `try-catch` block, we ensure that the exception is handled gracefully, allowing the program to proceed to its final logical conclusion.

## 📋 Requirements Compliance
- **Task**: Perform division of `primaryValue` (10) by `secondaryValue` (0).
- **Mechanism**: Implement a `try-catch` block to handle `ArithmeticException`.
- **Error Handling**: Display "Division error. Continuing system operation." upon failure.
- **Goal**: Ensure the final message "Mission accomplished. Program completed." is printed regardless of the error.

## 🚀 Architectural Stack
- Java 8+

## 🏗️ Implementation Details
The core principle here is "graceful degradation." When the JVM encounters division by zero, it looks for a matching `catch` block. Once the exception is caught and the code inside `catch` is executed, the JVM continues with the next line of code after the `try-catch` structure. This proves that the system remains stable and reaches its intended end state.

## 📋 Expected result
```text
Division error. Continuing system operation.
Mission accomplished. Program completed.
```

## 💻 Code Example

Project Structure:

    src/com/yurii/pavlenko/
                    └── Solution.java

Code
```java
package com.yurii.pavlenko;

public class Solution {
    public static void main(String[] args) {

        int primaryValue = 10;
        int secondaryValue = 0;

        try {
            int result = primaryValue / secondaryValue;
            System.out.println("Result: " + result);

        } catch (ArithmeticException e) {
            System.out.println("Division error. Continuing system operation.");
        }

        System.out.println("Mission accomplished. Program completed.");
    }
}
```

## ⚖️ License
This project is licensed under the **MIT License**.

Copyright (c) 2026 Yurii Pavlenko

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files...

License: [MIT](LICENSE)
