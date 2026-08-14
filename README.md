# Java Switch Statement

A simple Java program demonstrating how to use the `switch` statement to select one option from multiple choices.

## 📌 Topics Covered

* `switch` statement
* `case`
* `break`
* `default`
* User input using `Scanner`

## 📂 Project Structure

```text
java-switch-statement/
│
├── SwitchStatement.java
└── README.md
```

## 💻 Program

The `SwitchStatement.java` program accepts a number from `1` to `7` and displays the corresponding day of the week.

## 🔹 Switch Statement

The `switch` statement is used when we want to execute different code based on the value of an expression.

### Example

```java
switch (day) {
    case 1:
        System.out.println("Monday");
        break;

    case 2:
        System.out.println("Tuesday");
        break;

    default:
        System.out.println("Invalid day number");
}
```

## 🔹 Important Keywords

| Keyword   | Description                   |
| --------- | ----------------------------- |
| `switch`  | Starts the switch statement   |
| `case`    | Defines a possible value      |
| `break`   | Stops execution of the switch |
| `default` | Executes when no case matches |

## ▶️ How to Run

### Compile

```bash
javac SwitchStatement.java
```

### Run

```bash
java SwitchStatement
```

## 🖥️ Sample Output

```text
Enter a number between 1 and 7: 3
Wednesday
```

Another example:

```text
Enter a number between 1 and 7: 8
Invalid day number
```

## 🎯 Purpose

This project is designed for Java beginners to understand how the `switch` statement works and how it can be used to handle multiple choices.

## 👨‍💻 Author

K.Leelasri

## 📄 License

This project is for educational purposes.
# java-switch-statement
