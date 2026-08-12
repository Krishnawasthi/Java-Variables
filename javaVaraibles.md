# Variables in Java

Java has **three main types of variables**:

```text
1. Local Variable
2. Instance Variable
3. Static Variable
```

## 1. Local Variable

Declared inside a method, constructor, or block.

```java
void display() {
    int age = 24;
    System.out.println(age);
}
```

A local variable belongs to that particular method or block.

## 2. Instance Variable

Declared inside a class but outside methods.

```java
class Student {
    String name;
    int age;
}
```

Each object gets its own copy.

```java
Student s1 = new Student();
Student s2 = new Student();

s1.age = 20;
s2.age = 25;
```

## 3. Static Variable

Declared using the `static` keyword.

```java
class Student {
    static String college = "GCET";
}
```

A static variable belongs to the **class** and is shared by objects.

```java
System.out.println(Student.college);
```

## 4. Final Variable

A `final` variable cannot be reassigned.

```java
final int MAX = 100;
```

This is not allowed:

```java
MAX = 200; // Compile-time error
```

## Quick Comparison

| Variable | Declared         | Belongs To           |
| -------- | ---------------- | -------------------- |
| Local    | Method/block     | Method/block         |
| Instance | Class            | Object               |
| Static   | Class + `static` | Class                |
| Final    | With `final`     | Cannot be reassigned |

### Key Idea

```text
Local    → Method/Block
Instance → Object
Static   → Class
Final    → Cannot be reassigned
```
